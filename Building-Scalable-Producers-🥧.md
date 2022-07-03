Table Of Contents

* [Producer Internals](#Producer-Internals)
* [Producer Publishing Options](#Producer-Publishing-Options)
  * [Synchronous Mode](#Synchronous-Mode)
  * [Asynchronous Mode with No-Check](#Asynchronous-Mode-with-No-Check)
  * [Asynchronous Mode with Callback ](#Asynchronous-Mode-with-Callback)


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

# Producer Publishing Options

## Synchronous Mode

In this case the client code sends the message to the local producer, it then waits for the message to be actually sent to Kafka and the acknowledgement received. The host thread is blocked until the acknowledgement received. So if there any errors in sending the same thread can process the error before moving on to the next message. 

The call returns a **RecordMetaData** object which contains information the partition of the message published to and the Kafka offset for the message in that partition. This method is simple, ensures guaranteed message delivery and has the ability to process errors in the same thread. The thread can either try republishing or skip the message. Given that it is synchronous, this method is slow as it waits for the network round trip to the Kafka broker which intern needs to write and replicate the data. 

It does not explore the batch publishing capability of the producer as it publishes one message at a time. 


## Asynchronous Mode with No-Check

Also called **Fire and Forget Method**.

The client sends the message to the local producer but does not wait for acknowledgement. The host thread is not blocked but it moves on to further processing. The local producer caches the message in batches and a separate thread publishes it to Kafka.

This method has low latency and scaling from the client side as the client thread does not wait for acknowledgement. Failures are not tracked an retried, so there is the possibility of missed messages in case network failures.  

## Asynchronous Mode with Callback       

The client sends the message to the local producer and it also provides a callback function to process the results. The client moves on with further processing and does not blocked.

The local producer caches and then uses a separate thread to publish to Kafka. When results are returned by Kafka, the callback function is called with the **RecordMetaData** object or with the **exceptions** encountered. 

It is up to the client now to take action. This has low latency as the client code is not blocked but the error handling can get complex especially if message ordering is needed.     
  
           
