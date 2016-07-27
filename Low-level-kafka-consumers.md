## Basic idea

When the controller creates a new segment for a partition, it puts in the start offset, and an end-criteria (to stop consuming) for the segment in the metadata. The controller appends the new partition to the REALTIME resource’s IDEALSTATE, setting it to ONLINE for the servers that are supposed to consume that partition (as indicated by the appropriate entry in KAFKA_PARTITIONS entry).

As a first implementation, the end-criteria in the metadata points to the table config. It can be used at some point if we want to implement a more fancy end-criteria, perhaps based on traffic or other conditions, something that varies on a per-segment basis. Resolved.

The servers consume events until the end criteria is met. At this time, the servers inform the controller that they are done consuming. 

The controller picks the server that is farthest ahead, and asks other servers to catch up to that offset. One of the servers push the segment to the controller, which is then saved onto the controller storage. This ensures that all servers have the same set of rows for a given segment.

The segments in the server go through a CONSUMING state before they go to ONLINE state. The CONSUMING state indicates that the segment is not yet committed.

We will change the broker to introduce a new routing strategy that prefers ONLINE to CONSUMING segments, and ensures that there is at most one segment in CONSUMING state on a per partition basis in the segments that a query is to be routed to.

The protocol and setup described in the following sections has been validated to work with the code in the branch LLConsumerPrototype

### Design Modifications

The following modifications have not made it to the pictures yet.

#### Commit failure on the server side

When the server experiences a commit failure, it needs to go to to the HOLDING state, and not re-try the commit. Perhaps, in the implementation, it can retry commit once and then go to the HOLDING state. This is because it is possible that the failure is due to a controller switch-over. In that case, the new controller can start afresh with the HOLDING states.

## Zookeeper setup

![](zk-setup.png)

## Server-side Helix State Machine

![](segment-helix-fsm.png)

## Server-side Parition consumer state machine

![](segment-consumer-fsm.png)

## Scenarios

### Segment Creation

![](segment-creation.png)

### Happy path commit 1

![](commit-happy-path-1.png)

### Happy path commit 2

![](commit-happy-path-2.png)

### Delayed Server

![](delayed-server.png)

### Committer failure

![](committer-failed.png)

### Controller failure during commit

![](controller-failed.png)

### Multiple failures

![](multiple-server-failure.png)
