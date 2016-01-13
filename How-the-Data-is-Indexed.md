## Simple Indexes
* **uuid**
  * uuid is the MongoDB _id, and is indexed by default
* **name**
  * { "name" : 1 }
* **updatedAt**
  * { "updatedAt" : 1 }
* **properties.sector**
  * { "properties.sector" : 1 }
* **properties.visits**
  * { "properties.visits" : 1 }

## Compound Indexes
* **coordinates, properties.sector**
  * { "coordinates" : "2d", "properties.sector" : 1 }

## Text Indexes
* **name**
  * { "name" : "text" }

## Quadtree Index
The quadtree index is a special 'index' that lives in a separate mongo collection. It is NOT a standard mongo index. For more info see the [Quadtree Index](https://github.com/SEL-Columbia/Revisit-Server/wiki/Quadtree-Index) page.