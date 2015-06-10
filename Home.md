## Introduction to Pinot

Pinot is a distributed online analytics infrastructure. It provides a fast and efficient way to perform slicing and dicing on large scale multi dimensional time series data. It allows near real time ingestion of events through Kafka as well as batch processing through Hadoop and is designed to scale horizontally.

## What is it for (and not)?

Pinot is well suited for analytical use cases on immutable append-only data that require low latency between an event being ingested and it being available to be queried. 

### Key Features

- A column-oriented database with various compression schemes such as Run Length Encoding, FixedBit etc
- Pluggable indexing technologies - Sorted Index, Bitmap Index, Posting List
- Ability to optimize query/execution plan based on query and segment metadata . 
- Near real time ingestion from Kafka and batch ingestion from Hadoop
- SQL like language that supports _selection, aggregation, filtering, group by, order by, distinct_ queries on fact data.
- Support for multivalued fields
- Horizontally scalable and Fault tolerant 

Because of the design choices we made to achieve these goals, there are certain limitations present in Pinot:

- Pinot is not a replacement for database i.e it cannot be used as source of truth store, cannot mutate data 
- Not a replacement for search engine i.e Full text search, relevance not supported 

Pinot works very well for querying time series data with lots of Dimensions and Metrics. Example - Query (profile views, ad campaign performance, etc.) in an analytical fashion (who viewed this profile in the last weeks, how many ads were clicked per campaign). 

## Terminology

Before we get to quick start, lets go over the terminology. 
- Table: A table is a logical abstraction to refer to a collection of related data. It consists of columns and rows (Document). Table Schema defines column names and their metadata.
- Segment: A logical table is divided into multiple physical units referred to as segments.

Pinot has the following Roles/Components:

- Pinot Controller: Manages the nodes in the cluster. Responsibilities :
  * Handles all Create, Update, Delete operations on Tables and Segments.
  * Computes assignment of Table and its segments to Pinot Servers.  
- Pinot Server: Hosts one or more physical segments. Responsibilities: -
  * When assigned a pre created segment, download it and load it. If assigned a Kafka topic, start consuming from a sub set of partitions in Kafka.
  * Process queries forwarded by Pinot Broker and return the response to Pinot Broker.
- Pinot Broker: Accepts queries from clients and routes them to multiple servers (based of routing strategy) and merges the response from various servers before sending it to the clients

Pinot leverages [Apache Helix](http://helix.apache.org) for cluster management. 

![](image2014-11-12 19-54-12.png)

For more information on Pinot Design and Architecture can be found [here](Architecture)


***

## Quick Start

In this quick start, we will load BaseBall stats from 1878 to 2013 into Pinot and run queries against it. The baseball data contains 100000 records and 15 columns ([schema file](https://github.com/linkedin/pinot/blob/master/pinot-tools/src/main/resources/sample_data/baseball.schema))

### 1: Install Pinot

#### Option A: Build from code
```
git clone https://github.com/linkedin/pinot.git
cd pinot
mvn install package  -DskipTests
cd pinot-distribution/target/pinot-0.016-pkg
```

#### Option B Download tarball
```
wget [insert link here]
tar -xzf pinot-*-pkg.tar.gz
```

### Step 2: Run quick start

Execute the quickstart.sh script in bin folder which performs the following:
- Converts the Baseball data in CSV format into Pinot Index Segments.
- Starts Pinot components, Zookeeper, Controller, Broker, Server.
- Uploads the segment to Pinot

```
bin/quick-start-offline.sh
```

You should see the following output.

```
Deployed Zookeeper
Deployed controller, broker and server
Added baseballStats schema
Creating baseballStats table
Built index segment for baseballStats
Pushing segments to the controller
```

At this point we can post queries. Here are some of the sample queries. 
Sample queries:

```
Total number of documents in the table
Query : select count(*) from baseballStats limit 0

Top 5 run scorers of all time 
Query : select sum('runs') from baseballStats group by playerName top 5 limit 0

Top 5 run scorers of the year 2000
Query : select sum('runs') from baseballStats where yearID=2000 group by playerName top 5 limit 0

Top 10 run scorers after 2000
Query : select sum('runs') from baseballStats where yearID>=2000 group by playerName limit 0

Select playerName,runs,homeRuns for 10 records from the table and order them by yearID
Query : select playerName,runs,homeRuns from baseballStats order by yearID limit 10

```


### Step 3: Pinot Data Explorer

Pinot comes with a simple web interface to query data in Pinot. Open your browser and go to http://localhost:9000/query and run any of the queries provided above. See [Pinot Query Syntax](Pinot-Query-Language-Examples) for more info

*** 

## Pinot usage

At LinkedIn, it powers more than 50+ applications such as  Who Viewed My Profile, Who Viewed My Jobs and many more, with interactive-level response times.

## Documentation
- [How to use Pinot](https://github.com/linkedin/pinot/wiki/How-To-Use-Pinot)
- [Design and Architecture](https://github.com/linkedin/pinot/wiki/Architecture)
- [Query Execution](https://github.com/linkedin/pinot/wiki/Query-Execution)
- [Multitenancy](https://github.com/linkedin/pinot/wiki/Multitenancy)
- [Pinot Administration](https://github.com/linkedin/pinot/wiki/Pinot-Administration)
