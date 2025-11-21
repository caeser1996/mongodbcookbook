# Query Optimization in MongoDB

## Understanding Query Performance

### Use Explain to Analyze Queries

```javascript
// Basic explain
db.users.find({ age: { $gt: 25 } }).explain();

// Execution statistics
db.users.find({ age: { $gt: 25 } }).explain("executionStats");

// All plans (including rejected)
db.users.find({ age: { $gt: 25 } }).explain("allPlansExecution");
```

### Key Metrics to Monitor

```javascript
{
  // Execution time
  executionTimeMillis: 5,

  // Documents examined vs returned
  totalDocsExamined: 1000,
  nReturned: 10,

  // Index usage
  indexName: "age_1",

  // Execution stages
  stage: "FETCH",
  inputStage: {
    stage: "IXSCAN"  // Good - index scan
  }
}
```

## Optimization Techniques

### 1. Add Appropriate Indexes

```javascript
// Before: Collection scan (slow)
db.users.find({ email: "john@example.com" }).explain("executionStats");
// stage: "COLLSCAN"

// Create index
db.users.createIndex({ email: 1 });

// After: Index scan (fast)
db.users.find({ email: "john@example.com" }).explain("executionStats");
// stage: "IXSCAN"
```

### 2. Use Covered Queries

```javascript
// Query completely satisfied by index (no document fetch)
db.users.createIndex({ email: 1, name: 1, age: 1 });

// Covered query - exclude _id
db.users.find(
  { email: "john@example.com" },
  { email: 1, name: 1, age: 1, _id: 0 }
);

// Check explain: totalDocsExamined should be 0
```

### 3. Optimize Projection

```javascript
// Bad: Return all fields
db.users.find({ status: "active" });

// Good: Return only needed fields
db.users.find(
  { status: "active" },
  { name: 1, email: 1, _id: 0 }
);
```

### 4. Use Limit and Sort Efficiently

```javascript
// Sort with index
db.users.createIndex({ createdAt: -1 });
db.users.find().sort({ createdAt: -1 }).limit(10);

// In-memory sort (avoid for large datasets)
db.users.find().sort({ randomField: 1 }).limit(10);  // No index on randomField
```

### 5. Optimize Compound Indexes

```javascript
// ESR Rule: Equality, Sort, Range
db.orders.createIndex({
  status: 1,      // Equality
  customerId: 1,  // Equality
  orderDate: -1   // Sort
});

db.orders.find({
  status: "pending",
  customerId: 123
}).sort({ orderDate: -1 });
```

## Query Patterns to Avoid

### 1. Avoid $where and $expr (when possible)

```javascript
// Bad: $where executes JavaScript (slow)
db.users.find({
  $where: function() {
    return this.age > 25 && this.age < 40;
  }
});

// Good: Use query operators
db.users.find({
  age: { $gt: 25, $lt: 40 }
});

// $expr when necessary (with indexed fields)
db.products.find({
  $expr: { $gt: ["$price", "$cost"] }
});
```

### 2. Avoid Negation Operators

```javascript
// Bad: Can't use index efficiently
db.users.find({ age: { $ne: 25 } });
db.users.find({ status: { $not: /inactive/ } });

// Better: Use positive conditions
db.users.find({ status: { $in: ["active", "pending"] } });
```

### 3. Avoid Large Skip Values

```javascript
// Bad: Skip scans through all documents
db.users.find().skip(100000).limit(10);

// Better: Use range queries
db.users.find({
  _id: { $gt: lastSeenId }
}).limit(10);

// Or use natural sort with indexed fields
db.users.find({
  createdAt: { $lt: lastSeenDate }
}).sort({ createdAt: -1 }).limit(10);
```

### 4. Avoid $or with Different Fields

```javascript
// May require multiple index scans
db.users.find({
  $or: [
    { email: "john@example.com" },
    { phone: "555-1234" }
  ]
});

// Requires indexes on both fields
db.users.createIndex({ email: 1 });
db.users.createIndex({ phone: 1 });
```

## Aggregation Pipeline Optimization

### 1. Filter Early with $match

```javascript
// Good: Filter first
db.orders.aggregate([
  { $match: { status: "completed" } },  // Filter first
  { $group: { _id: "$customerId", total: { $sum: "$amount" } } },
  { $sort: { total: -1 } }
]);

// Bad: Filter late
db.orders.aggregate([
  { $group: { _id: "$customerId", total: { $sum: "$amount" } } },
  { $sort: { total: -1 } },
  { $match: { total: { $gt: 1000 } } }  // Filter after grouping
]);
```

### 2. Project Early

```javascript
// Good: Project only needed fields
db.orders.aggregate([
  { $match: { status: "completed" } },
  { $project: { customerId: 1, amount: 1 } },  // Reduce data size
  { $group: { _id: "$customerId", total: { $sum: "$amount" } } }
]);
```

### 3. Use Indexes in $match and $sort

