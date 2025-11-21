# Troubleshooting Common MongoDB Problems

## Connection Issues

### Problem: Cannot Connect to MongoDB

**Symptoms:**
- Error: "connect ECONNREFUSED"
- "MongoServerError: Authentication failed"
- Connection timeout

**Solutions:**

```bash
# 1. Check if MongoDB is running
sudo systemctl status mongod

# 2. Start MongoDB if not running
sudo systemctl start mongod

# 3. Check MongoDB logs
sudo tail -f /var/log/mongodb/mongod.log

# 4. Check if port is listening
sudo netstat -tulpn | grep 27017
# or
sudo lsof -i :27017

# 5. Verify MongoDB configuration
cat /etc/mongod.conf

# 6. Check firewall
sudo ufw status
sudo ufw allow 27017
```

**MongoDB Shell Testing:**

```javascript
// Test connection
mongosh "mongodb://localhost:27017"

// Test with authentication
mongosh "mongodb://username:password@localhost:27017/admin"

// Test connection from Node.js
const { MongoClient } = require('mongodb');

async function testConnection() {
  try {
    const client = new MongoClient("mongodb://localhost:27017");
    await client.connect();
    await client.db("admin").command({ ping: 1 });
    console.log("Successfully connected");
    await client.close();
  } catch (error) {
    console.error("Connection failed:", error);
  }
}

testConnection();
```

### Problem: MongoDB Atlas Connection Issues

**Symptoms:**
- "connection timeout"
- "IP not whitelisted"

**Solutions:**

```bash
# 1. Verify IP is whitelisted
# Check Atlas UI > Network Access

# 2. Test DNS resolution
nslookup cluster0.xxxxx.mongodb.net

# 3. Test connection
mongosh "mongodb+srv://username:password@cluster0.xxxxx.mongodb.net/test"

# 4. Check URL encoding for special characters in password
# Replace special characters in password with URL encoding
# @ -> %40
# : -> %3A
# / -> %2F
# ? -> %3F
# # -> %23
```

## Performance Issues

### Problem: Slow Queries

**Diagnosis:**

```javascript
// 1. Enable profiler
db.setProfilingLevel(1, { slowms: 100 });

// 2. Check slow queries
db.system.profile.find({
  millis: { $gt: 100 }
}).sort({ ts: -1 }).limit(10);

// 3. Explain query
db.collection.find({ field: value }).explain("executionStats");

// 4. Check current operations
db.currentOp({
  "active": true,
  "secs_running": { "$gt": 5 }
});
```

**Solutions:**

```javascript
// 1. Create indexes
db.collection.createIndex({ field: 1 });

// 2. Check if indexes are used
db.collection.find({ field: value }).explain("executionStats");
// Look for: "stage": "IXSCAN" (good)
// Avoid: "stage": "COLLSCAN" (bad)

// 3. Optimize query
// Bad: Full collection scan
db.users.find({ status: "active" });

// Good: With index
db.users.createIndex({ status: 1 });
db.users.find({ status: "active" });

// 4. Use projection
db.users.find(
  { status: "active" },
  { name: 1, email: 1, _id: 0 }
);

// 5. Kill long-running operation
db.killOp(opId);
```

### Problem: High Memory Usage

**Diagnosis:**

```javascript
// Check server status
db.serverStatus().mem;

// Check collection stats
db.collection.stats();

// Check index sizes
db.collection.totalIndexSize();
```

**Solutions:**

```bash
# 1. Increase server RAM
# MongoDB uses available RAM for caching

# 2. Review index usage
mongosh
db.collection.aggregate([{ $indexStats: {} }]);

# Drop unused indexes
db.collection.dropIndex("unusedIndex");

# 3. Use projections to limit data
db.collection.find({}, { field1: 1, field2: 1 });

# 4. Enable compression
# In mongod.conf:
# storage:
#   wiredTiger:
#     collectionConfig:
#       blockCompressor: snappy

# 5. Restart MongoDB
sudo systemctl restart mongod
```

### Problem: High Disk Usage

**Diagnosis:**

```bash
# Check disk usage
df -h

# Check database sizes
mongosh
db.adminCommand({ listDatabases: 1 });

# Check collection sizes
db.collection.stats().storageSize;
```

**Solutions:**

```javascript
// 1. Drop unused collections
db.oldCollection.drop();

// 2. Compact collection
db.runCommand({ compact: "collection" });

// 3. Remove old data
db.logs.deleteMany({
  createdAt: { $lt: new Date("2023-01-01") }
});

// 4. Use TTL indexes for auto-cleanup
db.logs.createIndex(
  { createdAt: 1 },
  { expireAfterSeconds: 2592000 }  // 30 days
);

// 5. Archive old data
// Move to archive collection
const oldDocs = db.orders.find({ year: 2020 });
db.archivedOrders.insertMany(oldDocs.toArray());
db.orders.deleteMany({ year: 2020 });
```

## Replication Issues

### Problem: Secondary Lagging Behind Primary

**Diagnosis:**

```javascript
// Check replica set status
rs.status();

// Check replication lag
rs.printSecondaryReplicationInfo();

// Check oplog size
db.oplog.rs.stats();
```

**Solutions:**

```javascript
// 1. Increase oplog size
db.adminCommand({
  replSetResizeOplog: 1,
  size: 16000  // MB
});

// 2. Check network between members
// Ensure low latency

// 3. Check secondary load
// Reduce read operations on secondary

// 4. Rebuild secondary (last resort)
// Stop secondary
// Remove data directory
// Restart - will resync from primary
```

### Problem: Replica Set Election Issues

**Symptoms:**
- "No primary available"
- Frequent elections

**Solutions:**

