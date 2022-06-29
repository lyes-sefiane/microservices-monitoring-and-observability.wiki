Table Of Contents

* [Partitions](#Partitions)
* [Creating Topics with Partitions](#Creating-Topics-with-Partitions)

# Partitions

Each topic in Kafka can contain multiple partitions. A topic can have 1-n partitions. The number of partitions are set up during topic creation. The maximum number of partitions per cluster and per topic varies by the specific version of Kafka. 

Partitions allow Kafka to scale by parallelizing ingestion, storage and consumption of messages. It provides horizontal scalability. However, creating too many partitions may result in increase memory usage and file handles.

Each partition has separate physical log files which will rollover as they reach reconfigured sizes. A given massage in Kafka is stored in only 1 partition. Each partition is assigned a broker process, known as its leader broker. In order to write to a specific partition, the message needs to be sent to its corresponding leader. The leader takes care of updating its log file as well as replicating that partition to other copies. The leader will also send data to the subscribers of the partition.

With multiple partitions for a topic, consumers can share workloads through consumer groups. Partitions ca also be replicated for fault tolerance purposes.

Each published message gets stored in only 1 partition. If the partition is replicated, each replicated copy will also get an instance of this message.

Message ordering is guaranteed **only within a partition**.

The partition for a message is determined by its message key. Kafka uses a hashing function to allocate a partition based on the message key. Messages with the same key will always end up in the same partition (same message key = same partition).   

# Creating Topics with Partitions



