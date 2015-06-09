# How to use Pinot

This document gives step-by-step instructions to get started using Pinot by:

- creating a table schema
- configuring a Pinot cluster
- setting up a data ingestion pipeline

We'll do this using a sample dataset that contains all flights between San
Francisco and Los Angeles since 1987. Each flight contains information about its
date, which carrier, origin and destination airport, a flag whether the flight
has been delayed, cancelled or diverted and if diverted, the list of airports
the flight got diverted to.

## Data modeling

First off, we'll define our table schema. Table schemas in Pinot are defined
using JSON; for each column, its name, data type and column type (metric,
dimension or time column) is specified.

Pinot supports numerical (int, long, float, double) and text columns (string),
as well as multivalued columns. Multivalued columns contain multiple values such
as skills or tags; in our example, it contains a list of airports if the flight
got diverted.

Metric columns are usually aggregated (for example, clicks, ad views or sales
amounts), whereas dimension columns are the columns used to filter or group
results (for example, country, browser or product type). There can optionally be
a single time column, which is necessary for data expiration and for realtime
data consumption.

For our table, the schema would be:

```json
{
  "dimensionFieldSpecs" : [
    {
      "name": "Year",
      "dataType" : "INT",
      "delimiter" : null,
      "singleValueField" : true,
    },
    {
      "name": "Month",
      "dataType" : "INT",
      "delimiter" : null,
      "singleValueField" : true,
    },
    {
      "name": "Carrier",
      "dataType" : "STRING",
      "delimiter" : null,
      "singleValueField" : true,
    },
    {
      "name": "Origin",
      "dataType" : "STRING",
      "delimiter" : null,
      "singleValueField" : true,
    },
    {
      "name": "Dest",
      "dataType" : "STRING",
      "delimiter" : null,
      "singleValueField" : true,
    },
    {
      "name": "DivAirports",
      "dataType" : "STRING",
      "delimiter" : null,
      "singleValueField" : false,
    }
  ],
  "timeFieldSpec" : {
    "incomingGranularitySpec" : {
      "timeType" : "DAYS",
      "dataType" : "LONG",
      "name" : "DaysSinceEpoch"
    }
  },
  "metricFieldSpecs" : [
    {
      "name" : "Delayed",
      "dataType" : "INT",
      "delimiter" : null,
      "singleValueField" : true
    },
    {
      "name" : "Cancelled",
      "dataType" : "INT",
      "delimiter" : null,
      "singleValueField" : true
    },
    {
      "name" : "Diverted",
      "dataType" : "INT",
      "delimiter" : null,
      "singleValueField" : true
    }
   ],
  "schemaName" : "flights",
}
```

## Cluster setup

To start our cluster, we first need a running instance of ZooKeeper. For the purposes
of this tutorial, we'll use a standalone instance of ZooKeeper, but for actual
production purposes, we'd use a multi-server set up (see the
[ZooKeeper Administrator's Guide](http://zookeeper.apache.org/doc/current/zookeeperAdmin.html)
for more information). Internally, Pinot uses Apache Helix for managing the
Pinot cluster and ensuring that the cluster is tolerant to node failures.

To start a standalone instance of ZooKeeper, the following command can be issued:

```bash
pinot-admin.sh StartZookeeper
```

Once we have a running instance of ZooKeeper, we need to start the Pinot
cluster. In a Pinot cluster, there are three types of nodes:

- Controller: Monitors the cluster to ensure that there are enough nodes serving
  a given table and coordinates operations between nodes
- Broker: Receives queries, manages scatter-gather of query results and returns
  query results to clients
- Server: Holds the data that is queried and answers queries from the brokers

In this tutorial, we will only start a single instance of each type of node. In
a production environment, there would be multiple controller, broker and server
nodes started, for fault tolerance and to allow queries to be processed by
multiple nodes.

