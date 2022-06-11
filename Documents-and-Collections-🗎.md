Table Of Contents

* [MongoDB Connection in Docker](#mongodb-connection-in-docker)
* [Create Document](#create-document)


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