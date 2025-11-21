# MongoDB Sharding Complete Guide

## What is Sharding?

Sharding is MongoDB's approach to horizontal scaling - distributing data across multiple servers (shards). Each shard holds a subset of the data.

## Sharded Cluster Components

```
┌─────────────┐
│  Application│
└──────┬──────┘
       │
┌──────▼──────┐     ┌──────────────┐
│   Mongos    │────▶│ Config Server│
│  (Router)   │     │ Replica Set  │
└──────┬──────┘     └──────────────┘
       │
       ├──────────┬──────────┬──────────┐
       │          │          │          │
   ┌───▼───┐  ┌──▼────┐  ┌──▼────┐  ┌──▼────┐
   │Shard 1│  │Shard 2│  │Shard 3│  │Shard 4│
   │(RS)   │  │(RS)   │  │(RS)   │  │(RS)   │
   └───────┘  └───────┘  └───────┘  └───────┘
```

### Mongos (Query Router)
- Routes queries to appropriate shards
- Merges results from multiple shards
- Stateless - can run multiple instances
- No data storage

### Config Servers
- Store cluster metadata
- Shard key ranges (chunks)
- Must be replica set (3+ members)
- Critical for cluster operation

### Shards
- Store actual data
- Each shard is a replica set
- Can have different hardware specs
- Independent of other shards

## When to Shard

### Shard When:
- Data size > single server capacity
- Write throughput exceeds single server
- Working set > available RAM
- Geographic data distribution needed
- Read scaling via parallel queries

### Don't Shard When:
- Data fits on single server
- Simple read scaling (use replicas)
- Development/testing
- Small datasets (<100GB)
- Can optimize queries/indexes instead

## Setting Up Sharded Cluster

### 1. Start Config Servers

```bash
# Start 3 config servers
mongod --configsvr --replSet configRS --port 27019 --dbpath /data/configdb1 --bind_ip localhost
mongod --configsvr --replSet configRS --port 27020 --dbpath /data/configdb2 --bind_ip localhost
mongod --configsvr --replSet configRS --port 27021 --dbpath /data/configdb3 --bind_ip localhost

# Initialize config server replica set
mongosh --port 27019
rs.initiate({
  _id: "configRS",
  configsvr: true,
  members: [
    { _id: 0, host: "localhost:27019" },
    { _id: 1, host: "localhost:27020" },
    { _id: 2, host: "localhost:27021" }
  ]
});
```

### 2. Start Shards

```bash
# Shard 1
mongod --shardsvr --replSet shard1RS --port 27001 --dbpath /data/shard1a --bind_ip localhost
mongod --shardsvr --replSet shard1RS --port 27002 --dbpath /data/shard1b --bind_ip localhost
mongod --shardsvr --replSet shard1RS --port 27003 --dbpath /data/shard1c --bind_ip localhost

# Initialize shard 1
mongosh --port 27001
rs.initiate({
  _id: "shard1RS",
  members: [
    { _id: 0, host: "localhost:27001" },
    { _id: 1, host: "localhost:27002" },
    { _id: 2, host: "localhost:27003" }
  ]
});

# Repeat for shard 2, 3, etc.
```

### 3. Start Mongos

```bash
mongos --configdb configRS/localhost:27019,localhost:27020,localhost:27021 --port 27017 --bind_ip localhost
```

### 4. Add Shards to Cluster

```javascript
// Connect to mongos
mongosh --port 27017

// Add shards
sh.addShard("shard1RS/localhost:27001,localhost:27002,localhost:27003");
sh.addShard("shard2RS/localhost:27004,localhost:27005,localhost:27006");
sh.addShard("shard3RS/localhost:27007,localhost:27008,localhost:27009");

// Verify shards
sh.status();
```

### 5. Enable Sharding on Database

```javascript
// Enable sharding for database
sh.enableSharding("myDatabase");

// Verify
db.adminCommand({ listDatabases: 1 });
```

### 6. Shard Collection

```javascript
// Shard collection with hashed shard key
sh.shardCollection("myDatabase.users", { userId: "hashed" });

// Shard collection with range-based key
sh.shardCollection("myDatabase.orders", { customerId: 1, orderDate: 1 });

// Verify sharding
db.users.getShardDistribution();
```

## Shard Keys

### Choosing a Shard Key

The shard key determines how documents are distributed across shards.

#### Good Shard Key Properties

