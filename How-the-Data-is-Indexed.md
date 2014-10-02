## Simple Indexes
* **uuid**
  * uuid is the MongoDB _id, and is indexed by default
* **name**
  * { "name" : 1 }
* **updatedAt**
  * { "updatedAt" : 1 }
* **coordinates**
  * { "coordinates" : "2dsphere" }
* **properties.sector**
  * { "properties.sector" : 1 }
* **properties.visits**
  * { "properties.visits" : 1 }

## Compound Indexes
* **coordinates, properties.sector**
  * { "coordinates" : "2dsphere", "properties.sector" : 1 }