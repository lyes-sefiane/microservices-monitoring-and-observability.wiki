Table Of Contents

* [Create Document](#create-document)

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