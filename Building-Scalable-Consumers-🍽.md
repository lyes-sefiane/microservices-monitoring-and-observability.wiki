Table Of Contents

* [Consumer: How It Works?](#consumer-how-it-works)
* [Batching Message Consumption](#Batching-Message-Consumption)

# Consumer: How It Works?

Kafka consumers are typically part of **consumer groups**, each consumer group has a **group coordinator** associated with it.

## Group coordinator

* The group coordinator is a Kafka broker in the same Kafka cluster. The controller designate a group coordinator when a new consumer group is used to access Kafka.
* It keeps track of all the active consumers in the consumer group.
* It receives heartbeats from the consumer. When a consumer connects to Kafka, it established this heartbeat with the corresponding group coordinator. When the heartbeat stops, the coordinator senses that the consumer has done and proceeds to trigger re-balancing of the partitions among other consumers in the same consumer group. Similarly, when a new consumer is added to the group, re-balancing is triggered.        

## Group Leader

Each consumer group has a consumer leader. 

* A consumer leader is
    * A consumer in the same consumer group.
    * The first consumer to join the group.
    * It receives information about all the other consumers in the group through the group coordinator. 
    * It is responsible for assigning partitions to all consumers in the group. 
    * It works with the group coordinator for re-balancing. When the group coordinator sees a new consumer being added or an existing consumer going down, it requests the group leader for reallocation of partitions. This is then propagated to the individual consumers and they start listening on that new set of  assigned partitions.  
    * When the group coordinator or the group leader themselves go down, that responsibility is transferred to other brokers and consumers in the group respectively.

# Batching Message Consumption  

## Consumer Polling and Batching

* Consumers **Poll** Kafka periodically for new messages. The poll interval is **configurable** through the poll method.
* Each consumer is allocated a set of partitions to work with. Consumers **poll corresponding partition leaders** for new messages.
* When a consumer poll, a batch of messages are returned from Kafka when new messages are available. The bigger the batch sizes and higher the poll interval, the lower of the round trips and request overloads (Batching helps optimize network round-trips).
* Large sizes and poll intervals directly impact the latency of processing. 
* It is required to choose the right parameters (based on the use case) to balance between round-trips and latency.    

## Batching Parameters 

( Source [[1]](https://www.linkedin.com/learning/apache-kafka-essential-training-building-scalable-applications?autoplay=false) )

Please refer to the official documentation available at https://kafka.apache.org/documentation/#consumerconfigs for more information

<p align="center">
<img src="https://raw.githubusercontent.com/wiki/lyes-s/network-device-inventory/images/kafka-batching-param.PNG" width="100%">
</p> 

               
            