First, we'll start a controller. Controller nodes initialize the Helix state
in ZooKeeper if it does not already exists, so that brokers and servers can
communicate with the controller. For this reason, a controller needs to be
started before the rest of the nodes. This command will start the controller:

```bash
pinot-admin.sh StartController -controllerPort 9000 \
    -zkAddress "localhost:2181" -dataDir "/tmp/PinotController"
```

Once started, this controller will create the initial Helix state in ZooKeeper
then wait for other nodes to join. By default, the controller will create a
cluster called "Pinot," which can be overridden through the command line.

With the controller started, we need to start at least one broker and one
server:

```bash
pinot-admin.sh StartBroker -brokerPort 8099 \
    -zkAddress "localhost:2181"

pinot-admin.sh StartServer -serverPort 8098 \
    -dataDir /tmp/data -segmentDir /tmp/segment \
    -zkAddress "localhost:2181"
```

Additional servers and brokers can be started, as long as they do not share the
same ports. Adding more brokers will mean that clients can connect to different
brokers for fault tolerance, while adding more servers will increase query
parallelism.

TODO Add the admin console stuff

## Workflow set up

Pinot can ingest data that comes from a real time data source like Kafka or a
batch processing system like Hadoop.

![Pinot hybrid workflow](Pinot - Hybrid flow.png)

First, we'll set up a workflow that uses Hadoop. This allows us to pre-aggregate
the data, join it with other data sources, tidy it up and so on; in this case,
we'll simply use the data as is. Because the index segments are precomputed on
Hadoop, this means that bulk loading of data is much faster than indexing it on
the fly from a real time source.

- TODO Explain shortly what is the difference between offline and hybrid, with a diagram (modify the hybrid diagram)
- TODO Mention how queries work in hybrid mode (why do we need a time column?)

### Offline workflow

For our data to be visible in Pinot, we'll need to create a table and then set
up a Hadoop workflow that indexes the data and pushes it onto the Pinot cluster.

#### Uploading a schema and creating a table

First, we'll create our offline table using the schema by uploading our schema
onto the controller:

```bash
pinot-admin.sh AddSchema -schemaFile flights-schema.json
```

Once our schema is uploaded, we need to create a table definition. The table definition contains all configuration for the table, such as which schema to use, for how long to keep data, how many replicas we want and how to assign segments to servers.

```json
{
    "tableName":"flights",
    "segmentsConfig" : {
        "retentionTimeUnit":"DAYS",
        "retentionTimeValue":"700000",
        "segmentPushFrequency":"daily",
        "segmentPushType":"APPEND",
        "replication" : "3",
        "schemaName" : "flights",
        "timeColumnName" : "daysSinceEpoch",
        "timeType" : "DAYS",
        "segmentAssignmentStrategy" : "BalanceNumSegmentAssignmentStrategy"
    },
    "tableIndexConfig" : {
        "invertedIndexColumns" : ["Carrier"],
        "loadMode"  : "HEAP",
        "lazyLoad"  : "false"
    },
    "tableType":"OFFLINE"
}
```

After that, can create our table:

```bash
pinot-admin.sh AddTable -filePath flights-definition.json \
    -controllerPort 9000
```

Once that is done, we can query our table, which should be empty:

```bash
pinot-admin.sh PostQuery -brokerPort 8099 \
    -query "select count(*) from flights"
```

#### Setting up the Hadoop workflow

The offline workflow for Pinot is comprised of three parts:

- Transform the source data into the desired Avro-formatted data to be ingested by Pinot
- Creating index segments out of the Avro-formatted data
- Pushing the index segments to the Pinot cluster

You can transform the source data into Avro-formatted data using your favorite
tool (such as Pig, Hive or Spark), as long as all files are written into a
single HDFS directory.

Assuming that our data is in ```/home/pinot/flights-avro```, we can convert our
data into Pinot index segments by running:

