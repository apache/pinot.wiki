**![](/wiki/cf/download/attachments/115164931/image2014-11-12%201%3A54%3A56.png?version=1&modificationDate=1415786076000&api=v2)**

**Document Record**

Document is the basic unit of data that defines a single row in the entire data set. It consists of set of **fields**. Each field has a name and value. The **Document** can be represented in various formats such as Avro. Optionally **Schema** can be used to define the order of fields in the document. Irrespective of the input data format, Pinot converts the data into its internal representation. In Pinot, Document and Record terms are used interchangeably.

**Block**

A set of Documents form a Block. This forms the basic unit of processing within Pinot. Within Pinot, size of Block is fixed e.g. 10k. Abstraction of Block allows us to

*   Block level compression
*   Maintain additional metadata such as min, max, bloom filter etc on a per block basis. This allows us to filter blocks quickly while scanning.
*   While processing we load data corresponding to the block completely into memory. Processing a block at once is very efficient (CPU cache and vectorization).

The number of documents that form a block can be configured on a per use case basis.

**Segment/Slice**

A group of blocks form a Segment/Slice. Each slice/segment is physically represented as a file. Technically a slice can contain only one block but creating one file per block will result in many small files and causes maintenance issues. The number of blocks within a segment can be app specific and Pinot will decide the number based on the data size. Each segment has to fit within a single physical machine.

**Table**

A table abstraction encapsulates all data for a given schema name. This is a logical entity that comprises of physical segment files that are distributed across various machines

**Resource**

A Resource is synonymous to a Database. It consists of multiple tables. Resource is an abstraction to refer a specific tenant.

**Instance**

Instance refers to single running Pinot server. A Pinot Server Instance hosts multiple segments that belong to one or more tables.

**Cluster**

A group of instances form a cluster. Any given Resource or table must be entirely contained within a cluster.