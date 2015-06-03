## Cluster Setup

This is the setup for first deploy Pinot 2.0.

TODO: Write properties files for pinot 2

1.  Ensure that zookeeper has the appropriate paths for deployment (ie. if your zookeeper URL is something like zk-ela4-pinot.prod.linkedin.com:12913/pinot-cluster, that you create pinot-cluster). Check pinot-controller/config/app/pinot-controller-war/PROD-ELA4/fabric.src to know the zookeeper URL.

TODO: Remove reference to cfg2 stuff

2.  Start Pinot-Controller with configurations.

TODO: Properties file

3.  Start Pinot-Broker instances with same zookeeper path and helixClusterName. Those instances should join the cluster automatically with tag: broker_untagged.

TODO: Properties file

4.  Start Pinot-Server instances with same zookeeper path and helixClusterName. Those instances should join the cluster automatically with tag: server_untagged.

TODO: Properties file

## Cluster Management

### Create New Data Resource & Broker Resource

Creating new resources require to do the following

*   Create a new tenant (if needed). Tenants are created and managed using tags in Helix.

Below is a sample curl command to create a broker tenant.

```bash
curl -i -X POST -H 'Content-Type: application/json' -d 
'{
    "tenantType" : "broker",
    "numberOfInstances : "5",
    "tenantName" : "brokerOne"     
}' http://lva1-pinot-controller-vip-1.corp.linkedin.com:11984/tenants
```

Below is a sample curl command to create a server tenant.

```bash
curl -i -X POST -H 'Content-Type: application/json' -d
'{
    "tenantType" : "server",
    "numberOfInstances : "5",
    "tenantName" : "serverOne",
    "offlineInstances" : "3",
    "realtimeInstances" : "2"
}' http://lva1-pinot-controller-vip-1.corp.linkedin.com:11984/tenants
```

*   Add the schema for the new table

Sample request for adding a new schema

```bash
curl -F xlntBetaEventSchema=@xlntBetaEventSchema.schema http://lva1-pinot-controller-vip-1.corp.linkedin.com:11984/schema
```

Here is a sample schema file

```json
{
  "name": "SamplePinotSchema",
  "version": "1.0", // should be incrementing number, will be rejected if there is a schema present with a number greater than or equal to this
  "fieldSpecs": [
    {
      "name": "column1",
      "fieldType":"dimension", // dimension, metric and time are the three types, you can only have one column as type time, other time columns should be treated as dimension
      "dataType":"INT",
      "isSingleValueField" : "true",
      "delimiter" : "", // only applicable for multi value columns,
      "defaultNullValue" : "0" // number columns will default to 0 and string columns will default to "null" values unless overridden.
    },
    {
      "name": "column2",
      "fieldType":"dimension",
      "dataType":"STRING",
      "isSingleValueField" : "false",
      "delimiter" : ","
      "defaultNullValue" : "null"
    },
    {
      "name": "column3",
      "fieldType":"dimension",
      "dataType":"LONG",
      "isSingleValueField" : "false",
      "delimiter" : "",
      "defaultNullValue" : "-1"
    },
    {
      "name": "column2",
      "fieldType":"dimension",
      "dataType":"FLOAT",
      "isSingleValueField" : "false",
      "delimiter" : "",
      "defaultNullValue" : "0.0"
    },
    {
      "name": "column2",
      "fieldType":"dimension",
      "dataType":"DOUBLE",
      "isSingleValueField" : "false",
      "delimiter" : "",
      "defaultNullValue" : "0.0"
    }
 ]
}
```

*   Create a new table in the cluster.

Below is a sample command to create

```bash
curl -i -X POST -H 'Content-Type: application/json' -d
'{
    "tableName":"xlntBeta",
    "tableConfig" : {
        "retention.TimeUnit":"DAYS",
        "retention.TimeValue":"700",
        "segment.pushFrequency":"daily",
        "segment.pushType":"APPEND",
        "replication" : "3",
        "schemaName" : "tableSchema"
    },
    "tableIndexConfig" : {
        "invertedIndexColumns" : "column1,column2",
        "loadMode"  : "MMAP || HEAP"
        "lazyLoad"  : "true || false"
    },
    "tenants" : {
        "broker":"brokerOne",
        "server":"serverOne",
    },
    "tableType":"OFFLINE",
    "metadata": {
        "d2.name":"xlntBetaPinot"
    }
}' http://lva1-pinot-controller-vip-1.corp.linkedin.com:11984/tables
```


### Update Data Resource & Broker Resource

All the update requests are PUT requests:

#### Add a table to data resource

```bash
curl -i -X PUT -H 'Content-Type: application/json' -d '{"requestType":"addTableToResource","resourceName":"xlntBeta","tableName":"default", "resourceType":"OFFLINE", "metadata":{}}' http://lva1-pinot-controller-vip-1.corp.linkedin.com:11984/dataresources
```

#### Remove a table to data resource

```bash
curl -i -X PUT -H 'Content-Type: application/json' -d '{"requestType":"removeTableFromResource","resourceName":"xlntBeta","tableName":"default","metadata":{}}' http://lva1-pinot-controller-vip-1.corp.linkedin.com:11984/dataresources
```

#### Update data resource

This request is used to resize hardware resources for a given data resource.

```bash
curl -i -X PUT -H 'Content-Type: application/json' -d '{"requestType":"updateDataResource","resourceName":"xlntBeta","numberOfDataInstances":6,"numberOfCopies":3,"metadata":{}}' http://lva1-pinot-controller-vip-1.corp.linkedin.com:11984/dataresources
```

#### Update data resource config

This request is used to set config for a given data resource.

```bash
curl -i -X PUT -H 'Content-Type: application/json' -d '{"requestType":"updateDataResourceConfig","resourceName":"xlntBeta","retentionTimeValue":"2000","pushFrequency":"hourly", "metadata":{"d2.name":"xlntBetaPinot"}}' http://lva1-pinot-controller-vip-1.corp.linkedin.com:11984/dataresources
```

#### Update Broker Resource

This request is used to resize hardware resources for a given broker resource.

```bash
curl -i -X PUT -H 'Content-Type: application/json' -d '{"requestType":"updateBrokerResource","resourceName":"xlntBeta","brokerTagName":"xlntBeta", "numberOfBrokerInstances":2,"metadata":{}}' http://lva1-pinot-controller-vip-1.corp.linkedin.com:11984/dataresources
```

### Delete Data Resource & Broker Resource

This request is used to delete a data resource and return the tagged instance to machine pool.

```bash
curl -i -X DELETE  http://lva1-app0086.corp.linkedin.com:11984/dataresources/xlntBeta
```

## Segment Management

### Upload segment

Send post request to:

[ControllerHost:ControllerPort]/datafiles

```bash
curl -F xlntBeta_default_116=@xlntBeta_default_116 http://lva1-pinot-controller-vip-1.corp.linkedin.com:11984/datafiles
```

### Delete segment

Send delete request to:

[ControllerHost:ControllerPort]/datafiles/[DataResource]/[SegmentName]

```bash
curl -i -X DELETE  http://lva1-pinot-controller-vip-1.corp.linkedin.com:11984/datafiles/xlntBeta/xlntBeta_product_email_38
```