1. **High Cardinality**: Many unique values
2. **Even Distribution**: Data spread evenly
3. **Query Isolation**: Queries target specific shards
4. **Non-Monotonic**: Avoid hotspots on inserts

#### Bad Shard Keys

```javascript
// BAD: Monotonically increasing (timestamp, _id)
{ createdAt: 1 }
// All writes go to one shard (the one with latest time range)

// BAD: Low cardinality
{ status: 1 }
// Only a few possible values, poor distribution

// BAD: Rarely used in queries
{ randomField: 1 }
// Most queries scatter across all shards
```

#### Good Shard Keys

```javascript
// GOOD: Hashed _id
{ _id: "hashed" }
// Even distribution, good for random access

// GOOD: User ID (high cardinality, common in queries)
{ userId: "hashed" }

// GOOD: Compound key
{ country: 1, userId: "hashed" }
// Geographic isolation + even distribution

// GOOD: Natural key with high cardinality
{ email: 1 }
```

### Shard Key Types

#### Hashed Shard Key

```javascript
sh.shardCollection("myDB.users", { userId: "hashed" });

// Pros:
// - Even distribution
// - Good for random access
// - No hotspots

// Cons:
// - Range queries scatter across shards
// - Cannot use for geographically targeted queries
// - Cannot create compound hashed index
```

#### Range Shard Key

```javascript
sh.shardCollection("myDB.orders", { orderDate: 1 });

// Pros:
// - Range queries can target specific shards
// - Natural data distribution

// Cons:
// - Risk of hotspots (monotonically increasing values)
// - Uneven distribution possible
```

#### Compound Shard Key

```javascript
sh.shardCollection("myDB.orders", { customerId: 1, orderDate: 1 });

// Pros:
// - Better distribution than single field
// - Supports range queries on second field
// - Can isolate queries by first field

// Cons:
// - More complex
// - Queries must include first field for targeting
```

## Chunk Management

### What are Chunks?

Chunks are ranges of shard key values. MongoDB splits data into chunks and distributes them across shards.

```javascript
// View chunk distribution
sh.status();

// View chunks for collection
use config
db.chunks.find({ ns: "myDB.users" }).pretty();

// Chunk structure
{
  _id: ObjectId("..."),
  ns: "myDB.users",
  min: { userId: MinKey },
  max: { userId: 123456 },
  shard: "shard1RS"
}
```

### Chunk Size

```javascript
// Default: 128MB (changed from 64MB in MongoDB 4.2+)

// Change chunk size (in MB)
use config
db.settings.updateOne(
  { _id: "chunksize" },
  { $set: { value: 256 } },
  { upsert: true }
);

// Smaller chunks: More balanced but more migrations
// Larger chunks: Fewer migrations but less balanced
```

### Manual Chunk Operations

```javascript
// Split chunk at specific value
sh.splitAt("myDB.users", { userId: 500000 });

// Split chunk to create new one
sh.splitFind("myDB.users", { userId: 250000 });

// Move chunk to specific shard
sh.moveChunk(
  "myDB.users",
  { userId: 500000 },
  "shard2RS"
);
```

## Balancer

The balancer automatically migrates chunks between shards to maintain even distribution.

```javascript
// Check balancer status
sh.getBalancerState();

// Start balancer
sh.startBalancer();

// Stop balancer
sh.stopBalancer();

// Check if balancer is running
sh.isBalancerRunning();

// View balancer statistics
sh.status();
```

### Configure Balancing Window

```javascript
// Only balance during off-peak hours (11 PM - 6 AM)
use config
db.settings.updateOne(
  { _id: "balancer" },
  {
    $set: {
      activeWindow: {
        start: "23:00",
        stop: "06:00"
      }
    }
  },
  { upsert: true }
);

// Remove balancing window
db.settings.updateOne(
  { _id: "balancer" },
  { $unset: { activeWindow: "" } }
);
```

## Zone Sharding

Distribute data based on shard key ranges or geographic location.

```javascript
// Add zone tags to shards
sh.addShardTag("shard1RS", "US");
sh.addShardTag("shard2RS", "EU");
sh.addShardTag("shard3RS", "ASIA");

// Define zone ranges
sh.addTagRange(
  "myDB.users",
  { country: "US", userId: MinKey },
  { country: "US", userId: MaxKey },
  "US"
);

sh.addTagRange(
  "myDB.users",
  { country: "UK", userId: MinKey },
  { country: "UK", userId: MaxKey },
  "EU"
);

sh.addTagRange(
  "myDB.users",
  { country: "JP", userId: MinKey },
  { country: "JP", userId: MaxKey },
  "ASIA"
);

// View zones
sh.status();

// Remove zone
sh.removeTagRange("myDB.users", { country: "US", userId: MinKey }, { country: "US", userId: MaxKey });
sh.removeShardTag("shard1RS", "US");
```

