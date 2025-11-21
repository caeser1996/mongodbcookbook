# MongoDB Replica Sets

## What is a Replica Set?

A replica set is a group of MongoDB instances that maintain the same data, providing redundancy and high availability.

## Replica Set Architecture

- **Primary**: Receives all write operations
- **Secondary**: Replicates data from primary
- **Arbiter**: Participates in elections but holds no data

## Setting Up a Replica Set

### Local Development (3-member replica set)

```bash
# Create data directories
mkdir -p /data/rs0-0 /data/rs0-1 /data/rs0-2

# Start 3 MongoDB instances
mongod --replSet rs0 --port 27017 --dbpath /data/rs0-0 --bind_ip localhost
mongod --replSet rs0 --port 27018 --dbpath /data/rs0-1 --bind_ip localhost
mongod --replSet rs0 --port 27019 --dbpath /data/rs0-2 --bind_ip localhost
```

### Initialize Replica Set

```javascript
// Connect to one instance
mongosh --port 27017

// Initialize replica set
rs.initiate({
  _id: "rs0",
  members: [
    { _id: 0, host: "localhost:27017" },
    { _id: 1, host: "localhost:27018" },
    { _id: 2, host: "localhost:27019" }
  ]
});

// Check status
rs.status();

// Check configuration
rs.conf();
```

### Production Setup with Configuration File

```yaml
# /etc/mongod.conf
replication:
  replSetName: "rs0"

net:
  bindIp: 0.0.0.0
  port: 27017

storage:
  dbPath: /var/lib/mongodb

systemLog:
  destination: file
  path: /var/log/mongodb/mongod.log
  logAppend: true
```

```bash
# Start MongoDB with config
mongod --config /etc/mongod.conf

# Initialize from mongosh
mongosh

rs.initiate({
  _id: "rs0",
  members: [
    { _id: 0, host: "mongo1.example.com:27017" },
    { _id: 1, host: "mongo2.example.com:27017" },
    { _id: 2, host: "mongo3.example.com:27017" }
  ]
});
```

## Replica Set Operations

### Add Member

```javascript
// Add a secondary
rs.add("mongo4.example.com:27017");

// Add with specific configuration
rs.add({
  host: "mongo4.example.com:27017",
  priority: 0.5,
  votes: 1
});

// Add an arbiter
rs.addArb("mongo-arbiter.example.com:27017");
```

### Remove Member

```javascript
rs.remove("mongo4.example.com:27017");
```

### Reconfigure Replica Set

```javascript
// Get current config
cfg = rs.conf();

// Modify configuration
cfg.members[1].priority = 2;
cfg.members[2].hidden = true;

// Apply new configuration
rs.reconfig(cfg);

// Force reconfiguration (use carefully)
rs.reconfig(cfg, { force: true });
```

### Step Down Primary

```javascript
// Step down for 60 seconds
rs.stepDown(60);

// Step down immediately
rs.stepDown();
```

## Member Configuration Options

### Priority

```javascript
// Higher priority = more likely to become primary
// 0 = never becomes primary
cfg = rs.conf();
cfg.members[0].priority = 2;   // High priority
cfg.members[1].priority = 1;   // Normal priority
cfg.members[2].priority = 0;   // Never becomes primary
rs.reconfig(cfg);
```

### Hidden Members

```javascript
// Hidden members:
// - Not visible to application
// - Can be used for backups
// - Cannot become primary (priority must be 0)
cfg = rs.conf();
cfg.members[2].hidden = true;
cfg.members[2].priority = 0;
rs.reconfig(cfg);
```

### Delayed Members

```javascript
// Delayed secondary (maintains delayed copy of data)
// Useful for recovering from accidental deletes
cfg = rs.conf();
cfg.members[2].priority = 0;
cfg.members[2].hidden = true;
cfg.members[2].slaveDelay = 3600;  // 1 hour delay
rs.reconfig(cfg);
```

### Votes

```javascript
// Control voting in elections
// Maximum 7 voting members
cfg = rs.conf();
cfg.members[3].votes = 0;  // Non-voting member
rs.reconfig(cfg);
```

## Read Preference

### Primary (default)

```javascript
// All reads from primary
db.users.find().readPref("primary");
```

### Secondary

```javascript
// Read from secondary
db.users.find().readPref("secondary");

// Node.js
const collection = db.collection('users');
const docs = await collection.find()
  .readPref('secondary')
  .toArray();
```

### Nearest

```javascript
// Read from member with lowest latency
db.users.find().readPref("nearest");
```

### Read Preference Modes

```javascript
// primary: Default, all reads from primary
// primaryPreferred: Primary if available, else secondary
// secondary: Only from secondary
// secondaryPreferred: Secondary if available, else primary
// nearest: Member with lowest latency

// With tag sets
db.users.find().readPref(
  "secondary",
  [
    { "datacenter": "west" },
    { "datacenter": "east" }
  ]
);
```

## Write Concern

