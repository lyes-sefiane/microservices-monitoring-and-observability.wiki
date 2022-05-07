Table Of Contents

  * [What is Restful Web Service ?](#what-is-restful-web-service)
  * [REST Architecture Principles](#rest-architecture-api)
  * [What are Network Devices ?](#what-are-network-devices-)
  * [Objective](#objective)

Related Pages

  * [Technology Stack 📚][technology-stack]
  * [Database Modeling and Design ⛓][database-modeling-and-design]
  * [Architecture & Design 🏗️][architecture-and-design]
  * [Application Test Suite with JUnit 5 & Mockito 🍸][application-test-suite-with-junit-5-&-mockito]
  * [Documentation with OpenAPI/Swagger 🗃️][documentation-with-openApi-swagger]
  * [CRUD Operations with Postman 🚀][crud-operations-with-postman]
  * [Docker Deployment 🐳][docker-deployment]
  * [Flyway DB Schema Migration 🕊][flyway-db-schema-migration]

[home]: https://github.com/lyes-s/network-device-inventory/wiki
[network-device-inventory-rest-api]: https://github.com/lyes-s/network-device-inventory/wiki/Network-Device-Inventory-Service-🧾
[technology-stack]: https://github.com/lyes-s/network-device-inventory/wiki/Technology-Stack-%F0%9F%93%9A
[database-modeling-and-design]: https://github.com/lyes-s/network-device-inventory/wiki/Database-Modeling-and-Design-%E2%9B%93
[architecture-and-design]: https://github.com/lyes-s/network-device-inventory/wiki/Architecture-&-Design-%F0%9F%8F%97%EF%B8%8F
[application-test-suite-with-junit-5-&-mockito]: https://github.com/lyes-s/network-device-inventory/wiki/Application-Test-Suite-with-JUnit-5-&-Mockito-%F0%9F%8D%B8
[documentation-with-openApi-swagger]:https://lyes-s.github.io/network-device-inventory/
[crud-operations-with-postman]: https://github.com/lyes-s/network-device-inventory/wiki/CRUD-Operations-with-Postman-%F0%9F%9A%80
[docker-deployment]: https://github.com/lyes-s/network-device-inventory/wiki/Docker-Deployment-🐳
[flyway-db-schema-migration]: https://github.com/lyes-s/network-device-inventory/wiki/Flyway-DB-Schema-Migration-%F0%9F%95%8A
 

# What is Restful Web Service ?

_"Restful Web Services is a lightweight, maintainable, and scalable service that is built on the REST architecture. Restful Web Service, expose API from your application in a secure, uniform, stateless manner to the calling client. The calling client can perform predefined operations using the Restful service. The underlying protocol for REST is HTTP."_ [[1]](https://www.guru99.com/restful-web-services.html)

# REST Architecture Principles

REST (REpresentational State Transfer) is a set of architectural constraints, not a protocol or a standard. 

In order for an API to be considered RESTful, it has to conform to the following criteria [[2]](https://www.mulesoft.com/resources/api/restful-api) :

```bash
"1. Client-Server: This constraint operates on the concept that the client and the server should be separate from each other and allowed to evolve individually."
```
```bash
"2. Stateless: REST APIs are stateless, meaning that calls can be made independently of one another, and each call contains all of the data necessary to complete itself successfully."
```
```bash
"3. Cache: Because a stateless API can increase request overhead by handling large loads of incoming and outbound calls, a REST API should be designed to encourage the storage of cacheable data."
```
```bash
"4. Uniform Interface: The key to the decoupling client from server is having a uniform interface that allows independent evolution of the application without having the application’s services, or models and actions, tightly coupled to the API layer itself."
```

```bash
"5. Layered System: REST APIs have different layers of their architecture working together to build a hierarchy that helps create a more scalable and modular application."
```
```bash
"6. Code on Demand: Code on Demand allows for code or applets to be transmitted via the API for use within the application."
```

# What are Network Devices ?

_"Hardware devices that are used to connect computers, printers, fax machines and other electronic devices to a network are called network devices. These devices transfer data in a fast, secure and correct way over same or different networks. Network devices may be inter-network or intra-network. Some devices are installed on the device, like NIC card or RJ45 connector, whereas some are part of the network, like router, switch, etc"_ [[3]](https://www.tutorialspoint.com/communication_technologies/communication_technologies_network_devices.htm)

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

