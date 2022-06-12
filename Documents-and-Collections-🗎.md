Table Of Contents

* [MongoDB Connection in Docker](#mongodb-connection-in-docker)
* [Create Document](#create-document)
* [Collections](#collections)


# MongoDB Connection in Docker

```
lyes-s ( ◥◣_◢◤ ) ~/Documents/learning-mongo $ docker exec -it mongodb mongo

MongoDB shell version v5.0.9
connecting to: mongodb://127.0.0.1:27017/?compressors=disabled&gssapiServiceName=mongodb
Implicit session: session { "id" : UUID("29b03d8f-4a41-451a-9ca7-c4a28a091816") }
MongoDB server version: 5.0.9
================
Warning: the "mongo" shell has been superseded by "mongosh",
which delivers improved usability and compatibility.The "mongo" shell has been deprecated and will be removed in
an upcoming release.
For installation instructions, see
https://docs.mongodb.com/mongodb-shell/install/
================
// Use Admin Database
> use admin
switched to db admin

// Authentication with DB username & password
> db.auth("root", "example");

// Connection Success
1

// Show Databases
> show dbs;
admin   0.000GB
config  0.000GB
cooker  0.000GB
local   0.000GB

// Use Cooker Database
> use cooker
switched to db cooker
```

# Create Document

## What is a Document ?

MongoDB documents are field-value pairs stored in a JSON like format called BSON (Binary JSON).

## Using .insertOne() to Insert a Document to a Collection

Please refer to : [Create One Document](https://github.com/lyes-s/network-device-inventory/wiki/Querying-%F0%9F%8F%B9#create-one-document)

# Collections

## What is a Collection ?

A collection is a grouping of MongoDB documents.

```
> show collections

recipes
users
```