# Scaling MongoDB

## Scaling Strategies

### Vertical Scaling (Scale Up)
- Add more CPU, RAM, faster disks
- Simplest approach
- Limited by hardware constraints

### Horizontal Scaling (Scale Out)
- Add more servers
- Sharding distributes data across multiple servers
- Replica sets for read scaling
- Unlimited scalability

## Replica Sets for Read Scaling

### Read Distribution

```javascript
// Distribute reads to secondary members
const { MongoClient, ReadPreference } = require('mongodb');

const client = new MongoClient(uri, {
  readPreference: ReadPreference.SECONDARY_PREFERRED
});

// Read preferences:
// - primary: Only primary (default)
// - primaryPreferred: Primary if available, else secondary
// - secondary: Only secondary members
// - secondaryPreferred: Secondary if available, else primary
// - nearest: Member with lowest latency

// Per-query read preference
const users = await db.collection('users')
  .find({})
  .readPref('secondary')
  .toArray();
```

### Tagged Read Preference

```javascript
// Configure replica set members with tags
cfg = rs.conf();
cfg.members[0].tags = { datacenter: "east", usage: "production" };
cfg.members[1].tags = { datacenter: "west", usage: "production" };
cfg.members[2].tags = { datacenter: "east", usage: "reporting" };
rs.reconfig(cfg);

// Read from specific tagged members
db.collection('users').find().readPref(
  'nearest',
  [
    { datacenter: 'east' },
    { usage: 'reporting' }
  ]
);
```

## Sharding (Horizontal Partitioning)

### What is Sharding?

Sharding distributes data across multiple servers (shards). Each shard is a replica set.

```
Application → Mongos (Router) → Config Servers
                                → Shard 1 (Replica Set)
                                → Shard 2 (Replica Set)
                                → Shard 3 (Replica Set)
```

### Components

- **Shards**: Store data (replica sets)
- **Config Servers**: Store cluster metadata (replica set)
- **Mongos**: Query router (stateless)

### Setting Up a Sharded Cluster

#### 1. Start Config Server Replica Set

```bash
# Start 3 config servers
mongod --configsvr --replSet configRS --port 27019 --dbpath /data/config1
mongod --configsvr --replSet configRS --port 27020 --dbpath /data/config2
mongod --configsvr --replSet configRS --port 27021 --dbpath /data/config3

# Initialize config replica set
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

#### 2. Start Shards (Replica Sets)

```bash
# Shard 1
mongod --shardsvr --replSet shard1RS --port 27017 --dbpath /data/shard1
# ... start other members

# Shard 2
mongod --shardsvr --replSet shard2RS --port 27018 --dbpath /data/shard2
# ... start other members

# Initialize each shard replica set
mongosh --port 27017
rs.initiate({
  _id: "shard1RS",
  members: [{ _id: 0, host: "localhost:27017" }]
});
```

#### 3. Start Mongos Router

```bash
mongos --configdb configRS/localhost:27019,localhost:27020,localhost:27021 --port 27016
```

#### 4. Add Shards to Cluster

```javascript
// Connect to mongos
mongosh --port 27016

// Add shards
sh.addShard("shard1RS/localhost:27017");
sh.addShard("shard2RS/localhost:27018");

// Check status
sh.status();
```

#### 5. Enable Sharding on Database

```javascript
// Enable sharding for database
sh.enableSharding("myDatabase");

// Shard a collection
sh.shardCollection(
  "myDatabase.users",
  { userId: "hashed" }  // Shard key
);
```

## Shard Keys

### Choosing a Shard Key

The shard key determines how data is distributed across shards.

#### Hashed Shard Key

```javascript
// Even distribution, good for random data
sh.shardCollection("myDB.users", { userId: "hashed" });

// Pros:
// - Even distribution
// - Good for random access

// Cons:
// - Range queries scatter across shards
// - Cannot use compound shard key
```

#### Range-based Shard Key

```javascript
// Shard by date
sh.shardCollection("myDB.orders", { orderDate: 1 });

// Pros:
// - Range queries target specific shards
// - Natural data distribution

// Cons:
// - Risk of hotspots (all writes to one shard)
// - Uneven distribution
```

#### Compound Shard Key

```javascript
// Best for both distribution and query targeting
sh.shardCollection(
  "myDB.orders",
  { customerId: 1, orderDate: 1 }
);

// Pros:
// - Better distribution than single field
// - Supports range queries on second field

// Cons:
// - More complex
```

### Shard Key Best Practices

```javascript
// Good shard key characteristics:
// 1. High cardinality (many unique values)
// 2. Even distribution
// 3. Matches query patterns
// 4. Non-monotonically increasing

// Examples:

// Bad: Monotonically increasing (timestamp, auto-increment)
{ createdAt: 1 }  // All writes go to one shard

// Better: Hashed timestamp
{ createdAt: "hashed" }

// Good: User ID (high cardinality, even distribution)
{ userId: "hashed" }

// Good: Compound key
{ country: 1, userId: "hashed" }
```

## Zone Sharding (Tag-Aware Sharding)

```javascript
// Distribute data based on geographic location

// Add tags to shards
sh.addShardTag("shard1RS", "US");
sh.addShardTag("shard2RS", "EU");
sh.addShardTag("shard3RS", "ASIA");

// Define zones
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

// Shard collection
sh.shardCollection("myDB.users", { country: 1, userId: "hashed" });
```

## Balancing and Chunk Migration

### Balancer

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

// Configure balancing window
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
```

### Manual Chunk Management

```javascript
// Split chunk manually
sh.splitAt("myDB.users", { userId: "user5000" });

// Move chunk to specific shard
sh.moveChunk(
  "myDB.users",
  { userId: "user1000" },
  "shard2RS"
);
```

