# How to use Pinot

This document gives step-by-step instructions to get started using Pinot by:
- creating a table schema
- configuring a Pinot cluster
- setting up ingestion pipeline

We'll do this using a sample dataset that (TODO describe the data and its format/schema, some information about the dataset)

## Data modeling

- Define table schema (TODO insert JSON schema here)
- Explain metrics, dimensions and time column (explain why do we need to tell Pinot this?)
- List data types that are supported (int, float, string and multivalues ...)

## Cluster setup

- Start zk (mention that we're running zk in standalone mode, point to zk doc for clustered mode, mention Helix and fault tolerance)
- Explain shortly what is a server, broker and controller
- Start controller (explain why we need to start this one first)
- Talk about controller configuration: ports, host, cluster name (then point to controller config page for more details)
- Start broker and server (mention that more than one of each can be started, but they need to have a unique name)
- Basic broker and server config
- How to check that we're good so far (send a select * from xxx)

## Workflow set up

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
