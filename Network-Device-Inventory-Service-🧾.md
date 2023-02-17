Table Of Contents

  * [Technology Stack 📚][technology-stack]
  * [Definitions][definitions]
  * [Network Device Inventory Service 🧾][network-device-inventory-rest-api]
    * [Database Modeling and Design ⛓][database-modeling-and-design]
    * [Architecture & Design 🏗️][architecture-and-design]
    * [JUnit 5 & Mockito Test Suite 🍸][application-test-suite-with-junit-5-&-mockito]
    * [OpenAPI/Swagger Documentation 🗃️][documentation-with-openApi-swagger]
    * [CRUD Operations with Postman 🚀][crud-operations-with-postman]
    * [Inventory Profile Deployment 🐳][docker-deployment]
    * [Flyway DB Schema Migration 🕊][flyway-db-schema-migration]
  * [Monitoring][monitoring]
    * [Architecture and Design][monitoring-architecture-and-design]
    * [Prometheus][prometheus]
    * [Slack Alerts][slack-alerts]
    * [Alert Manager][alert-manager]
    * [Grafana][grafana]
    * [Firing Alerts Simulation][firing-alerts-simulation]
  * [Snyk: Securing Code, Dependencies, Containers and Infrastructure as Code][snyk]
  * [SonarCloud: Code Quality and Code Security][sonar-cloud]
  * [CircleCI: Continuous Integration and Delivery][circle-ci]

# Objective

