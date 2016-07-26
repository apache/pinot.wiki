# Basic Idea
When the controller creates a new segment for a partition, it puts in the start offset, and an end-criteria (to stop consuming) for the segment in the metadata. The controller appends the new partition to the REALTIME resource’s IDEALSTATE, setting it to ONLINE for the servers that are supposed to consume that partition (as indicated by the appropriate entry in KAFKA_PARTITIONS entry).

As a first implementation, the end-criteria in the metadata points to the table config. It can be used at some point if we want to implement a more fancy end-criteria, perhaps based on traffic or other conditions, something that varies on a per-segment basis. Resolved.

The servers consume events until the end criteria is met. At this time, the servers inform the controller that they are done consuming. 

The controller picks the server that is farthest ahead, and asks other servers to catch up to that offset. One of the servers push the segment to the controller, which is then saved onto the controller storage. This ensures that all servers have the same set of rows for a given segment.
