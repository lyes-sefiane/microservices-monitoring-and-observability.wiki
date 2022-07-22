<H1 align="center"> Welcome to the Network Devices Microservices! </H1>
<p align="center">
<img src="https://raw.githubusercontent.com/wiki/lyes-s/network-device-inventory/images/microservice.png" width="50%">
</p>

Table Of Contents

  * [Prerequisites 👽][prerequisites]
    * [The Twelve Factor App Methodology 🔥][12-factor]
    * [The SOLID Design Principles 👨‍🎓][solid]
    * [Microservices : Design Patterns ⚖️][Microservices-Design-Patterns]
      * [Decomposition Patterns 👐🏼][Decomposition Patterns]
    * [Spring : Application Events 🎆][Spring-Application-Events]
      * [Exploring the Power of Spring Events 🦸🏼‍♂️][Exploring-the-Power-of-Spring-Events]
      * [Implementing Custom Spring Events ☃️][Implementing-Custom-Spring-Events]
      * [Async and Filtering Events 🚦][Async-and-Filtering-Events]
      * [Transaction Bound Events 💫][Transaction-Bound-Events]
    * [Apache Kafka : Building Scalable Applications ❄️][apache-fafka-building-scalable-applications]
      * [Getting Started 🌞][getting-started-kafka]
      * [Using The Kafka Command Line ⌨️][command-line]
      * [Kafka Partitions and Groups 🧙🏽‍♂️][kafka-partitions-and-groups]
      * [Kafka Scaling Concepts 🛰][Kafka-Scaling-Concepts]
      * [Building a Kafka Cluster ☄️][Building-Kafka-Cluster]
      * [Building Scalable Producers 🥧][Building-Scalable-Producers]
      * [Building Scalable Consumers 🍽][Building-Scalable-Consumers]
      * [Kafka Best Practices 🏆][Kafka-Best-Practices]
    * [MongoDB : Build Faster. Build Smarter 🧾][learning-mongo-db]
      * [Getting Started 😈][getting-started]
      * [Documents and Collections 🗎][documents-and-collections]
      * [Querying 🏹][querying]
      * [Indexes ☝️][data-and-schema-modelig]
      * [Server Administration ⚙️][server-administration]
  * [Network Device Inventory Service 🧾][network-device-inventory-rest-api]
    * [Technology Stack 📚][technology-stack]
    * [Database Modeling and Design ⛓][database-modeling-and-design]
    * [Architecture & Design 🏗️][architecture-and-design]
    * [JUnit 5 & Mockito Test Suite 🍸][application-test-suite-with-junit-5-&-mockito]
    * [OpenAPI/Swagger Documentation 🗃️][documentation-with-openApi-swagger]
    * [CRUD Operations with Postman 🚀][crud-operations-with-postman]
    * [Inventory Profile Deployment 🐳][docker-deployment]
    * [Flyway DB Schema Migration 🕊][flyway-db-schema-migration]
  * [Network Graph Service 🌟][network-graph-service]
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


[technology-stack]: https://github.com/lyes-s/network-device-inventory/wiki/Technology-Stack-%F0%9F%93%9A
[12-factor]: https://github.com/lyes-s/network-device-inventory/wiki/The-Twelve-Factor-App-Methodology-%F0%9F%94%A5
[network-device-inventory-rest-api]: https://github.com/lyes-s/network-device-inventory/wiki/Network-Device-Inventory-Service-🧾
[database-modeling-and-design]: https://github.com/lyes-s/network-device-inventory/wiki/Database-Modeling-and-Design-%E2%9B%93
[architecture-and-design]: https://github.com/lyes-s/network-device-inventory/wiki/Architecture-&-Design-%F0%9F%8F%97%EF%B8%8F
[application-test-suite-with-junit-5-&-mockito]: https://github.com/lyes-s/network-device-inventory/wiki/Application-Test-Suite-with-JUnit-5-&-Mockito-%F0%9F%8D%B8
[documentation-with-openApi-swagger]:https://app.swaggerhub.com/apis-docs/lye-s/network-device_inventory/1.0
[crud-operations-with-postman]: https://github.com/lyes-s/network-device-inventory/wiki/CRUD-Operations-with-Postman-%F0%9F%9A%80
[docker-deployment]: https://github.com/lyes-s/network-device-inventory/wiki/Docker-Deployment-%F0%9F%90%B3
[flyway-db-schema-migration]: https://github.com/lyes-s/network-device-inventory/wiki/Flyway-DB-Schema-Migration-%F0%9F%95%8A
[network-graph-service]: https://github.com/lyes-s/network-device-inventory/wiki/Network-Graph-Service-%F0%9F%8C%9F
[apache-fafka-building-scalable-applications]: https://github.com/lyes-s/network-device-inventory/wiki/Apache-Kafka-:-Building-Scalable-Applications-%E2%9D%84%EF%B8%8F
[learning-mongo-db]: https://github.com/lyes-s/network-device-inventory/wiki/MongoDB-:-Build-Faster.-Build-Smarter-%F0%9F%A7%BE
[getting-started]: https://github.com/lyes-s/network-device-inventory/wiki/Getting-Started-%F0%9F%98%88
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