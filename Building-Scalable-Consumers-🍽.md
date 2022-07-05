Table Of Contents

* [Consumer: How It Works?](#consumer-how-it-works)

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
            


