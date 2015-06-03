Pinot uses Kafka for directly ingesting data streams. We use Kafka's High Level Consumer to consume an event stream. You can read more about that [here](http://kafka.apache.org/documentation.html#highlevelconsumerapi) .

### How to Configure :

While creating a new resource you have to specify the resourceType as REALTIME and also provide other metadata such as topicName, schema to index, message decoder class name etc. You can find a sample realtime create request [here](/wiki/cf/display/PRT/Setup+and+On+boarding+new+usecase).

### How it works :

When pinot controller receives a request to create a new Realtime Resource, it will allocate instance to this realtime resource, and create a realtime segment and mark it as online, the instances then start consuming kafka events while making them available for searching instantly, once the threshold is reached in terms of number of events or segment size, the instance notifies the controller at which point controller assigns a new realtime segment to this instance.