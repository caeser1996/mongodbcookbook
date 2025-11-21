# Update Operations in MongoDB

## Update One Document

### mongosh

```javascript
// Update single document
db.users.updateOne(
  { name: "John Doe" },  // filter
  { $set: { age: 31 } }  // update
);

// Response
{
  acknowledged: true,
  matchedCount: 1,
  modifiedCount: 1
}
```

### Node.js

```javascript
const result = await collection.updateOne(
  { name: "John Doe" },
  { $set: { age: 31 } }
);

console.log(`Matched: ${result.matchedCount}, Modified: ${result.modifiedCount}`);
```

### Python

```python
result = collection.update_one(
    {"name": "John Doe"},
    {"$set": {"age": 31}}
)

print(f"Matched: {result.matched_count}, Modified: {result.modified_count}")
```

## Update Multiple Documents

```javascript
// Update all matching documents
db.users.updateMany(
  { age: { $lt: 18 } },
  { $set: { status: "minor" } }
);

// Update all documents
db.users.updateMany(
  {},
  { $set: { lastUpdated: new Date() } }
);
```

## Update Operators

### $set - Set Field Value

```javascript
// Set single field
db.users.updateOne(
  { _id: 1 },
  { $set: { email: "newemail@example.com" } }
);

// Set multiple fields
db.users.updateOne(
  { _id: 1 },
  {
    $set: {
      email: "newemail@example.com",
      status: "active",
      updatedAt: new Date()
    }
  }
);

// Set nested field
db.users.updateOne(
  { _id: 1 },
  { $set: { "address.city": "Boston" } }
);
```

### $unset - Remove Field

```javascript
// Remove single field
db.users.updateOne(
  { _id: 1 },
  { $unset: { tempField: "" } }
);

// Remove multiple fields
db.users.updateOne(
  { _id: 1 },
  { $unset: { field1: "", field2: "" } }
);
```

### $inc - Increment Value

```javascript
// Increment by 1
db.posts.updateOne(
  { _id: 1 },
  { $inc: { views: 1 } }
);

// Increment by specific amount
db.users.updateOne(
  { _id: 1 },
  { $inc: { age: 1, loginCount: 1 } }
);

// Decrement (negative increment)
db.products.updateOne(
  { _id: "PROD-001" },
  { $inc: { stock: -1 } }
);
```

### $mul - Multiply Value

```javascript
// Multiply field
db.products.updateOne(
  { _id: "PROD-001" },
  { $mul: { price: 1.1 } }  // Increase by 10%
);
```

### $rename - Rename Field

```javascript
db.users.updateMany(
  {},
  { $rename: { "phoneNumber": "phone" } }
);
```

### $min and $max

```javascript
// Update only if new value is less than current
db.scores.updateOne(
  { _id: 1 },
  { $min: { lowScore: 150 } }
);

// Update only if new value is greater than current
db.scores.updateOne(
  { _id: 1 },
  { $max: { highScore: 950 } }
);
```

### $currentDate

```javascript
// Set to current date
db.users.updateOne(
  { _id: 1 },
  {
    $currentDate: {
      lastModified: true,
      "metadata.lastUpdated": { $type: "timestamp" }
    }
  }
);
```

## Array Update Operators

### $push - Add Element to Array

```javascript
// Add single element
db.users.updateOne(
  { _id: 1 },
  { $push: { tags: "mongodb" } }
);

// Add multiple elements
db.users.updateOne(
  { _id: 1 },
  { $push: { tags: { $each: ["database", "nosql"] } } }
);

// Add and sort
db.users.updateOne(
  { _id: 1 },
  {
    $push: {
      scores: {
        $each: [90, 85, 88],
        $sort: -1
      }
    }
  }
);

// Add with limit
db.users.updateOne(
  { _id: 1 },
  {
    $push: {
      recentLogins: {
        $each: [new Date()],
        $slice: -5  // Keep only last 5
      }
    }
  }
);
```

### $addToSet - Add Unique Element

```javascript
// Add if doesn't exist
db.users.updateOne(
  { _id: 1 },
  { $addToSet: { tags: "mongodb" } }
);

// Add multiple unique elements
db.users.updateOne(
  { _id: 1 },
  { $addToSet: { tags: { $each: ["database", "nosql"] } } }
);
```

### $pop - Remove First or Last Element

```javascript
// Remove last element
db.users.updateOne(
  { _id: 1 },
  { $pop: { tags: 1 } }
);

// Remove first element
db.users.updateOne(
  { _id: 1 },
  { $pop: { tags: -1 } }
);
```

### $pull - Remove Matching Elements

```javascript
// Remove specific value
db.users.updateOne(
  { _id: 1 },
  { $pull: { tags: "obsolete" } }
);

// Remove with condition
db.users.updateOne(
  { _id: 1 },
  { $pull: { scores: { $lt: 60 } } }
);

// Remove from array of objects
db.orders.updateOne(
  { _id: 1 },
  { $pull: { items: { productId: "PROD-001" } } }
);
```

