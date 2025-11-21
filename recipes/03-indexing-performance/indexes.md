# MongoDB Indexes

## What are Indexes?

Indexes are special data structures that store a small portion of the collection's data in an easy-to-traverse form. They dramatically improve query performance.

## Create Index

### Single Field Index

```javascript
// Create ascending index
db.users.createIndex({ email: 1 });

// Create descending index
db.users.createIndex({ age: -1 });

// Create index with name
db.users.createIndex(
  { email: 1 },
  { name: "idx_email" }
);
```

### Compound Index

```javascript
// Index on multiple fields
db.users.createIndex({ lastName: 1, firstName: 1 });

// Order matters for queries
db.users.createIndex({ age: 1, city: 1, status: 1 });
```

### Multikey Index (Arrays)

```javascript
// Automatically created when indexing array field
db.products.createIndex({ tags: 1 });

// Query uses index
db.products.find({ tags: "electronics" });
```

## Index Types

### Unique Index

```javascript
// Prevent duplicate values
db.users.createIndex(
  { email: 1 },
  { unique: true }
);

// Compound unique index
db.products.createIndex(
  { sku: 1, warehouse: 1 },
  { unique: true }
);
```

### Sparse Index

```javascript
// Index only documents that have the field
db.users.createIndex(
  { phone: 1 },
  { sparse: true }
);
```

### Partial Index

```javascript
// Index only documents matching filter
db.orders.createIndex(
  { customerId: 1, orderDate: 1 },
  {
    partialFilterExpression: {
      status: { $in: ["pending", "processing"] }
    }
  }
);

// Query must match filter to use index
db.orders.find({
  customerId: 123,
  status: "pending"
});
```

### TTL Index

```javascript
// Auto-delete documents after specified time
db.sessions.createIndex(
  { createdAt: 1 },
  { expireAfterSeconds: 3600 }  // 1 hour
);

// For logs - delete after 30 days
db.logs.createIndex(
  { timestamp: 1 },
  { expireAfterSeconds: 2592000 }
);
```

### Text Index

```javascript
// Full-text search
db.articles.createIndex({ content: "text", title: "text" });

// Search
db.articles.find({ $text: { $search: "mongodb tutorial" } });

// Text search with score
db.articles.find(
  { $text: { $search: "mongodb tutorial" } },
  { score: { $meta: "textScore" } }
).sort({ score: { $meta: "textScore" } });

// Language-specific
db.articles.createIndex(
  { content: "text" },
  { default_language: "spanish" }
);
```

### Geospatial Index

```javascript
// 2dsphere for Earth-like sphere
db.places.createIndex({ location: "2dsphere" });

// Insert with GeoJSON
db.places.insertOne({
  name: "Central Park",
  location: {
    type: "Point",
    coordinates: [-73.9654, 40.7829]  // [longitude, latitude]
  }
});

// Query near location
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

// 2d index for flat surfaces
db.places.createIndex({ location: "2d" });
```

### Hashed Index

```javascript
// For hash-based sharding
db.users.createIndex({ userId: "hashed" });

// Good for equality queries, not range queries
db.users.find({ userId: "abc123" });
```

### Wildcard Index

```javascript
// Index all fields
db.products.createIndex({ "$**": 1 });

// Index all fields in subdocument
db.products.createIndex({ "attributes.$**": 1 });

// Query any field in attributes
db.products.find({ "attributes.color": "red" });
db.products.find({ "attributes.size": "large" });
```

## Index Management

### List Indexes

```javascript
// Get all indexes
db.users.getIndexes();

// List index names
db.users.getIndexes().forEach(function(idx) {
  print(idx.name);
});
```

### Drop Index

```javascript
// Drop by name
db.users.dropIndex("idx_email");

// Drop by specification
db.users.dropIndex({ email: 1 });

// Drop all indexes except _id
db.users.dropIndexes();
```

### Rebuild Indexes

```javascript
// Rebuild all indexes
db.users.reIndex();
```

### Hide Index

```javascript
// Hide index (test before dropping)
db.users.hideIndex("idx_email");

// Unhide index
db.users.unhideIndex("idx_email");
```

## Index Statistics

```javascript
// Get index stats
db.users.aggregate([{ $indexStats: {} }]);

// Get collection stats including indexes
db.users.stats();

// Get index sizes
db.users.totalIndexSize();
```

## Query Performance Analysis

### Explain Query

