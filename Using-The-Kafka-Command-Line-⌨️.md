Table Of Contents

* [Kafka Client Scripts](#kafka-client-scripts)

# Kafka Client Scripts

## Kafka Single Node

* Docker Compose YML File

```yml
version: '3.9'

services:
  zookeeper:
    image: bitnami/zookeeper:latest
    container_name: zookeeper
    restart: unless-stopped
    ports:
      - ${ZOOKEEPER_PORT}:${ZOOKEEPER_PORT}
    environment:
      - ALLOW_ANONYMOUS_LOGIN=${ALLOW_ANONYMOUS_LOGIN}

  kafka:
    image: bitnami/kafka:latest
    container_name: kafka-broker
    restart: unless-stopped
    ports:
      - ${KAFKA_PORT_1}:${KAFKA_PORT_1}
      - ${KAFKA_PORT_2}:${KAFKA_PORT_2}
    depends_on:
      - zookeeper      
    environment:
      - KAFKA_CFG_LISTENER_SECURITY_PROTOCOL_MAP=INTERNAL:${KAFKA_CFG_LISTENER_SECURITY_PROTOCOL_MAP_INTERNAL},EXTERNAL:${KAFKA_CFG_LISTENER_SECURITY_PROTOCOL_MAP_EXTERNAL}
      - KAFKA_CFG_LISTENERS=INTERNAL:${KAFKA_CFG_LISTENERS_INTERNAL},EXTERNAL:${KAFKA_CFG_LISTENERS_EXTERNAL}
      - KAFKA_CFG_ADVERTISED_LISTENERS=INTERNAL:${KAFKA_CFG_ADVERTISED_LISTENERS_INTERNAL},EXTERNAL:${KAFKA_CFG_ADVERTISED_LISTENERS_EXTERNAL}
      - KAFKA_CFG_ZOOKEEPER_CONNECT=${KAFKA_CFG_ZOOKEEPER_CONNECT}
      - KAFKA_INTER_BROKER_LISTENER_NAME=${KAFKA_INTER_BROKER_LISTENER_NAME}
      - ALLOW_PLAINTEXT_LISTENER=${ALLOW_PLAINTEXT_LISTENER}
```


* Environment Variables

```python
KAFKA_HOST=kafka
ZOOKEEPER_HOST=zookeeper
ZOOKEEPER_PORT=2181
KAFKA_PORT_1=9092
KAFKA_PORT_2=29092
KAFKA_CFG_LISTENER_SECURITY_PROTOCOL_MAP_INTERNAL=PLAINTEXT
KAFKA_CFG_LISTENER_SECURITY_PROTOCOL_MAP_EXTERNAL=PLAINTEXT
KAFKA_CFG_LISTENERS_INTERNAL=//:29092
KAFKA_CFG_LISTENERS_EXTERNAL=//:9092
KAFKA_CFG_ADVERTISED_LISTENERS_INTERNAL=//${HOST}:${KAFKA_PORT_2}
KAFKA_CFG_ADVERTISED_LISTENERS_EXTERNAL=//localhost:${KAFKA_PORT_1}
KAFKA_CFG_ZOOKEEPER_CONNECT=${ZOOKEEPER_HOST}:${ZOOKEEPER_PORT}
KAFKA_INTER_BROKER_LISTENER_NAME=INTERNAL
ALLOW_ANONYMOUS_LOGIN=yes
ALLOW_PLAINTEXT_LISTENER=yes
```

* Docker Compose UP

```eclipse
lyes-s ( ◥◣_◢◤ ) ~/Documents/Kafka $ docker-compose --env-file .env up -d
Creating network "kafka_default" with the default driver
Pulling zookeeper (bitnami/zookeeper:latest)...
latest: Pulling from bitnami/zookeeper
Digest: sha256:792ef04ed5dcda699ffa367df42438b35268a3cf282246e77940628dd5faec5e
Status: Downloaded newer image for bitnami/zookeeper:latest
Pulling kafka (bitnami/kafka:latest)...
latest: Pulling from bitnami/kafka
Digest: sha256:f2b0570a5c14687e05997df4f051a78378bfb1299ac824eee6a1ad6dc209d4d7
Status: Downloaded newer image for bitnami/kafka:latest
Creating zookeeper ...
Creating zookeeper ... done
Creating kafka-broker ...
Creating kafka-broker ... done
```
* Docker Container List

```bash
lyes-s ( ◥◣_◢◤ ) ~/Documents/Kafka $ docker container ls -a
CONTAINER ID   IMAGE                      COMMAND                  CREATED         STATUS         PORTS                                                  NAMES
7d82edc2ffe3   bitnami/kafka:latest       "/opt/bitnami/script…"   7 minutes ago   Up 7 minutes   0.0.0.0:9092->9092/tcp, 0.0.0.0:29092->29092/tcp       kafka-broker
5e16657490db   bitnami/zookeeper:latest   "/opt/bitnami/script…"   7 minutes ago   Up 7 minutes   2888/tcp, 3888/tcp, 0.0.0.0:2181->2181/tcp, 8080/tcp   zookeeper

```




