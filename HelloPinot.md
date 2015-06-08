## How to use Pinot

Lets look at what happened in behind the scenes in the quickstart. This will give a good idea on how to use Pinot for your use case.

### Describe data schema

This is the first step where we define the data schema. Here is the sample schema for Baseball stats.

baseball.schema

```


```

Schemas simply defines the columns in the table and their types. There three types of columns
- Dimension: These are attributes of each row. For example, Each individual stat records dimension attributes include playerID, teamID etc
- Metric: A Metric is any type of measurement such as numberOfGames etc. 
- Time: This is used to describe the timestamp of the event and used to convert the timestamp in the raw data to  coarser TimeUnit such as HOUR, DAY etc. For example, in this data yearId is defined as dimension since it does not need any conversion.

The type of column provides hint to Pinot on what type of representation should be used for each column.

### Generate index 

### Set up Pinot cluster
```bash
pinot-admin.sh StartZookeeper &

pinot-admin.sh StartController -controllerPort 9000 -zkAddress "localhost:2181" -dataDir "/tmp/PinotController &

pinot-admin.sh StartBroker -brokerPort 8099 \
  -zkAddress "localhost:2181" &

pinot-admin.sh StartServer -serverPort 8098 \
  -zkAddress "localhost:2181" -dataDir /tmp/data \
  -segmentDir /tmp/segment &
```

#### Start Zookeeper