```javascript
// 1. Check replica set configuration
rs.conf();

// 2. Check member priorities
rs.conf().members.forEach(m => {
  print(m.host + ": priority=" + m.priority);
});

// 3. Force reconfiguration
cfg = rs.conf();
cfg.members[1].priority = 2;
rs.reconfig(cfg);

// 4. Step down current primary
rs.stepDown(60);

// 5. Check network connectivity
// Ensure all members can reach each other
```

## Data Issues

### Problem: Duplicate Key Error

**Error:**
```
E11000 duplicate key error collection: db.collection index: field_1 dup key: { field: "value" }
```

**Solutions:**

```javascript
// 1. Find duplicate
db.collection.find({ field: "value" });

// 2. Remove duplicate
db.collection.deleteOne({ _id: duplicateId });

// 3. If unique index is incorrect, drop it
db.collection.dropIndex("field_1");

// 4. Prevent duplicates with update
db.collection.updateOne(
  { field: "value" },
  { $set: { ... } },
  { upsert: true }
);
```

### Problem: Document Too Large

**Error:**
```
BSONObj size: 16793600 (0x1003880) is invalid. Size must be between 0 and 16793600(16MB)
```

**Solutions:**

```javascript
// 1. Split large document
// Instead of embedding everything
{
  _id: 1,
  name: "User",
  largeArray: [/* thousands of items */]
}

// Split into separate collection
// User document
{ _id: 1, name: "User" }

// Items collection
{ userId: 1, item: "..." }
{ userId: 1, item: "..." }

// 2. Use GridFS for large files
const bucket = new GridFSBucket(db);
const uploadStream = bucket.openUploadStream("filename");
fs.createReadStream("./file").pipe(uploadStream);

// 3. Compress data
// Use smaller field names
// Use binary encoding for large strings
```

### Problem: Lost Data After Update

**Prevention:**

```javascript
// 1. Always use $set operator
// Bad: Replaces entire document
db.users.updateOne(
  { _id: 1 },
  { email: "new@example.com" }
);

// Good: Updates only specified fields
db.users.updateOne(
  { _id: 1 },
  { $set: { email: "new@example.com" } }
);

// 2. Test update with find first
db.users.find({ _id: 1 });
// Then update
db.users.updateOne(
  { _id: 1 },
  { $set: { email: "new@example.com" } }
);

// 3. Use transactions for critical updates
const session = client.startSession();
session.startTransaction();
try {
  await collection.updateOne({ _id: 1 }, { $set: { ... } }, { session });
  await session.commitTransaction();
} catch (error) {
  await session.abortTransaction();
  throw error;
} finally {
  session.endSession();
}
```

## Startup Issues

### Problem: MongoDB Won't Start

**Solutions:**

```bash
# 1. Check logs
sudo tail -100 /var/log/mongodb/mongod.log

# 2. Common issues in logs:

# Port already in use
sudo lsof -i :27017
sudo kill -9 <PID>

# Permission issues
sudo chown -R mongodb:mongodb /var/lib/mongodb
sudo chown -R mongodb:mongodb /var/log/mongodb

# Lock file exists
sudo rm /var/lib/mongodb/mongod.lock
mongod --repair

# Disk space full
df -h
# Free up space

# 3. Verify configuration
cat /etc/mongod.conf

# 4. Start in repair mode
mongod --repair --dbpath /var/lib/mongodb

# 5. Check MongoDB version compatibility
mongod --version
```

### Problem: Lock File Error

**Error:**
```
old lock file: /var/lib/mongodb/mongod.lock
```

**Solution:**

```bash
# 1. Stop MongoDB
sudo systemctl stop mongod

# 2. Remove lock file
sudo rm /var/lib/mongodb/mongod.lock

# 3. Repair if needed
sudo -u mongodb mongod --repair --dbpath /var/lib/mongodb

# 4. Start MongoDB
sudo systemctl start mongod

# 5. Check status
sudo systemctl status mongod
```

## Query Issues

### Problem: Query Returns Wrong Results

**Solutions:**

```javascript
// 1. Check query syntax
// Bad: Missing $ operator
db.users.find({ age: { gt: 25 } });  // Searches for field "gt"

// Good: Correct operator
db.users.find({ age: { $gt: 25 } });

// 2. Check data types
// Numeric comparison on strings
db.products.find({ price: { $gt: "100" } });  // String comparison
db.products.find({ price: { $gt: 100 } });     // Numeric comparison

// 3. Verify field names (case-sensitive)
db.users.find({ Email: "..." });  // Wrong
db.users.find({ email: "..." });  // Correct

// 4. Check nested fields
db.users.find({ "address.city": "New York" });

// 5. Debug with smaller dataset
db.users.find({ ... }).limit(5);
```

## Security Issues

### Problem: Unauthorized Access

**Solutions:**

```javascript
// 1. Enable authentication
// In mongod.conf:
// security:
//   authorization: enabled

// 2. Create admin user
use admin
db.createUser({
  user: "admin",
  pwd: "strongpassword",
  roles: ["root"]
});

// 3. Create database-specific users
use myDatabase
db.createUser({
  user: "appUser",
  pwd: "password",
  roles: [{ role: "readWrite", db: "myDatabase" }]
});

// 4. Bind to specific IP
// In mongod.conf:
// net:
//   bindIp: 127.0.0.1

// 5. Enable SSL/TLS
// In mongod.conf:
// net:
//   tls:
//     mode: requireTLS
//     certificateKeyFile: /path/to/cert.pem
```

## Monitoring Commands

```javascript
// Server status
db.serverStatus();

// Current operations
db.currentOp();

// Database stats
db.stats();

// Collection stats
db.collection.stats();

// Replication info
rs.status();
rs.printReplicationInfo();

// Index stats
db.collection.aggregate([{ $indexStats: {} }]);

// Connection stats
db.serverStatus().connections;
```