```javascript
// Create index
db.orders.createIndex({ status: 1, orderDate: -1 });

// Pipeline uses index
db.orders.aggregate([
  { $match: { status: "completed" } },
  { $sort: { orderDate: -1 } },
  { $limit: 100 }
]);
```

### 4. Optimize $lookup

```javascript
// Index foreign field
db.orders.createIndex({ customerId: 1 });

// Efficient lookup
db.customers.aggregate([
  { $match: { status: "active" } },  // Filter customers first
  {
    $lookup: {
      from: "orders",
      localField: "_id",
      foreignField: "customerId",
      as: "orders"
    }
  }
]);

// Better: Use pipeline in $lookup to filter joined documents
db.customers.aggregate([
  {
    $lookup: {
      from: "orders",
      let: { customerId: "$_id" },
      pipeline: [
        { $match: {
          $expr: { $eq: ["$customerId", "$$customerId"] },
          status: "completed"  // Filter orders
        }},
        { $project: { amount: 1, orderDate: 1 } }  // Project only needed fields
      ],
      as: "orders"
    }
  }
]);
```

### 5. Use allowDiskUse for Large Aggregations

```javascript
// For aggregations exceeding 100MB memory
db.orders.aggregate(
  [
    { $group: { _id: "$customerId", total: { $sum: "$amount" } } },
    { $sort: { total: -1 } }
  ],
  { allowDiskUse: true }
);
```

## Schema Design for Performance

### 1. Embed vs Reference

```javascript
// Embed for one-to-few relationships (faster reads)
{
  _id: 1,
  name: "John Doe",
  addresses: [
    { street: "123 Main St", city: "New York" },
    { street: "456 Oak Ave", city: "Boston" }
  ]
}

// Reference for one-to-many relationships (smaller documents)
// User document
{ _id: 1, name: "John Doe" }

// Orders collection
{ _id: 101, userId: 1, amount: 100 }
{ _id: 102, userId: 1, amount: 200 }
```

### 2. Denormalization for Read Performance

```javascript
// Store frequently accessed data together
{
  _id: 1,
  orderId: "ORD-001",
  customerId: 123,
  // Denormalized customer data
  customerName: "John Doe",
  customerEmail: "john@example.com",
  items: [...]
}
```

### 3. Use Appropriate Data Types

```javascript
// Good: Proper types
{
  age: 30,  // Number, not string
  isActive: true,  // Boolean, not "true"
  createdAt: new Date(),  // Date object
  price: NumberDecimal("19.99")  // Decimal for currency
}

// Bad: Everything as strings
{
  age: "30",
  isActive: "true",
  createdAt: "2024-01-01",
  price: "19.99"
}
```

## Connection and Query Settings

### 1. Connection Pooling

```javascript
// Node.js - Configure pool size
const client = new MongoClient(uri, {
  maxPoolSize: 50,
  minPoolSize: 10,
  maxIdleTimeMS: 30000
});
```

### 2. Read Preference

```javascript
// Distribute reads to secondaries
db.users.find().readPref("secondary");

// Nearest for lowest latency
db.users.find().readPref("nearest");

// Primary for strong consistency (default)
db.users.find().readPref("primary");
```

### 3. Write Concern

```javascript
// Balance between performance and durability
db.users.insertOne(
  { name: "John Doe" },
  { writeConcern: { w: 1, j: true } }  // Acknowledged, journaled
);

// Fast writes (less durable)
db.logs.insertOne(
  { message: "Log entry" },
  { writeConcern: { w: 0 } }  // Unacknowledged
);
```

## Profiling and Monitoring

### 1. Enable Database Profiler

```javascript
// Profile slow queries (>100ms)
db.setProfilingLevel(1, { slowms: 100 });

// Profile all queries
db.setProfilingLevel(2);

// Disable profiling
db.setProfilingLevel(0);

// Check profiling status
db.getProfilingStatus();

// View slow queries
db.system.profile.find({
  millis: { $gt: 100 }
}).sort({ ts: -1 }).limit(10);
```

### 2. Current Operations

```javascript
// View running operations
db.currentOp();

// Kill slow operation
db.killOp(opId);

// Find long-running queries
db.currentOp({
  "active": true,
  "secs_running": { "$gt": 5 }
});
```

### 3. Server Status

```javascript
// Get server statistics
db.serverStatus();

// Connection stats
db.serverStatus().connections;

// Operation counters
db.serverStatus().opcounters;

// Memory usage
db.serverStatus().mem;
```

## Performance Checklist

- [ ] Create indexes for frequent queries
- [ ] Use explain() to verify index usage
- [ ] Implement covered queries where possible
- [ ] Project only needed fields
- [ ] Use appropriate data types
- [ ] Optimize aggregation pipelines
- [ ] Monitor slow queries with profiler
- [ ] Configure proper connection pooling
- [ ] Use pagination with range queries
- [ ] Regularly review and optimize schema
- [ ] Monitor index usage and remove unused indexes
- [ ] Consider read preferences for read-heavy workloads
- [ ] Use compression for network efficiency
- [ ] Implement caching for frequently accessed data
- [ ] Regular maintenance (compact, reIndex)
