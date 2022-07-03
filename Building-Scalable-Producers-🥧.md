Table Of Contents

* [Producer Internals](#Producer-Internals)

# Producer Internals

The Kafka producer is a client library that is **embedded within the client** which is usually written in a programming language like Java, Scala or Python.  

When a Kafka producer is created by the main program it receives various configuration information, the key among them being the list of bootstrap servers (We need to specify at least one bootstrap server for Kafka). The producer then **contacts that bootstrap server** and **collects metadata**. It first collects information about **all the Kafka brokers in the cluster**. It also **receives information about topics, their partitions and partition leaders**. 

It also subscribes to changes in the metadata and keep track of them.  

## Publishing Messages

Clients sends a Producer Record using the **send() method**.

The first thing the producer does is to serialize the message with the **key** and the **value** serializers setup in the Kafka connection properties.

Next comes the partition selection. The partition for the message is selected by the producer not by Kafka cluster. If the message has the key then the producer will use **hash partitioning** to identify the given partition, else it will **use a round Robin** method.  

The producer maintains a local batch for each partition which is in a memory cache. The message is then added to the corresponding partition batch.

A separate producer thread is used to push each batch to the corresponding partition leader broker at periodic intervals (This interval is configurable).        

Once the partition leader has received and processed the message the producer will receive an acknowledgement which it will pass to the host program.   
           