```bash
hadoop jar pinot-hadoop.jar \
    com.linkedin.pinot.hadoop.creators.GeneratePinotData
    -Dpath.to.input=/home/pinot/flights-avro \
    -Dpath.to.temp.dir=/home/pinot/flights-temp \
    -Dpath.to.output=/home/pinot/flights-segments \
    -Dresource.name=flights \
    -Dresource.push.type=append \
    -Dsegment.time.column.name=daysSinceEpoch \
    -Dsegment.time.column.type=DAYS \
    -Dsegment.sorted.column.list=daysSinceEpoch \
    -Dsegment.projected.columns=daysSinceEpoch,Year,Month,Carrier,Origin,Dest,DirAirports,Delayed,Cancelled,Diverted
```

This will load the data and index it, writing index segments to the
```/home/pinot/flights-segments``` directory. Because the index files are
precomputed on Hadoop, they can be loaded by the servers directly, without the
servers needing to compute indices.

For our data to be available to be queried, we need to push it onto the
controller. Assuming it is running at ```pinot.example.com```:

```bash
hadoop jar pinot-hadoop.jar \
    com.linkedin.pinot.hadoop.jobs.azkaban.PushTarSegmentsJob \
    -Dpath.to.input=/home/pinot/flights-segments \
    -Dpush.to.host=pinot.example.com \
    -Dpush.to.port=9000
```

The controller will then take care of receiving the index segments and
distributing them between the servers and ensuring there are enough replicas for
the data.

Obviously, running this manually every hour or every day would be tedious. This
can be automated using your favorite workflow scheduler, such as Azkaban or
Oozie.

### Realtime flow (optional)

Sometime, depending on the use for Pinot, fresher data is
required than what would be acheievable through pushing data
from Hadoop. It is possible to configure Pinot to consume data
from Kafka, reducing latency between events to the delay
between the event being produced and it being consumed by
Pinot, typically less than a second.

Ingesting data in real time through Kafka does not necessarily
replace the Hadoop data pipeline, but rather enhances it. If a
table has both an offline and realtime variant with the same
name, the query processing for this table switches to hybrid
mode. In hybrid mode, Pinot keeps a high watermark of the time
column for the offline data, and when it receives a query, it
splits it into two queries internally; Pinot sends a query for
the data prior to the watermark to the offline table and sends
one to the realtime table for data after the watermark. This
ensures that events consumed from Kafka are not duplicated
from the ones coming from Hadoop and that the events coming
from Hadoop steadily overwrite the ones coming from Kafka.

To consume in realtime, we simply need to create a table that
uses the same schema and points to the Kafka topic to consume
from, using a table definition such as this one:

```json
{
    "tableName":"flights",
    "segmentsConfig" : {
        "retentionTimeUnit":"DAYS",
        "retentionTimeValue":"7",
        "segmentPushFrequency":"daily",
        "segmentPushType":"APPEND",
        "replication" : "3",
        "schemaName" : "flights",
        "timeColumnName" : "daysSinceEpoch",
        "timeType" : "DAYS",
        "segmentAssignmentStrategy" : "BalanceNumSegmentAssignmentStrategy"
    },
    "tableIndexConfig" : {
        "invertedIndexColumns" : ["Carrier"],
        "loadMode"  : "HEAP",
        "lazyLoad"  : "false"
    },
    "tableType":"REALTIME",
	"metadata": {
		"streamType": "kafka",
		"stream.kafka.consumer.type": "highLevel",
		"stream.kafka.topic.name": "flights-realtime",
		"stream.kafka.decoder.class.name": "highLevel",
		"stream.kafka.zk.broker.url": "highLevel",
		"stream.kafka.hlc.zk.connect.string": "highLevel",
	}
}
```

## Run queries

There are several ways to run queries against Pinot. If you
are using Java, the Java Pinot Client API is the easiest to
use. For other languages, there is a REST API and for testing purposes, it is possible to run queries using the command line or the data explorer.

```bash
pinot-admin.sh PostQuery -brokerPort 8099 \
    -query "select count(*) from flights"
```