```javascript
// Wait for acknowledgment from majority
db.users.insertOne(
  { name: "John" },
  { writeConcern: { w: "majority", wtimeout: 5000 } }
);

// Write concern options:
// w: 0 - No acknowledgment
// w: 1 - Acknowledgment from primary (default)
// w: 2 - Acknowledgment from primary + 1 secondary
// w: "majority" - Acknowledgment from majority
// w: <number> - Acknowledgment from <number> members

// With journal
db.users.insertOne(
  { name: "John" },
  { writeConcern: { w: "majority", j: true, wtimeout: 5000 } }
);
```

## Monitoring Replica Sets

### Check Status

```javascript
// Replica set status
rs.status();

// Simplified status
rs.isMaster();

// Replication info
rs.printReplicationInfo();

// Secondary replication info
rs.printSecondaryReplicationInfo();
```

### Check Replication Lag

```javascript
// Lag in seconds
rs.status().members.forEach(m => {
  if (m.state === 2) {  // Secondary
    print(m.name + ": " + m.optime);
  }
});

// Or use monitoring command
db.adminCommand({ replSetGetStatus: 1 });
```

### Check Oplog

```javascript
// Oplog stats
use local
db.oplog.rs.stats();

// First and last oplog entries
db.oplog.rs.find().sort({ $natural: 1 }).limit(1);
db.oplog.rs.find().sort({ $natural: -1 }).limit(1);

// Oplog size
db.oplog.rs.stats().maxSize / (1024 * 1024);  // MB
```

## Failover and Elections

### Automatic Failover

When primary fails:
1. Secondaries detect failure (heartbeat)
2. Election starts
3. Secondary with highest priority and up-to-date data wins
4. New primary starts accepting writes

### Trigger Election

```javascript
// Step down current primary
rs.stepDown(60);

// Freeze member (prevent from becoming primary)
rs.freeze(120);  // 120 seconds
```

### Election Priority

```javascript
cfg = rs.conf();

// Higher priority members are preferred
cfg.members[0].priority = 2;  // Most preferred
cfg.members[1].priority = 1;  // Default
cfg.members[2].priority = 0;  // Never becomes primary

rs.reconfig(cfg);
```

## Maintenance

### Resync Member

```javascript
// On the member to resync
// 1. Stop mongod
// 2. Delete data directory
// 3. Start mongod
// Member will automatically resync from another member
```

### Resize Oplog

```javascript
// Increase oplog size
db.adminCommand({
  replSetResizeOplog: 1,
  size: 16000  // MB
});
```

### Rolling Maintenance

```bash
# For each secondary:
# 1. Shut down secondary
sudo systemctl stop mongod

# 2. Perform maintenance (upgrade, repair, etc.)
# ...

# 3. Start secondary
sudo systemctl start mongod

# 4. Wait for secondary to catch up
mongosh
rs.status()

# 5. Repeat for next secondary

# For primary:
# 1. Step down primary
rs.stepDown()

# 2. Perform maintenance on former primary
# 3. Start and it will rejoin as secondary
```

## Connection Strings

```javascript
// Single member connection
mongodb://host:27017/database

// Replica set connection
mongodb://host1:27017,host2:27017,host3:27017/database?replicaSet=rs0

// With authentication
mongodb://user:password@host1:27017,host2:27017,host3:27017/database?replicaSet=rs0&authSource=admin

// With read preference
mongodb://host1:27017,host2:27017,host3:27017/database?replicaSet=rs0&readPreference=secondaryPreferred

// Node.js connection
const { MongoClient } = require('mongodb');

const uri = "mongodb://host1:27017,host2:27017,host3:27017/database?replicaSet=rs0";
const client = new MongoClient(uri, {
  readPreference: 'secondaryPreferred',
  w: 'majority'
});
```

## Best Practices

1. **Odd number of members**: Use 3, 5, or 7 voting members
2. **Geographic distribution**: Spread members across data centers
3. **Monitor replication lag**: Alert if lag exceeds threshold
4. **Proper write concern**: Use `w: "majority"` for important writes
5. **Hidden members for analytics**: Don't impact production reads
6. **Delayed members for backups**: Protection against accidental deletes
7. **Regular testing**: Test failover scenarios
8. **Adequate oplog size**: Should cover hours or days of operations
9. **Monitor disk space**: Especially on secondaries
10. **Use arbiter sparingly**: Prefer data-bearing members

## Common Issues

### Secondary Lagging

```javascript
// Check lag
rs.printSecondaryReplicationInfo();

// Solutions:
// 1. Increase oplog size
db.adminCommand({ replSetResizeOplog: 1, size: 16000 });

// 2. Check network latency between members
// 3. Reduce load on secondary (analytics queries)
// 4. Upgrade hardware (disk I/O, network)
```

### Split Brain Prevention

```javascript
// Always use odd number of voting members
// Use majority write concern for critical operations
db.users.insertOne(
  { ... },
  { writeConcern: { w: "majority" } }
);
```

### Cannot Reach Primary

```javascript
// Check member status
rs.status();

// Check network connectivity
// Ensure all members can reach each other

// Force reconfiguration (last resort)
cfg = rs.conf();
rs.reconfig(cfg, { force: true });
```
