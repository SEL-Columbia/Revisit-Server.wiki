# Background

Collecting data in remote areas requires mobile applications that work without internet connectivity. All the information required to conduct a survey must be pre-loaded onto the mobile device, including maps, the survey questions, reference data, and, in our case, facility data.

[Revisit](http://revisit.global) is our central facility repository application. Using its API, we aim to streamline facility-related data collection by letting enumerators select from a list of nearby facilities rather than requiring them to manually enter facility data. This reduces errors and greatly simplifies longitudinal data analysis. 

However, facility data can grow quite large, and mobile devices — specifically, mobile browsers — have limited memory resources. In order to conduct a survey across a large geographic area, say the size of a state or country, facility data needs to be compressed. On its face, this is not a problem; the trick is that in order to be useful, the compressed data must still allow for geospatial searches.

# Goal

The goal is to compress facility data in such a way that it remains searchable. Given queries such as "How many facilities are near location A with radius R" or "Give me all facilities within lat/lng bounding box B," we would like to decompress a minimal amount of data while still returning fully accurate result set. We would like to include as much facility data as possible while still keeping the memory footprint low. Finally, we'd like to keep compression efficiency as high as possible, while minimizing the query execution time.

# Solution

```
-----------------------------------
||| |   |       |                 |
|---|   |       |                 |
|   |   |       |                 |
|-------|       |                 |
|       |       |                 |
|       |       |                 |
|---------------|                 |
|               |                 |
|               |                 |
|               |                 |
|               |                 |
|               |                 |
|               |                 |
|----------------------------------
```

Our solution is to create a quadtree structure with leaf nodes containing data for its bounding region. Each node represents a rectangular area. If the number of facilities in this area exceeds a specified threshold, the area is subdivided into four quadrants, and four new children nodes are created. This process is repeated recursively until leaf nodes with facility counts below the threshold are reached. The facilities within the leaf nodes are compressed and stored in this leaf node. This tree now contains all the same facility data originally represented in Revisit, chunked up spatially, along with extra metadata allowing us to search for a specific region in time proportional to the height of tree. With this tree we 
can answer the queries stated above using only a portion of the compressed data.

### Example
Let's say we are looking for all facilities within bounding box en: (10, 10) and ws: (-10, -10). Starting at the root node of tree, we'd check if this bounding box intersects or is contained in the node. If so, we know we have facility data for this region. We check for intersections for each one of the children nodes and recurse on all that are hit. Eventually a leaf node will be reached and its data returned. After the recursion completes, rectangular patches of data covering the area of the original queried bounding box (and beyond, if the overlapping leaves containing data extend beyond) are
returned. All facility data in the specified bounding box is guaranteed to be returned. 

To maintain a low query time, the data compression and tree construction is built on the Server. It is built at server start time and maintained with every facility insertion and removal.

The client can request this tree data structure from Revisit. The client can specify which leaf nodes to populate with compressed data by providing a bounding box smaller then the world latitude and longitude boundaries. With this, the client can now query any facility in their specified region using the requested tree structure while decompressing only a portion of the full data.

# Implementation

Revisit was built on [MongoDB](http://mongodb.org) with [Mongoose](http://mongoosejs.com) as an ODM. For this reason, the quadtree index is built as a plugin for Mongoose; as such, it provides a clear separation between Revisit's implementation and the index's implementation. Adhering to this principle, the index is stored in separate collection along side the collection storing Revisit data. When the index is requested through Revisit's API, the quadtree collection is queried instead of the original collection. This collection is also where the compressed data is stored.

On server start, Revisit calls a function defined in the quadtree plugin to build the quadtree index. If an index already exists, the index is not rebuilt. When building the index for the first time, thousands of queries are made 
against the original collection. These queries are mostly count queries to determine the density of facilities in an area. Eventually data is requested and compressed using the LZString library. All of this is then stored in the 
plugin's collection. The initialization process takes a bit of time — on 100MB of data (~250000 facilities), it can take upwards of ten minutes.

The plugin listens to save calls on the original Revisit models. When a save is completed, the quadtree index executes a function that takes this newly inserted or updated model's coordinates and finds the tree node that contains or will contain this facility. The original collection is re-queried, counts are updated, and data is recompressed. If the count changes, and the threshold is exceeded, the plugin creates four new children nodes and compresses data for the newly created leaf nodes. The node that was just split loses its leaf status and its data is removed. Similarly for removes, counts are updated and data is recompressed (however, for simplicity, nodes are not consolidated).

Due to the asynchronous nature of Mongo, the save callback that the quadtree plugin's calls is not guaranteed to happen immediately after a single save nor is it guaranteed to run uninterrupted until completion. The first problem is solved 
by never explicitly using the newly saved documented provided to the save callback for anything other then node searching. All data updates and count updates are done by re-querying the original Revisit collection. However, the
second issue can only be solved by blocking synchronization. For this reason the plugin uses a reader/writer lock scheme. On saves, the tree is locked for writing and on reads the tree is locked for reading. The library used for this is the rwlock library on NPM. The library claims that writer lock will exclude other writers and readers while the reader lock excludes only writers. This is the desired behavior, however the library seems to leverage javascript's single threaded nature to simulate a wait channel and mutex using an array and integer. This library will not work in a multithreaded setup. At the time of this writing, we do not know of any alternatives that provide true low-level locking mechanisms in Node.js.

The plugin exposes two primary functions, one being the previously described tree retrieval. The other simply returns an array of leaf nodes within a specified bounding box. When the subtree function is called, it returns the tree data structure with data only in regions where the supplied bounding box intersects or covers. This is what Revisit's API uses to respond to index requests.

With the data in this compressed index format, geospatial queries can be performed on the client.

# Conclusion

In the end what we have is a working solution that we believe will scale well for millions of facilities. As an added bonus, due to the data being be compressed and retrieved in chunks, large queries that normally would tax Mongo due 
to its memory limitations work fine using the index collection!

Thankfully, even though the compression is done in chunks instead of as a whole, we still manage to maintain a high compression rate. The effectiveness can be adjusted by fine tuning the threshold value. Query times are very fast, thanks
again to data being constructed and compressed ahead of time. The extra time required to intersect a bounding box against nodes of the tree is negligible in comparison to network transfer times. 

It would be ideal for the tree data structure to have a dynamic root, however in order to maintain a fast response time the tree structure needs to be static. In our tests, dynamic trees took upwards of thirty seconds, which is unreasonable for our purpose. There may be a clever way of building dynamic trees using the static tree, however this would require someone much more clever than I :).

For an example of how we're using this in practice, take a look at our sister project, [Dokomo Forms](https://github.com/SEL-Columbia/dokomoforms).
