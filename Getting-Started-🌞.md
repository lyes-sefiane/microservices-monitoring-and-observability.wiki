Table Of Contents

* [What Is Kafka?](#What-Is-Kafka)
* [Basic Concepts](#Basic-Concepts)
  * [Messages](#Messages)
  * [Topics](#Topics)
  * [Kafka Brokers](#Kafka-Brokers)
  * [Logs in Kafka](#Logs-in-Kafka)
  * [Producers and Consumers](#Producers-and-Consumers)
  * [Zookeeper](#Zookeeper)


# What Is Kafka?
_Apache Kafka is an open-source distributed event streaming platform used by thousands of companies for high-performance data pipelines, streaming analytics, data integration, and mission-critical applications._ [[1]](https://kafka.apache.org/)

# Basic Concepts

## Messages
A Kafka message is the unit of data that is collected, stored and distributed by Kafka. It is also called an event. 

A message can be any piece of data (row, record, map, blob etc...).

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

Source [[2]](https://www.linkedin.com/learning/apache-kafka-essential-training-getting-started/getting-started-with-apache-kafka?autoplay=false)

<p align="center">
<img src="https://raw.githubusercontent.com/wiki/lyes-s/network-device-inventory/images/kafka-topic.PNG" width="100%">
</p>

## Kafka Brokers

A broker is a running Kafka instance. It is a physical process that runs on the base operating system and executes all Kafka functions. 

A Kafka process listens on a specific port. Usually this is 9092 (it's configurable). It receives messages from producers and stores them locally in logs. Consumers subscribe to specific topics within the Kafka broker. The broker keeps track of all active consumers. It also keep a heartbeat with every consumer. So when a consumer dies, it ca track and reset.

Kafka brokers manage the life cycle of topics. They track and manage topic partitions as well as the corresponding partition logs.

Multiple Kafka brokers can be clustered together to form a single Kafka cluster. Within a Kafka cluster, there is one Kafka broker instance that will act as the active controller for that cluster.

In addition, each partition will have a corresponding broker as its leader. The leader then manages that specific partition. 

A Kafka broker also takes care of replicating topic partitions across multiple brokers. In case one broker goes down, the other brokers can take over the corresponding topic partitions (this provides fault tolerance for Kafka).       

Source [[2]](https://www.linkedin.com/learning/apache-kafka-essential-training-getting-started/getting-started-with-apache-kafka?autoplay=false)
<p align="center">
<img src="https://raw.githubusercontent.com/wiki/lyes-s/network-device-inventory/images/kafka-broker.PNG" width="100%">
</p>            

## Logs in Kafka

Kafka logs are the physical files in which data is stored before being consumed by the consumers. They are managed by Kafka brokers. Each broker has an assigned log directory where it stores the log files. 

There are multiple log files created in Kafka. Each broker will have its own log directory. In this directory there are separate files for each topic and partition.  

Data in Kafka is only kept for a configured interval of time (7 days by default). A separate thread in Kafka keeps pruning files that are over the configured interval of time. Log files are an important consideration for managing a Kafka instance since they influence the amount of physical space that needs to be provisioned. Lack of space would lead to the broker rejecting data from producers and a breakdown of data processing pipelines.  

All configuration fir Kafka is in the server.properties file under the config folder of the Kafka installation root folder. 

```
$KAFKA_ROOT/config/server.properties:log.dirs
```       

## Producers and Consumers
## Zookeeper
