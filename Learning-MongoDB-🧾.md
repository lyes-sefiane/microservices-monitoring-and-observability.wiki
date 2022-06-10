Table Of Contents

  * [What Is MongoDB?](#What-Is-MongoDB)
  * [Getting Started](#getting-started)
    * [MongoDB With Docker Environment Setup](#MongoDB-With-Docker-Environment-Setup)
    * [Mongo Express](#mongo-express)
  * [Documents and Collections](#documents-and-collections)
    * [Create Document](#create-document)

# What Is MongoDB?

"_MongoDB is a document database with the scalability and flexibility that you want with the querying and indexing that you need_" [ [1] ](https://www.mongodb.com/what-is-mongodb).

# Getting Started

## MongoDB With Docker Environment Setup

```
version: "3.9"
services:
  mongo:
    image: mongo
    container_name: mongodb
    restart: always
    environment:
      MONGO_INITDB_ROOT_USERNAME: ${MONGO_USER}
      MONGO_INITDB_ROOT_PASSWORD: ${MONGO_PASSWORD}
      MONGO_INITDB_DATABASE: ${MONGODB}
    ports:
      - ${MONGDB_PORT}:${MONGDB_PORT}
    volumes:
      - ./db/init:/docker-entrypoint-initdb.d

  mongo-express:
    image: mongo-express
    container_name: mongo-express
    restart: always
    ports:
      - ${MONGO_EXPRESS_PORT}:${MONGO_EXPRESS_PORT}
    environment:
      ME_CONFIG_MONGODB_ADMINUSERNAME: ${MONGO_USER}
      ME_CONFIG_MONGODB_ADMINPASSWORD: ${MONGO_PASSWORD}
      ME_CONFIG_MONGODB_URL: ${MONGODB_URL}
```

## Docker Compose .env File

```
MONGO_USER=root
MONGO_PASSWORD=example
MONGODB=cooker
MONGODB_URL=mongodb://${MONGO_USER}:${MONGO_PASSWORD}@mongo:27017/
MONGDB_PORT=27017
MONGO_EXPRESS_PORT=8081
```

## Import Data with Mongo Import

* [recipes.json](https://raw.githubusercontent.com/wiki/lyes-s/network-device-inventory/data/recipes.json)
* [users.json](https://raw.githubusercontent.com/wiki/lyes-s/network-device-inventory/data/users.json)

```
mongoimport --db cooker --collection recipes --drop --file /docker-entrypoint-initdb.d/recipes.json --jsonArray
mongoimport --db cooker --collection users --drop --file /docker-entrypoint-initdb.d/users.json --jsonArray
```

## Docker Compose up

```
lyes-s ( ◥◣_◢◤ ) ~/Documents/learning-mongo $ docker-compose -f mongodb.yml --env-file .env up -d

Creating network "learning-mongo_default" with the default driver
Creating mongodb ...
Creating mongo-express ...
Creating mongo-express ... done
Creating mongodb       ... done
```

## Mongo Express

```
URL : http://localhost:8081/
```
### Mongo Express UI

![Image](https://raw.githubusercontent.com/wiki/lyes-s/network-device-inventory/images/mongo-express.PNG)

### Cooker DB

![Image](https://raw.githubusercontent.com/wiki/lyes-s/network-device-inventory/images/cooker-db.PNG)

### Collection Recipes

![Image](https://raw.githubusercontent.com/wiki/lyes-s/network-device-inventory/images/collection-recipes.PNG)

### Collection Users

![Image](https://raw.githubusercontent.com/wiki/lyes-s/network-device-inventory/images/collections-users.PNG)

# Documents and Collections

## MongoDB Connection in Docker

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

```
// Preparing a document
> doc = { "title": "Tacos", "desc" : "Yummie tacos", "cook_time" : 20 };

{ "title" : "Tacos", "desc" : "Yummie tacos", "cook_time" : 20 }

// Insert the document "doc" to "recipes" Collection
> db.recipes.insertOne(doc)

// Success.
{
        "acknowledged" : true,
        "insertedId" : ObjectId("62a29c6859e7529499943d7c")
}
```

## Using .find() to Query Documents

```
// Find All Documents in "recipes" Collection
> db.recipes.find()

// Return Document(s) with an ID (it contains an encoded daytime) 
{ "_id" : ObjectId("62a29c6859e7529499943d7c"), "title" : "Tacos", "desc" : "Yummie tacos", "cook_time" : 20 }

// Find All Documents in "recipes" Collection and Display it with Pretty Print
> db.recipes.find().pretty()

// Return Document(s) and Display it Pretty 
{
        "_id" : ObjectId("62a29c6859e7529499943d7c"),
        "title" : "Tacos",
        "desc" : "Yummie tacos",
        "cook_time" : 20
}
```