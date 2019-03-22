Pinot uses Kafka for directly ingesting data streams. We use Kafka's High Level Consumer to consume an event stream. You can read more about that [here](http://kafka.apache.org/documentation.html#highlevelconsumerapi) .

### How to Configure :

While creating a new resource you have to specify the resourceType as REALTIME and also provide other metadata such as topic name, schema to index, message decoder class name etc. You can find a sample realtime table config below.

```javascript
{
    "tableName":"RealtimeTable",
    "segmentsConfig": {
        "replicasPerPartition":"1",
        "retentionTimeUnit":"DAYS",
        "retentionTimeValue":"5",
        "segmentPushFrequency":"daily",
        "segmentPushType":"APPEND",
        "replication": "3",
        "schemaName": "realtimeEvents",
        "timeColumnName": "hoursSinceEpoch",
        "timeType": "HOURS",
        "segmentAssignmentStrategy": "BalanceNumSegmentAssignmentStrategy"
    },
    "tableIndexConfig": {
        "invertedIndexColumns": [],
        "loadMode": "HEAP",
        "lazyLoad": "false",
        "streamConfigs": {
            "streamType": "kafka",
            "stream.kafka.consumer.type": "highLevel",
            "stream.kafka.topic.name": "RealtimeEvent",
            "stream.kafka.decoder.class.name": "com.linkedin.pinot.core.realtime.impl.kafka.KafkaAvroMessageDecoder",
            "stream.kafka.zk.broker.url": "",
            "stream.kafka.hlc.zk.connect.string": "",
            "stream.kafka.decoder.prop.schema.registry.rest.url": ""
        }
    },
    "tenants": {
        "broker":"DefaultTenant_BROKER",
        "server":"DefaultTenant_SERVER"
    },
    "tableType":"REALTIME",
    "metadata":{}
}
```

### How it works :

When pinot controller receives a request to create a new Realtime Resource, it will allocate instance to this realtime resource, and create a realtime segment and mark it as online, the instances then start consuming Kafka events while making them available for searching instantly. Once the threshold is reached in terms of number of events or segment size, the instance notifies the controller at which point controller assigns a new realtime segment to this instance.