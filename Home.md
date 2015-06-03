# Pinot

Pinot is a realtime distributed OLAP datastore, which is used at LinkedIn to deliver scalable real time analytics with low latency. It can ingest data from offline data sources (such as Hadoop and flat files) as well as online sources (such as Kafka). At LinkedIn, it powers dozens of both internal and customer-facing analytical applications, such as profile and page views.

## Introduction

In many analytical applications, having a low latency between events occurring and them being queryable opens new possibilities for data analysis. Pinot allows near real time ingestion of events through Kafka as well as batch processing through Hadoop. Because data sizes and query rates can vary a lot between applications, Pinot is designed to scale horizontally and query data sets with billions of rows with sub second latency.

Pinot is queried through the Pinot Query Language (PQL), which is a query language similar to SQL. For example, the following query behaves as one would normally expect:

```sql
SELECT SUM(saleValue) FROM sales
  WHERE year BETWEEN 2012 AND 2015
    AND quarter = 'Q4'
  GROUP BY region, department
```

### What is it for (and not)?

Pinot is well suited for analytical use cases on immutable append-only data that require low latency between an event being ingested and it being available to be queried. Because of the design choices to achieve these goals, there are certain limitations present in Pinot:

#### What is supported

- Fact tables
- Selection and aggregation on fact tables
- Near real time fact ingestion and querying
- Multivalue fields

#### What is not supported

- Joins with other tables (joins with small dimension tables are part of the future roadmap)
- User defined functions
- Nested data types
- Being a system of reference (Pinot can contain important data, but it should not be relied upon as a source of truth; for example, it does not have any kind of backup mechanism and it is assumed that data can simply be regenerated from another system, such as Hadoop, and uploaded again in Pinot)
- Full text search
- Transactions
- Individual row update and deletion

## Getting Started

TODO: Insert Mayank's quick start here

## Documentation

### Pinot Documentation
- [Getting Started](Quick-Start-Guide)
- [Client API](Pinot-Client-API)
- [PQL](Pinot-Query-Language-Examples)
- [Hadoop](Pinot-Hadoop-Workflow)
- [Converting Data](Creating-Pinot-Segments-from-CSV-JSON)
- [Realtime](Pinot-Realtime-Workflow)

### Pinot Administration
- [Pinot Ops](Pinot-Ops)

### Contributor

- [Coding Guidelines](Coding-guidelines)
- [Local instance setup](Local-Instance-Setup)
- [Testing](Testing)

### Design Docs

- [Multitenancy](Multitenancy)
- [Architecture](Architecture)
- [Query Execution](Query-Execution)

## License

[Apache License version 2.0](http://www.apache.org/licenses/LICENSE-2.0)