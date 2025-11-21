# Read Operations in MongoDB

## Find One Document

### mongosh

```javascript
// Find first matching document
db.users.findOne({ name: "John Doe" });

// Find by _id
db.users.findOne({ _id: ObjectId("507f1f77bcf86cd799439011") });

// Find with projection (select specific fields)
db.users.findOne(
  { name: "John Doe" },
  { name: 1, email: 1, _id: 0 }
);
```

### Node.js

```javascript
// Find one document
const user = await collection.findOne({ name: "John Doe" });
console.log(user);

// With projection
const user = await collection.findOne(
  { name: "John Doe" },
  { projection: { name: 1, email: 1, _id: 0 } }
);
```

### Python

```python
# Find one document
user = collection.find_one({"name": "John Doe"})
print(user)

# With projection
user = collection.find_one(
    {"name": "John Doe"},
    {"name": 1, "email": 1, "_id": 0}
)
```

## Find Multiple Documents

### mongosh

```javascript
// Find all documents
db.users.find();

// Find with filter
db.users.find({ age: { $gt: 25 } });

// Find with multiple conditions
db.users.find({
  age: { $gte: 25, $lte: 40 },
  status: "active"
});

// Iterate through cursor
db.users.find().forEach(function(doc) {
  print(doc.name);
});
```

### Node.js

```javascript
// Find all documents
const cursor = collection.find({});
const users = await cursor.toArray();

// Find with filter
const adults = await collection.find({ age: { $gt: 18 } }).toArray();

// Iterate with for await
const cursor = collection.find({ status: "active" });
for await (const doc of cursor) {
  console.log(doc.name);
}

// Limit results
const users = await collection.find({}).limit(10).toArray();
```

### Python

```python
# Find all documents
users = list(collection.find())

# Find with filter
adults = list(collection.find({"age": {"$gt": 18}}))

# Iterate through cursor
for user in collection.find({"status": "active"}):
    print(user["name"])

# Limit results
users = list(collection.find().limit(10))
```

## Query Operators

### Comparison Operators

```javascript
// Equal
db.users.find({ age: 30 });

// Not equal
db.users.find({ status: { $ne: "inactive" } });

// Greater than
db.users.find({ age: { $gt: 25 } });

// Greater than or equal
db.users.find({ age: { $gte: 25 } });

// Less than
db.users.find({ age: { $lt: 40 } });

// Less than or equal
db.users.find({ age: { $lte: 40 } });

// In array
db.users.find({ status: { $in: ["active", "pending"] } });

// Not in array
db.users.find({ status: { $nin: ["inactive", "deleted"] } });
```

### Logical Operators

```javascript
// AND (implicit)
db.users.find({
  age: { $gte: 25 },
  status: "active"
});

// AND (explicit)
db.users.find({
  $and: [
    { age: { $gte: 25 } },
    { status: "active" }
  ]
});

// OR
db.users.find({
  $or: [
    { age: { $lt: 25 } },
    { age: { $gt: 65 } }
  ]
});

// NOT
db.users.find({
  age: { $not: { $gte: 25 } }
});

// NOR
db.users.find({
  $nor: [
    { status: "inactive" },
    { age: { $lt: 18 } }
  ]
});
```

### Element Operators

```javascript
// Field exists
db.users.find({ email: { $exists: true } });

// Field has specific type
db.users.find({ age: { $type: "int" } });
db.users.find({ age: { $type: "number" } });
```

### Array Operators

```javascript
// Array contains value
db.users.find({ tags: "mongodb" });

// All values in array
db.users.find({ tags: { $all: ["mongodb", "database"] } });

// Array size
db.users.find({ tags: { $size: 3 } });

// Element match
db.products.find({
  reviews: {
    $elemMatch: {
      rating: { $gte: 4 },
      verified: true
    }
  }
});
```

### String Operators

```javascript
// Regex match
db.users.find({ name: /^John/ });
db.users.find({ email: { $regex: "@gmail.com$" } });

// Case-insensitive search
db.users.find({ name: { $regex: "john", $options: "i" } });

// Text search (requires text index)
db.articles.createIndex({ content: "text" });
db.articles.find({ $text: { $search: "mongodb tutorial" } });
```

