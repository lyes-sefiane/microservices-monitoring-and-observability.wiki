Table Of Contents

* [What Is Kafka?](#What-Is-Kafka)
* [Basic Concepts](#Basic-Concepts)


# What Is Kafka?
_Apache Kafka is an open-source distributed event streaming platform used by thousands of companies for high-performance data pipelines, streaming analytics, data integration, and mission-critical applications._ [[1]](https://kafka.apache.org/)

# Basic Concepts

## Messages
A Kafka message is the unit of data that is collected, stored and distributed by Kafka. It is also called an event. 

A message can be any piece of data (row, record, map, bloc etc...).

Kafka treats all messages as a byte array. The structure is imposed by Publisher and understood by the Consumer. 

The size limits exists in Kafka and it is configurable (default 1 MB).

### Messages Content 

- Key : defined by the producer of the message
  - Not mandatory and also don't need to be unique
  - Used for partitioning
- Value : Content of the message. It's a byte array and the semantics of the value is user defined
- Timestamp : Every message is automatically timestamped by Kafka. Kafka supports two type of automatic time-stamping. 
  - Event time : when the message producer creates a timestamp.
  - Ingestion time : where the Kafka broker timestamp it. (configurable) 

### Message Example 

Message 1 : Json format

```json
key=1001
value={
  "id" : 1001,
  "name" : "Bob"
}
```

Message 2 : CSV format

* Kafka assigns a random key when it's not provided by the producer 

```json
value="2022-06-26", "182.188.192.1", "200 OK"
```

Message 3 : Image format
```json
key="Customer101"
Value=1001101001010100101010100001111010100010101101010010000
```
Note

* All these messages are internally stored by Kafka as byte arrays. Hence the content can take any form as long as the producers and consumers agree on the format.

## Topics

Topics in Kafka hold and manage messages. It can be considered as a queue for similar messages (in practice). 

Kafka support multiple topics per Kafka instance. 

Each topic support multiple Producers and Consumers to publish data to the topic concurrently.  

Each topic has multiple partitions that physically split data across multiple files.

<p align="center">
<img src="https://raw.githubusercontent.com/wiki/lyes-s/network-device-inventory/images/kafka-topic.PNG" width="100%">
</p>

## Kafka Brokers
## Logs in Kafka
## Producers and Consumers
## Zookeeper
