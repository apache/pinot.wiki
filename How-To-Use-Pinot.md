# How to use Pinot

This document gives step-by-step instructions to get started using Pinot by:

- creating a table schema
- configuring a Pinot cluster
- setting up ingestion pipeline

We'll do this using a sample dataset that contains all flights between San
Francisco and Los Angeles since 1987. Each flight contains information about its
date, which carrier, origin and destination airport, a flag whether the flight
has been delayed, cancelled or diverted and if diverted, the list of airports
the flight got diverted to.

## Data modeling

First off, we'll define our table schema. Table schemas in Pinot are defined using JSON; for each column, its name, data type and column type (metric, dimension or time column) is specified.

Pinot supports numerical (int, long, float, double) and text columns (string), as well as multivalued columns. Multivalued columns contain multiple values such as skills or tags; in our example, it contains a list of airports if the flight got diverted.

Metric columns are usually aggregated (for example, clicks, ad views or sales amounts), whereas dimension columns are the columns used to filter or group results (for example, country, browser or product type). There can optionally be a single time column, which is necessary for data expiration and for realtime data consumption.

- Define table schema (TODO insert JSON schema here)

## Cluster setup

To start our cluster, we need a running instance of ZooKeeper. For the purposes of this tutorial, we'll use a standalone instance of ZooKeeper, but for actual production purposes, we'd use a multi-server set up (see the [ZooKeeper Administrator's Guide](http://zookeeper.apache.org/doc/current/zookeeperAdmin.html) for more information). Internally, Pinot uses Apache Helix for managing the cluster and ensuring that the cluster is tolerant to node failures.

In a Pinot cluster, there are three types of nodes:
- Controller: Monitors the cluster to ensure that there are enough nodes serving a given table and coordinates operations between nodes
- Broker: Receives queries, manages scatter-gather of query results and returns query results to clients
- Server: Holds the data that is queried and answers queries from the brokers

First, we'll start a controller. The controller nodes initialize the Helix state in ZooKeeper if it does not already exists, so that the brokers and servers can communicate with the controller. For this reason, the controller needs to be started before the rest of the nodes.

```bash
TODO start controller
```

- Talk about controller configuration: ports, host, cluster name (then point to controller config page for more details)


```bash
TODO start broker
TODO start server
```
- Start broker and server (mention that more than one of each can be started, but they need to have a unique name)
- Basic broker and server config

## Workflow set up

Pinot can ingest data through

![Pinot hybrid workflow](Pinot - Hybrid flow.png)
- Explain shortly what is the difference between offline and hybrid, with a diagram (modify the hybrid diagram)
- Mention how queries work in hybrid mode (why do we need a time column?)

### Offline workflow

- Configure tables (mention expiration of data, replication, assignment strategy, etc.)
- Explain that the data has to be on HDFS and must be transformed to Avro
- Explain that this has to run on a periodic basis
- Give a short explanation why we do this
- Use the MR job from the wiki

### Realtime flow

- Configure tables (mention replication, assignment strategy, etc.)
- Explain that this comes after the offline flow works
- Configure kafka consumption

## Run queries

- Client API
- CURL REST API
- Data explorer