## Projection

```javascript
// Include specific fields
db.users.find({}, { name: 1, email: 1 });

// Exclude specific fields
db.users.find({}, { password: 0, ssn: 0 });

// Include nested fields
db.users.find({}, { "address.city": 1, "address.state": 1 });

// Array slicing
db.posts.find({}, { comments: { $slice: 5 } });  // First 5
db.posts.find({}, { comments: { $slice: -5 } }); // Last 5
db.posts.find({}, { comments: { $slice: [20, 10] } }); // Skip 20, limit 10
```

## Sorting

```javascript
// Sort ascending
db.users.find().sort({ age: 1 });

// Sort descending
db.users.find().sort({ age: -1 });

// Multiple fields
db.users.find().sort({ age: -1, name: 1 });

// Sort with limit
db.users.find().sort({ createdAt: -1 }).limit(10);
```

## Pagination

```javascript
// Skip and limit
db.users.find().skip(0).limit(10);   // Page 1
db.users.find().skip(10).limit(10);  // Page 2
db.users.find().skip(20).limit(10);  // Page 3

// Better pagination with range queries
// Page 1
const page1 = db.users.find().sort({ _id: 1 }).limit(10);

// Page 2 (using last _id from page 1)
const lastId = // ... last _id from previous page
const page2 = db.users.find({ _id: { $gt: lastId } })
  .sort({ _id: 1 })
  .limit(10);
```

## Counting Documents

```javascript
// Count all documents
db.users.countDocuments();

// Count with filter
db.users.countDocuments({ age: { $gte: 18 } });

// Estimated count (faster, less accurate)
db.users.estimatedDocumentCount();
```

## Distinct Values

```javascript
// Get distinct values
db.users.distinct("city");

// With query
db.users.distinct("city", { age: { $gte: 18 } });
```

## Advanced Queries

### Nested Document Queries

```javascript
// Exact match
db.users.find({
  address: {
    street: "123 Main St",
    city: "New York",
    state: "NY"
  }
});

// Dot notation (more flexible)
db.users.find({ "address.city": "New York" });

// Multiple nested fields
db.users.find({
  "address.city": "New York",
  "address.state": "NY"
});
```

### Array Queries

```javascript
// Array contains specific element
db.products.find({ tags: "electronics" });

// Array contains all elements
db.products.find({ tags: { $all: ["electronics", "laptop"] } });

// Array element at specific position
db.products.find({ "tags.0": "featured" });

// Query array of objects
db.orders.find({ "items.productId": "PROD-001" });

// Array element match multiple conditions
db.products.find({
  reviews: {
    $elemMatch: {
      rating: { $gte: 4 },
      reviewer: "John Doe"
    }
  }
});
```

### Geospatial Queries

```javascript
// Create geospatial index
db.places.createIndex({ location: "2dsphere" });

// Find near point
db.places.find({
  location: {
    $near: {
      $geometry: {
        type: "Point",
        coordinates: [-73.9667, 40.78]
      },
      $maxDistance: 5000  // meters
    }
  }
});

// Find within polygon
db.places.find({
  location: {
    $geoWithin: {
      $geometry: {
        type: "Polygon",
        coordinates: [[
          [-73.9, 40.7],
          [-73.9, 40.8],
          [-74.0, 40.8],
          [-74.0, 40.7],
          [-73.9, 40.7]
        ]]
      }
    }
  }
});
```

## Query Performance Tips

```javascript
// Use indexes
db.users.createIndex({ email: 1 });
db.users.find({ email: "john@example.com" });

// Limit fields returned
db.users.find({}, { name: 1, email: 1 });

// Use covered queries (query only uses index)
db.users.createIndex({ email: 1, name: 1 });
db.users.find({ email: "john@example.com" }, { name: 1, _id: 0 });

// Explain query
db.users.find({ email: "john@example.com" }).explain("executionStats");
```
