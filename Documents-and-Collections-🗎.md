Table Of Contents

* [MongoDB Connection in Docker](#mongodb-connection-in-docker)
* [Create Document](#create-document)
* [Collections](#collections)
* [The new MongoDB Shell](#the-new-mongodb-shell)


# MongoDB Connection in Docker

```bash
lyes-s ( ◥◣_◢◤ ) ~/Documents/learning-mongo $ winpty docker exec -it mongodb mongosh

Current Mongosh Log ID: 62a62f286a037bb3f5ea0a30
Connecting to:          mongodb://127.0.0.1:27017/?directConnection=true&serverS
electionTimeoutMS=2000&appName=mongosh+1.5.0
Using MongoDB:          5.0.9
Using Mongosh:          1.5.0

For mongosh info see: https://docs.mongodb.com/mongodb-shell/


To help improve our products, anonymous usage data is collected and sent to MongoDB periodically (https://www.mongodb.com/legal/privacy-policy).
You can opt-out by running the disableTelemetry() command.

Warning: Found ~/.mongorc.js, but not ~/.mongoshrc.js. ~/.mongorc.js will not be loaded.
  You may want to copy or rename ~/.mongorc.js to ~/.mongoshrc.js.

// Use Admin Database
test> use admin
switched to db admin

// Authentication with DB username & password
admin> db.auth("root", "example");

// Connection Success
{ ok: 1 }

// Show Databases
admin> show dbs;
admin   100.00 KiB
config  108.00 KiB
cooker  120.00 KiB
local    72.00 KiB

// Use Cooker Database
admin> use cooker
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

# The new MongoDB Shell

* Please refer to the official documentation available at : https://www.mongodb.com/blog/post/introducing-the-new-shell

Examples : 

## Console Table

```bash

cooker> const results = db.recipes.find({}, {title: 1, prep_time: 1, _id: 1}).toArray()

cooker> console.table(results)
┌─────────┬──────────────────────────────────────┬──────────────────────────┬───────────┐
│ (index) │                 _id                  │          title           │ prep_time │
├─────────┼──────────────────────────────────────┼──────────────────────────┼───────────┤
│    0    │ ObjectId("5e878f5220a4f574c0aa56db") │ 'Maple Smoked Salmon v2' │    15     │
│    1    │ ObjectId("5e6fd805fa98021236426a24") │   'Chicken Soft Tacos'   │    10     │
│    2    │ ObjectId("5e87856d07beb474c074c5ca") │  'Brown Sugar Meatloaf'  │    12     │
│    3    │ ObjectId("5e877cba20a4f574c0aa56da") │        'Pancakes'        │    10     │
│    4    │ ObjectId("5edf1d313260aab97ea0d589") │   'Zucchini Brownies'    │    12     │
│    5    │ ObjectId("5edf1cd43260aab97ea0d588") │       'Apple Pie'        │    25     │
└─────────┴──────────────────────────────────────┴──────────────────────────┴───────────┘

```

## Auto Complete

```bash

cooker> db.recipes.find({ cook_time: {$g} })

db.recipes.find({ cook_time: {$geoIntersects  db.recipes.find({ cook_time: {$geoWithin      db.recipes.find({ cook_time: {$gt             db.recipes.find({ cook_time: {$gte

```