The purpose of this application is to expose a graph representation of Network Devices with a [relational approach](https://github.com/lyes-s/network-device-inventory/wiki/Database-Modeling-and-Design-%E2%9B%93#entity-relationship-e-r-model) as RESTful Web Service, developed with Java ecosystem ( [Technology Stack ❤ ](https://github.com/lyes-s/network-device-inventory/wiki/Technology-Stack-%F0%9F%93%9A) ), leveraging [HTTP methods](https://lyes-s.github.io/network-device-inventory/) described by the RFC 2616 protocol with the following requests :

* GET to fetch Network Device(s)
* PUT to alter a Network Device
* POST to create a Network Device
* DELETE to eliminate a Network Device

```JSON
[
    {
        "address": "10.133.13.12",
        "elementType": "router",
        "neighbors": [
            {
                "address": "10.133.13.13",
                "cost": 2
            },
            {
                "address": "10.133.13.14",
                "cost": 3
            },
            {
                "address": "10.133.13.15",
                "cost": 1
            }
        ],
        "links": [
            {
                "rel": "self",
                "href": "http://localhost:8080/inventory/api/v1/network-devices/10.133.13.12"
            }
        ]
    },
    {
        "address": "10.133.13.13",
        "elementType": "server",
        "neighbors": [],
        "links": [
            {
                "rel": "self",
                "href": "http://localhost:8080/inventory/api/v1/network-devices/10.133.13.13"
            }
        ]
    },
    {
        "address": "10.133.13.14",
        "elementType": "wireless router",
        "neighbors": [
            {
                "address": "10.133.13.16",
                "cost": 5
            }
        ],
        "links": [
            {
                "rel": "self",
                "href": "http://localhost:8080/inventory/api/v1/network-devices/10.133.13.14"
            }
        ]
    },
    {
        "address": "10.133.13.15",
        "elementType": "switch",
        "neighbors": [
            {
                "address": "10.133.13.17",
                "cost": 4
            },
            {
                "address": "10.133.13.18",
                "cost": 4
            },
            {
                "address": "10.133.13.19",
                "cost": 4
            }
        ],
        "links": [
            {
                "rel": "self",
                "href": "http://localhost:8080/inventory/api/v1/network-devices/10.133.13.15"
            }
        ]
    },
    {
        "address": "10.133.13.16",
        "elementType": "laptop",
        "neighbors": [],
        "links": [
            {
                "rel": "self",
                "href": "http://localhost:8080/inventory/api/v1/network-devices/10.133.13.16"
            }
        ]
    },
    {
        "address": "10.133.13.17",
        "elementType": "desktop computer",
        "neighbors": [
            {
                "address": "10.133.13.18",
                "cost": 0
            },
            {
                "address": "10.133.13.19",
                "cost": 0
            }
        ],
        "links": [
            {
                "rel": "self",
                "href": "http://localhost:8080/inventory/api/v1/network-devices/10.133.13.17"
            }
        ]
    },
    {
        "address": "10.133.13.18",
        "elementType": "desktop computer",
        "neighbors": [
            {
                "address": "10.133.13.19",
                "cost": 0
            }
        ],
        "links": [
            {
                "rel": "self",
                "href": "http://localhost:8080/inventory/api/v1/network-devices/10.133.13.18"
            }
        ]
    },
    {
        "address": "10.133.13.19",
        "elementType": "desktop computer",
        "neighbors": [],
        "links": [
            {
                "rel": "self",
                "href": "http://localhost:8080/inventory/api/v1/network-devices/10.133.13.19"
            }
        ]
    }
]
```
[12-factor]: https://github.com/lyes-s/network-device-inventory/wiki/The-Twelve-Factor-App-Methodology-%F0%9F%94%A5
[technology-stack]: https://github.com/lyes-s/network-device-inventory/wiki/Technology-Stack-%F0%9F%93%9A
[definitions]: https://github.com/lyes-s/network-device-inventory/wiki/Definitions
[network-device-inventory-rest-api]: https://github.com/lyes-s/network-device-inventory/wiki/Network-Device-Inventory-Service-🧾
[database-modeling-and-design]: https://github.com/lyes-s/network-device-inventory/wiki/Database-Modeling-and-Design-%E2%9B%93
[architecture-and-design]: https://github.com/lyes-s/network-device-inventory/wiki/Architecture-&-Design-%F0%9F%8F%97%EF%B8%8F
[application-test-suite-with-junit-5-&-mockito]: https://github.com/lyes-s/network-device-inventory/wiki/Application-Test-Suite-with-JUnit-5-&-Mockito-%F0%9F%8D%B8
[documentation-with-openApi-swagger]:https://app.swaggerhub.com/apis-docs/lye-s/network-device_inventory/1.0
[crud-operations-with-postman]: https://github.com/lyes-s/network-device-inventory/wiki/CRUD-Operations-with-Postman-%F0%9F%9A%80
[docker-deployment]: https://github.com/lyes-s/network-device-inventory/wiki/Docker-Deployment-🐳
[flyway-db-schema-migration]: https://github.com/lyes-s/network-device-inventory/wiki/Flyway-DB-Schema-Migration-%F0%9F%95%8A
[network-graph-service]: https://github.com/lyes-s/network-device-inventory/wiki/Network-Graph-Service-%F0%9F%8C%9F
[getting-started]: https://github.com/lyes-s/network-device-inventory/wiki/Getting-Started-%F0%9F%98%88
[apache-fafka-building-scalable-applications]: https://github.com/lyes-s/network-device-inventory/wiki/Apache-Kafka-:-Building-Scalable-Applications-%E2%9D%84%EF%B8%8F
[learning-mongo-db]: https://github.com/lyes-s/network-device-inventory/wiki/MongoDB-:-Build-Faster.-Build-Smarter-%F0%9F%A7%BE
[documents-and-collections]: https://github.com/lyes-s/network-device-inventory/wiki/Documents-and-Collections-%F0%9F%97%8E
[querying]: https://github.com/lyes-s/network-device-inventory/wiki/Querying-%F0%9F%8F%B9
[data-and-schema-modelig]: https://github.com/lyes-s/network-device-inventory/wiki/Indexes-%E2%98%9D%EF%B8%8F
[server-administration]: https://github.com/lyes-s/network-device-inventory/wiki/Server-Administration-%E2%9A%99%EF%B8%8F 
[monitoring]: https://github.com/lyes-s/network-device-inventory/wiki/Monitoring
[monitoring-architecture-and-design]: https://github.com/lyes-s/network-device-inventory/wiki/Monitoring-Architecture-and-Design
[grafana]: https://github.com/lyes-s/network-device-inventory/wiki/Grafana
[prometheus]: https://github.com/lyes-s/network-device-inventory/wiki/Prometheus
[slack-alerts]: https://github.com/lyes-s/network-device-inventory/wiki/Slack-Alerts
[alert-manager]: https://github.com/lyes-s/network-device-inventory/wiki/Alert-Manager
[firing-alerts-simulation]: https://github.com/lyes-s/network-device-inventory/wiki/Firing-Alerts-Simulation
[circle-ci]: https://github.com/lyes-s/network-device-inventory/wiki/CircleCI-Continuous-Integration-and-Delivery
[sonar-cloud]: https://github.com/lyes-s/network-device-inventory/wiki/SonarCloud-Code-Quality-and-Code-Security
[snyk]: https://github.com/lyes-s/network-device-inventory/wiki/Snyk-Securing-Code,-Dependencies,-Containers-and-Infrastructure-as-Code
[solid]: https://github.com/lyes-s/network-device-inventory/wiki/The-SOLID-Design-Principles-%F0%9F%91%A8%E2%80%8D%F0%9F%8E%93
[getting-started-kafka]: https://github.com/lyes-s/network-device-inventory/wiki/Getting-Started-%F0%9F%8C%9E
[prerequisites]: https://github.com/lyes-s/network-device-inventory/wiki/Prerequisites-%F0%9F%91%BD
[command-line]: https://github.com/lyes-s/network-device-inventory/wiki/Using-The-Kafka-Command-Line-%E2%8C%A8%EF%B8%8F
[kafka-partitions-and-groups]:https://github.com/lyes-s/network-device-inventory/wiki/Kafka-Partitions-and-Groups-%F0%9F%A7%99%F0%9F%8F%BD%E2%80%8D%E2%99%82%EF%B8%8F
[Kafka-Scaling-Concepts]: https://github.com/lyes-s/network-device-inventory/wiki/Kafka-Scaling-Concepts-%F0%9F%9B%B0
[Building-Kafka-Cluster]: https://github.com/lyes-s/network-device-inventory/wiki/Building-a-Kafka-Cluster-%E2%98%84%EF%B8%8F
[Building-Scalable-Producers]: https://github.com/lyes-s/network-device-inventory/wiki/Building-Scalable-Producers-%F0%9F%A5%A7
[Building-Scalable-Consumers]: https://github.com/lyes-s/network-device-inventory/wiki/Building-Scalable-Consumers-%F0%9F%8D%BD
[Kafka-Best-Practices]: https://github.com/lyes-s/network-device-inventory/wiki/Kafka-Best-Practices-%F0%9F%8F%86
[Spring-Application-Events]: https://github.com/lyes-s/network-device-inventory/wiki/Spring-:-Application-Events-%F0%9F%8E%86
[Exploring-the-Power-of-Spring-Events]: https://github.com/lyes-s/network-device-inventory/wiki/Exploring-the-Power-of-Spring-Events-%F0%9F%A6%B8%F0%9F%8F%BC%E2%80%8D%E2%99%82%EF%B8%8F
[Implementing-Custom-Spring-Events]: https://github.com/lyes-s/network-device-inventory/wiki/Implementing-Custom-Spring-Events-%E2%98%83%EF%B8%8F
[Async-and-Filtering-Events]: https://github.com/lyes-s/network-device-inventory/wiki/Async-and-Filtering-Events-%F0%9F%9A%A6
[Transaction-Bound-Events]: https://github.com/lyes-s/network-device-inventory/wiki/Transaction-Bound-Events-%F0%9F%92%AB
[Microservices-Design-Patterns]: https://github.com/lyes-s/network-device-inventory/wiki/Microservices-:-Design-Patterns-%E2%9A%96%EF%B8%8F
[Decomposition Patterns]: https://github.com/lyes-s/network-device-inventory/wiki/Decomposition-Patterns-%F0%9F%91%90%F0%9F%8F%BC