## Connection Pooling at Scale

```javascript
const { MongoClient } = require('mongodb');

// Connection pool configuration
const client = new MongoClient(uri, {
  maxPoolSize: 100,        // Max connections per host
  minPoolSize: 10,         // Min connections to maintain
  maxIdleTimeMS: 30000,    // Close idle connections after 30s
  waitQueueTimeoutMS: 5000, // Wait 5s for available connection
  serverSelectionTimeoutMS: 5000
});

// For sharded cluster, connect to mongos
const uri = "mongodb://mongos1:27016,mongos2:27016,mongos3:27016/";
```

## Scaling Reads with Secondaries

### Analytics on Secondaries

```javascript
// Run analytics on hidden secondary (doesn't serve normal reads)
cfg = rs.conf();
cfg.members[2].priority = 0;
cfg.members[2].hidden = true;
rs.reconfig(cfg);

// Query hidden secondary
db.collection('events')
  .find({})
  .readPref('secondary', [{ hidden: true }])
  .toArray();
```

### Delayed Secondary for Point-in-Time Recovery

```javascript
// Delayed by 1 hour
cfg = rs.conf();
cfg.members[2].priority = 0;
cfg.members[2].hidden = true;
cfg.members[2].slaveDelay = 3600;  // 1 hour
rs.reconfig(cfg);
```

## Application-Level Scaling

### Caching

```javascript
const Redis = require('redis');
const redis = Redis.createClient();

async function getCachedUser(userId) {
  // Check cache first
  const cached = await redis.get(`user:${userId}`);
  if (cached) {
    return JSON.parse(cached);
  }

  // Query database
  const user = await db.collection('users').findOne({ _id: userId });

  // Cache for 5 minutes
  await redis.setex(`user:${userId}`, 300, JSON.stringify(user));

  return user;
}
```

### Write Batching

```javascript
// Batch writes for better throughput
const batch = [];
const BATCH_SIZE = 1000;

async function addToBatch(document) {
  batch.push(document);

  if (batch.length >= BATCH_SIZE) {
    await flushBatch();
  }
}

async function flushBatch() {
  if (batch.length === 0) return;

  await db.collection('events').insertMany(batch);
  batch.length = 0;
}

// Periodic flush
setInterval(flushBatch, 5000);  // Every 5 seconds
```

### Connection Management

```javascript
// Reuse connections across requests
const client = new MongoClient(uri);

// In Express.js
app.locals.db = await client.connect();

app.get('/users/:id', async (req, res) => {
  const db = req.app.locals.db;
  const user = await db.collection('users').findOne({
    _id: req.params.id
  });
  res.json(user);
});
```

## Monitoring at Scale

```javascript
// Key metrics to monitor

// 1. Connection count
db.serverStatus().connections;

// 2. Operation counters
db.serverStatus().opcounters;

// 3. Memory usage
db.serverStatus().mem;

// 4. Replication lag
rs.printSecondaryReplicationInfo();

// 5. Chunk distribution (sharded)
sh.status();

// 6. Slow queries
db.setProfilingLevel(1, { slowms: 100 });
db.system.profile.find().sort({ ts: -1 }).limit(10);

// 7. Lock statistics
db.serverStatus().locks;

// 8. Index usage
db.collection.aggregate([{ $indexStats: {} }]);
```

## Atlas Auto-Scaling

```javascript
// Enable auto-scaling in Atlas UI
// Cluster -> Configuration -> Auto-Scaling

// Configure:
{
  "computeAutoScaling": {
    "enabled": true,
    "minInstanceSize": "M10",
    "maxInstanceSize": "M40"
  },
  "diskAutoScaling": {
    "enabled": true
  }
}

// Atlas automatically scales based on:
// - CPU utilization
// - Memory usage
// - Disk IOPS
// - Storage capacity
```

## Global Distribution with Atlas

```javascript
// Multi-region cluster for low latency worldwide

// Configure read preference for nearest region
const client = new MongoClient(uri, {
  readPreference: 'nearest'  // Reads from geographically nearest member
});

// Global writes with local reads
const client = new MongoClient(uri, {
  writeConcern: { w: 'majority' },
  readPreference: 'nearest',
  readConcern: { level: 'local' }
});
```

## Scaling Checklist

### Before Scaling:
- [ ] Profile queries and identify bottlenecks
- [ ] Add appropriate indexes
- [ ] Optimize schema design
- [ ] Implement connection pooling
- [ ] Add caching layer
- [ ] Monitor metrics

### Vertical Scaling:
- [ ] Upgrade instance size (CPU/RAM)
- [ ] Use faster storage (SSD, NVMe)
- [ ] Increase IOPS capacity

### Horizontal Scaling:
- [ ] Add replica set members for read scaling
- [ ] Implement sharding for write scaling
- [ ] Choose appropriate shard key
- [ ] Configure zones for geographic distribution
- [ ] Monitor balancer activity

### Application Level:
- [ ] Implement caching (Redis, Memcached)
- [ ] Batch write operations
- [ ] Use read preferences appropriately
- [ ] Implement connection pooling
- [ ] Optimize queries and indexes

## Common Scaling Mistakes

1. **Wrong Shard Key**: Monotonically increasing keys
2. **No Indexes**: Slow queries even with sharding
3. **Too Many Shards**: Overhead for small datasets
4. **Ignoring Replication Lag**: Stale reads
5. **No Connection Pooling**: Connection overhead
6. **Scatter-Gather Queries**: Query all shards
7. **Unbalanced Shards**: Poor shard key choice
8. **No Monitoring**: Can't identify bottlenecks