### $pullAll - Remove Multiple Values

```javascript
db.users.updateOne(
  { _id: 1 },
  { $pullAll: { tags: ["obsolete", "deprecated", "old"] } }
);
```

### $ - Update Array Element (Positional)

```javascript
// Update first matching array element
db.students.updateOne(
  { _id: 1, "grades.subject": "Math" },
  { $set: { "grades.$.score": 95 } }
);
```

### $[] - Update All Array Elements

```javascript
// Update all array elements
db.students.updateOne(
  { _id: 1 },
  { $inc: { "grades.$[].score": 5 } }
);
```

### $[identifier] - Update Filtered Array Elements

```javascript
// Update specific array elements
db.students.updateOne(
  { _id: 1 },
  { $set: { "grades.$[elem].curved": true } },
  { arrayFilters: [{ "elem.score": { $gte: 90 } }] }
);
```

## Replace Document

```javascript
// Replace entire document (except _id)
db.users.replaceOne(
  { _id: 1 },
  {
    name: "John Smith",
    email: "john.smith@example.com",
    age: 32
  }
);
```

## Upsert (Update or Insert)

```javascript
// Insert if doesn't exist, update if exists
db.users.updateOne(
  { email: "newuser@example.com" },
  {
    $set: {
      name: "New User",
      status: "active"
    },
    $setOnInsert: {
      createdAt: new Date()
    }
  },
  { upsert: true }
);
```

## Find and Modify

### findOneAndUpdate

```javascript
// Update and return document
const result = db.users.findOneAndUpdate(
  { name: "John Doe" },
  { $inc: { loginCount: 1 } },
  { returnNewDocument: true }
);

// Return updated document
const result = db.users.findOneAndUpdate(
  { _id: 1 },
  { $set: { status: "active" } },
  {
    returnNewDocument: true,
    projection: { name: 1, status: 1 }
  }
);
```

### findOneAndReplace

```javascript
const result = db.users.findOneAndReplace(
  { _id: 1 },
  {
    name: "John Smith",
    email: "john@example.com",
    age: 31
  },
  { returnNewDocument: true }
);
```

### findOneAndDelete

```javascript
const deletedDoc = db.users.findOneAndDelete(
  { status: "inactive" }
);
```

## Bulk Updates

```javascript
db.users.bulkWrite([
  {
    updateOne: {
      filter: { _id: 1 },
      update: { $set: { status: "active" } }
    }
  },
  {
    updateMany: {
      filter: { age: { $lt: 18 } },
      update: { $set: { category: "minor" } }
    }
  },
  {
    replaceOne: {
      filter: { _id: 2 },
      replacement: { name: "New Name", email: "new@example.com" }
    }
  }
]);
```

## Update with Aggregation Pipeline

```javascript
// Use aggregation operators in update
db.users.updateMany(
  {},
  [
    {
      $set: {
        fullName: { $concat: ["$firstName", " ", "$lastName"] }
      }
    }
  ]
);

// Conditional update
db.products.updateMany(
  {},
  [
    {
      $set: {
        discountedPrice: {
          $cond: {
            if: { $gte: ["$price", 100] },
            then: { $multiply: ["$price", 0.9] },
            else: "$price"
          }
        }
      }
    }
  ]
);
```

## Common Update Patterns

### Update with Timestamp

```javascript
db.users.updateOne(
  { _id: 1 },
  {
    $set: {
      email: "newemail@example.com",
      updatedAt: new Date()
    }
  }
);
```

### Increment Counter

```javascript
// Page view counter
db.pages.updateOne(
  { slug: "home" },
  { $inc: { views: 1 } },
  { upsert: true }
);
```

### Add to Set with Timestamp

```javascript
db.users.updateOne(
  { _id: 1 },
  {
    $addToSet: { tags: "premium" },
    $set: { lastModified: new Date() }
  }
);
```

## Error Handling

### Node.js

```javascript
try {
  const result = await collection.updateOne(
    { _id: 1 },
    { $set: { status: "active" } }
  );

  if (result.matchedCount === 0) {
    console.log("No document found");
  } else if (result.modifiedCount === 0) {
    console.log("Document found but not modified");
  } else {
    console.log("Document updated successfully");
  }
} catch (error) {
  console.error("Update failed:", error);
}
```

### Python

```python
try:
    result = collection.update_one(
        {"_id": 1},
        {"$set": {"status": "active"}}
    )

    if result.matched_count == 0:
        print("No document found")
    elif result.modified_count == 0:
        print("Document found but not modified")
    else:
        print("Document updated successfully")
except Exception as e:
    print(f"Update failed: {e}")
```