## Querying Sharded Collections

### Targeted Query

```javascript
// Query includes shard key - goes to specific shard
db.users.find({ userId: 12345 });

// Check query plan
db.users.find({ userId: 12345 }).explain("executionStats");
// Look for: shards: ["shard1RS"]
```

### Scatter-Gather Query

```javascript
// Query without shard key - all shards queried
db.users.find({ email: "john@example.com" });

// Check query plan
db.users.find({ email: "john@example.com" }).explain("executionStats");
// shards: ["shard1RS", "shard2RS", "shard3RS"]
```

### Optimize Queries

```javascript
// Include shard key when possible
db.users.find({
  userId: 12345,
  email: "john@example.com"
});

// Create indexes on non-shard-key fields
db.users.createIndex({ email: 1 });

// Use aggregation for complex queries
db.users.aggregate([
  { $match: { userId: { $in: [1, 2, 3] } } },
  { $group: { _id: "$country", count: { $sum: 1 } } }
]);
```

## Adding/Removing Shards

### Add Shard

```javascript
// Add new shard
sh.addShard("shard4RS/mongo10:27017,mongo11:27017,mongo12:27017");

// Balancer will automatically migrate chunks to new shard
```

### Remove Shard

```javascript
// Remove shard (drains data to other shards)
use admin
db.runCommand({ removeShard: "shard4RS" });

// Check drain progress
db.runCommand({ removeShard: "shard4RS" });

{
  state: "ongoing",
  remaining: {
    chunks: 10,
    dbs: 0
  }
}

// Once drained, run command again to complete
db.runCommand({ removeShard: "shard4RS" });

{
  state: "completed"
}
```

## Monitoring Sharded Cluster

```javascript
// Cluster status
sh.status();

// Shard distribution
db.users.getShardDistribution();

// Current operations across cluster
db.currentOp();

// Cluster statistics
db.stats();

// Per-shard statistics
db.adminCommand({ shardingState: 1 });
```

## Best Practices

1. **Choose shard key carefully**: Cannot change after sharding
2. **Pre-split chunks**: For initial data load
3. **Monitor balancer**: Ensure even distribution
4. **Use zones**: For geographic data isolation
5. **Include shard key in queries**: Avoid scatter-gather
6. **Index non-shard-key fields**: Improve scatter-gather queries
7. **Test failover**: Shard and config server failures
8. **Monitor chunk migrations**: Can impact performance
9. **Plan capacity**: Know when to add shards
10. **Use connection pooling**: With mongos

## Common Sharding Issues

### Unbalanced Shards

```javascript
// Check distribution
sh.status();

// Manually split chunks if needed
sh.splitAt("myDB.users", { userId: splitValue });

// Move chunks
sh.moveChunk("myDB.users", { userId: value }, "targetShard");
```

### Jumbo Chunks

Chunks larger than max size (indivisible documents).

```javascript
// Identify jumbo chunks
use config
db.chunks.find({ jumbo: true });

// Solutions:
// 1. Increase chunk size temporarily
// 2. Manually split at different value
// 3. Review shard key design
```

### Orphaned Documents

Documents on wrong shard after failed migrations.

```javascript
// Clean up orphaned documents
db.runCommand({
  cleanupOrphaned: "myDB.users",
  startingFromKey: { userId: MinKey }
});
```

## Sharding Limitations

- Cannot change shard key after sharding
- Shard key field is immutable
- Unique indexes must include shard key
- Some operations require scatter-gather
- $lookup performance may vary
- Transactions across shards have overhead
- Maximum 1024 shards per cluster

## Sharding Performance Tips

```javascript
// 1. Pre-split chunks for initial load
for (let i = 0; i < 100; i++) {
  sh.splitAt("myDB.users", { userId: i * 10000 });
}

// 2. Disable balancer during bulk operations
sh.stopBalancer();
// ... bulk insert/update ...
sh.startBalancer();

// 3. Use bulk operations
db.users.insertMany(documents, { ordered: false });

// 4. Monitor slow queries
db.setProfilingLevel(1, { slowms: 100 });

// 5. Check explain for scatter-gather
db.users.find({}).explain("executionStats");
```