```javascript
// Execution stats
db.users.find({ email: "john@example.com" }).explain("executionStats");

// Check if index is used
db.users.find({ age: { $gt: 25 } }).explain("executionStats");

// Key fields to check:
// - winningPlan.inputStage.stage: should be "IXSCAN" for index scan
// - executionStats.totalDocsExamined: lower is better
// - executionStats.executionTimeMillis: query time
```

### Covered Queries

```javascript
// Query covered entirely by index (fastest)
db.users.createIndex({ email: 1, name: 1 });

db.users.find(
  { email: "john@example.com" },
  { email: 1, name: 1, _id: 0 }  // _id: 0 required for covered query
).explain("executionStats");

// Check: totalDocsExamined should be 0
```

## Index Best Practices

### ESR Rule (Equality, Sort, Range)

```javascript
// Create index in ESR order for best performance
// Equality fields first, Sort fields next, Range fields last

// Query: Find active users in NYC, sorted by age, age between 25-40
db.users.createIndex({
  status: 1,    // Equality
  city: 1,      // Equality
  age: 1        // Sort and Range
});

db.users.find({
  status: "active",
  city: "New York",
  age: { $gte: 25, $lte: 40 }
}).sort({ age: 1 });
```

### Compound Index Prefixes

```javascript
// Compound index
db.users.createIndex({ a: 1, b: 1, c: 1 });

// These queries can use the index:
db.users.find({ a: 1 });
db.users.find({ a: 1, b: 1 });
db.users.find({ a: 1, b: 1, c: 1 });

// These CANNOT use the index efficiently:
db.users.find({ b: 1 });
db.users.find({ c: 1 });
db.users.find({ b: 1, c: 1 });
```

### Selectivity

```javascript
// Index on highly selective fields (many unique values)
// Good: email, userId, orderId
// Bad: status (few values), boolean fields

// Example: status has only 3 values
db.users.createIndex({ status: 1 });  // Low selectivity - not useful

// Better: compound index with selective field first
db.users.createIndex({ email: 1, status: 1 });
```

## Common Index Patterns

### Time-Series Data

```javascript
// Compound index for time-series queries
db.metrics.createIndex({ deviceId: 1, timestamp: -1 });

// Efficient query
db.metrics.find({
  deviceId: "device123",
  timestamp: { $gte: startDate, $lte: endDate }
}).sort({ timestamp: -1 });
```

### Case-Insensitive Search

```javascript
// Collation for case-insensitive queries
db.users.createIndex(
  { email: 1 },
  { collation: { locale: "en", strength: 2 } }
);

// Query must use same collation
db.users.find({ email: "JOHN@EXAMPLE.COM" })
  .collation({ locale: "en", strength: 2 });
```

### Lookup Optimization

```javascript
// Index foreign key field for efficient $lookup
db.orders.createIndex({ customerId: 1 });

db.customers.aggregate([
  {
    $lookup: {
      from: "orders",
      localField: "_id",
      foreignField: "customerId",  // Should be indexed
      as: "orders"
    }
  }
]);
```

## Index Limitations

```javascript
// Maximum 64 indexes per collection
// Maximum 32 fields in compound index
// Index key limit: 1024 bytes (MongoDB 4.2+)

// Check index key size
db.users.find({}, { email: 1 }).forEach(function(doc) {
  if (Object.bsonsize(doc) > 1024) {
    print("Document exceeds index key limit");
  }
});
```

## Monitoring Index Usage

```javascript
// Enable profiling
db.setProfilingLevel(2);

// Check slow queries
db.system.profile.find({
  millis: { $gt: 100 }
}).sort({ ts: -1 }).limit(10);

// Check index usage
db.users.aggregate([
  { $indexStats: {} },
  { $sort: { "accesses.ops": -1 } }
]);

// Identify unused indexes
db.users.aggregate([
  { $indexStats: {} },
  { $match: { "accesses.ops": 0 } }
]);
```

## Index Performance Tips

1. **Create indexes for frequent queries**
2. **Use compound indexes for queries with multiple fields**
3. **Follow ESR rule for compound indexes**
4. **Monitor index usage and remove unused indexes**
5. **Use covered queries when possible**
6. **Consider index size vs performance trade-off**
7. **Use partial indexes to reduce index size**
8. **Regular index maintenance and rebuilding**
9. **Test index impact on write performance**
10. **Use explain() to verify index usage**
