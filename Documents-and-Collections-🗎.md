Table Of Contents

* [MongoDB Connection in Docker](#mongodb-connection-in-docker)
* [Create Document](#create-document)
* [Collections](#collections)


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