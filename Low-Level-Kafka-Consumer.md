### Overall Idea

When the controller creates a new segment for a partition, it puts in the start offset, and an end-criteria (to stop consuming) for the segment in the metadata. The controller appends the new partition to the REALTIME resource’s IDEALSTATE, setting it to ONLINE for the servers that are supposed to consume that partition (as indicated by the appropriate entry in KAFKA_PARTITIONS entry).  As a first implementation, the end-criteria in the metadata points to the table config. It can be used at some point if we want to implement a more fancy end-criteria, perhaps based on traffic or other conditions, something that varies on a per-segment basis.

The servers consume events until the end criteria is met. At this time, the servers inform the controller that they are done consuming.  The controller picks the server that is farthest ahead, and asks other servers to catch up to that offset. One of the servers push the segment to the controller, which is then saved to NAS (the master copy). This ensures that all servers have the same set of rows for a given segment.

The controller waits a certain amount of time to hear from all replicas for a given partition. When the replicas signal completion of consumption, the controller may ask a replica to push the segment to the controller (when it knows that this server is the highest offset), or to hold off (when it is waiting for other servers to respond), or discard (when it wants the server to discard the segment and just download it from the NAS), etc.

When a server gets a response to hold off, it backs off and retries after a while until it gets a definitive response.


### Zookeeper Setup

![](zk-steup.png)

### Server-side Helix State Machine

![](segment-helix-fsm.png)

### Server-side Consumer State Machine

![](segment-consumer-fsm.png)

### Scenarios

#### Segment Creation

![](segment-creation.png)

#### Happy path commit 1

![](commit-happy-path-1.png)

#### Happy path commit 2

![](commit-happy-path-2.png)

#### Delayed Server

![](delayed-server.png)

#### Committer Failure

![](committer-failed.png)

#### Controller Failure during commit

![](controller-failed.png)

#### Multiple Failures

![](multiple-server-failure.png)

