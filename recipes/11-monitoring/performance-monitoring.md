# MongoDB Performance Monitoring

## Key Metrics to Monitor

### 1. Operations Per Second
### 2. Query Performance
### 3. Connection Count
### 4. Replication Lag
### 5. Memory Usage
### 6. Disk I/O
### 7. Lock Percentage
### 8. Page Faults

## Server Status

```javascript
// Get comprehensive server statistics
db.serverStatus()

// Key sections:
{
  connections: { current: 52, available: 819148 },
  opcounters: { insert: 1000, query: 5000, update: 500, delete: 100 },
  mem: { resident: 1024, virtual: 2048 },
  repl: { ... },
  locks: { ... }
}
```

### Monitor Connections

```javascript
// Current connections
db.serverStatus().connections

{
  current: 52,
  available: 819148,
  totalCreated: 1234
}

// Connection pool exhaustion alert
if (current / available > 0.8) {
  alert("Connection pool nearly exhausted");
}

// Active connections
db.currentOp({ active: true })
```

### Monitor Operations

```javascript
// Operations per second
db.serverStatus().opcounters

{
  insert: 1000,
  query: 5000,
  update: 500,
  delete: 100,
  getmore: 200,
  command: 3000
}

// Calculate rate
const stats1 = db.serverStatus().opcounters;
sleep(1000);
const stats2 = db.serverStatus().opcounters;

const insertsPerSecond = stats2.insert - stats1.insert;
```

### Monitor Memory

```javascript
// Memory usage
db.serverStatus().mem

{
  bits: 64,
  resident: 1024,  // MB in RAM
  virtual: 2048,   // MB virtual memory
  mapped: 512
}

// Working set size
db.serverStatus().wiredTiger.cache

{
  "bytes currently in the cache": 536870912,
  "maximum bytes configured": 1073741824,
  "percentage overhead": 8
}
```

## Database Profiler

### Enable Profiling

```javascript
// Profile slow queries (>100ms)
db.setProfilingLevel(1, { slowms: 100 })

// Profile all queries (debugging only)
db.setProfilingLevel(2)

// Disable profiling
db.setProfilingLevel(0)

// Check profiling status
db.getProfilingStatus()
{
  was: 1,
  slowms: 100,
  sampleRate: 1.0
}
```

### Analyze Slow Queries

```javascript
// Find slowest queries
db.system.profile.find({
  millis: { $gt: 100 }
}).sort({ millis: -1 }).limit(10)

// Queries by operation type
db.system.profile.aggregate([
  { $match: { millis: { $gt: 100 } } },
  {
    $group: {
      _id: "$op",
      count: { $sum: 1 },
      avgMs: { $avg: "$millis" },
      maxMs: { $max: "$millis" }
    }
  },
  { $sort: { avgMs: -1 } }
])

// Find queries without indexes
db.system.profile.find({
  "planSummary": "COLLSCAN"
}).limit(10)
```

### Profile Collection Size

```javascript
// Profile collection can grow large
db.system.profile.stats().size

// Drop and recreate with size limit
db.setProfilingLevel(0)
db.system.profile.drop()
db.createCollection("system.profile", { capped: true, size: 1048576 })  // 1MB
db.setProfilingLevel(1, { slowms: 100 })
```

## Current Operations

```javascript
// View all running operations
db.currentOp()

// Filter active operations
db.currentOp({ active: true })

// Long-running operations
db.currentOp({
  active: true,
  secs_running: { $gt: 10 }
})

// Operations waiting for locks
db.currentOp({
  waitingForLock: true
})

// Kill slow operation
db.killOp(opId)
```

## Index Statistics

```javascript
// Index usage statistics
db.collection.aggregate([{ $indexStats: {} }])

{
  name: "email_1",
  key: { email: 1 },
  host: "hostname:27017",
  accesses: {
    ops: 1234,
    since: ISODate("2024-01-01T00:00:00Z")
  }
}

// Find unused indexes
db.collection.aggregate([
  { $indexStats: {} },
  { $match: { "accesses.ops": 0 } }
])

// Index size
db.collection.stats().indexSizes

{
  "_id_": 12345,
  "email_1": 67890,
  "status_1_createdAt_-1": 54321
}
```

## Collection Statistics

```javascript
// Detailed collection stats
db.collection.stats()

{
  ns: "myDB.collection",
  size: 1048576,
  count: 10000,
  avgObjSize: 104,
  storageSize: 1048576,
  nindexes: 3,
  totalIndexSize: 524288,
  indexSizes: { ... }
}

// All collections size
db.stats()

// Database size
db.runCommand({ dbStats: 1, scale: 1024 })  // KB
```

## Replication Monitoring

```javascript
// Replica set status
rs.status()

// Key fields:
{
  members: [
    {
      _id: 0,
      name: "mongo1:27017",
      health: 1,  // 1 = healthy, 0 = down
      state: 1,   // 1 = PRIMARY, 2 = SECONDARY
      optime: { ... },
      optimeDate: ISODate("2024-01-15T10:30:00Z"),
      lastHeartbeat: ISODate("2024-01-15T10:30:05Z"),
      pingMs: 0
    }
  ]
}

// Replication info
rs.printReplicationInfo()

// Secondary lag
rs.printSecondaryReplicationInfo()

// Calculate lag in seconds
const primary = rs.status().members.find(m => m.state === 1);
const secondary = rs.status().members.find(m => m.state === 2);
const lagSeconds = (primary.optimeDate - secondary.optimeDate) / 1000;
```

## Monitoring with Atlas

### Built-in Metrics

```yaml
Atlas Metrics Dashboard:
  - Real-time Performance Panel
  - Operations per second
  - Query targeting (ratio of returned docs to scanned)
  - Connections
  - Network I/O
  - Disk IOPS
  - CPU utilization
  - Memory usage

Access: Cluster → Metrics
```

### Performance Advisor

```yaml
Atlas Performance Advisor:
  - Automatic index recommendations
  - Slow query analysis
  - Schema anti-patterns

Recommendations based on:
  - Query shapes
  - Execution statistics
  - Index usage
```

### Real-Time Alerts

```javascript
// Configure alerts in Atlas UI
// Alerts → Add Alert

Common Alerts:
- CPU usage > 80%
- Connections > 80% of max
- Disk usage > 90%
- Replication lag > 30 seconds
- Query execution time > 1000ms
- Oplog window < 2 hours

Notification channels:
- Email
- Slack
- PagerDuty
- Webhook
```

## Monitoring Tools

### 1. mongostat

```bash
# Real-time statistics
mongostat --host localhost:27017

# Output every 5 seconds
mongostat 5

# Specific fields
mongostat --rowcount 10 -O host,conn,qrw,arw

# Fields:
# insert/query/update/delete: operations per second
# qrw: queued reads/writes
# arw: active reads/writes
# conn: connections
# time: timestamp
```

### 2. mongotop

```bash
# Track time spent in read/write per collection
mongotop

# Update every 10 seconds
mongotop 10

# Output:
#                  ns    total    read    write
# myDB.collection1   100ms    60ms     40ms
# myDB.collection2    50ms    50ms      0ms
```

### 3. MongoDB Compass

```yaml
Compass - GUI for MongoDB:
  - Real-time performance stats
  - Query performance
  - Index recommendations
  - Schema analysis
  - Query history
  - Validation rules

Download: https://www.mongodb.com/products/compass
```

### 4. Prometheus + Grafana

```yaml
# Install MongoDB Exporter
# https://github.com/percona/mongodb_exporter

# Run exporter
mongodb_exporter --mongodb.uri=mongodb://localhost:27017

# Configure Prometheus
# prometheus.yml
scrape_configs:
  - job_name: 'mongodb'
    static_configs:
      - targets: ['localhost:9216']

# Import Grafana dashboard
# https://grafana.com/grafana/dashboards/2583
```

### 5. PMM (Percona Monitoring and Management)

```bash
# Install PMM Server
docker run -d \
  -p 443:443 \
  -p 80:80 \
  --name pmm-server \
  percona/pmm-server:latest

# Install PMM Client
sudo apt install pmm2-client

# Add MongoDB service
sudo pmm-admin add mongodb \
  --uri=mongodb://localhost:27017
```

## Custom Monitoring Script

```javascript
#!/usr/bin/env mongosh

// monitoring.js

function checkHealth() {
  const status = db.serverStatus();
  const connections = status.connections;
  const memory = status.mem;
  const ops = status.opcounters;

  // Connection health
  const connUsage = connections.current / connections.available;
  if (connUsage > 0.8) {
    print(`WARNING: ${connUsage * 100}% connections used`);
  }

  // Memory
  if (memory.resident > 8000) {  // 8GB
    print(`WARNING: High memory usage: ${memory.resident}MB`);
  }

  // Replication lag (if replica set)
  try {
    const replStatus = rs.status();
    const primary = replStatus.members.find(m => m.state === 1);

    replStatus.members.forEach(member => {
      if (member.state === 2) {  // Secondary
        const lag = (primary.optimeDate - member.optimeDate) / 1000;
        if (lag > 10) {
          print(`WARNING: ${member.name} lag: ${lag}s`);
        }
      }
    });
  } catch (e) {
    // Not a replica set
  }

  // Slow queries
  const slowQueries = db.system.profile.count({
    millis: { $gt: 1000 }
  });
  if (slowQueries > 100) {
    print(`WARNING: ${slowQueries} slow queries detected`);
  }

  return {
    timestamp: new Date(),
    connections: connUsage,
    memoryMB: memory.resident,
    opsPerSec: ops,
    status: "OK"
  };
}

// Run check
printjson(checkHealth());
```

```bash
# Schedule with cron
*/5 * * * * /usr/bin/mongosh /path/to/monitoring.js >> /var/log/mongodb-health.log
```

## Alerting Examples

### Node.js Monitoring

```javascript
const { MongoClient } = require('mongodb');
const nodemailer = require('nodemailer');

async function monitorMongoDB() {
  const client = new MongoClient('mongodb://localhost:27017');
  await client.connect();

  const admin = client.db().admin();
  const status = await admin.serverStatus();

  // Check connection pool
  const connUsage = status.connections.current / status.connections.available;
  if (connUsage > 0.8) {
    await sendAlert(`Connection pool ${connUsage * 100}% full`);
  }

  // Check replication lag
  if (status.repl) {
    const replStatus = await admin.command({ replSetGetStatus: 1 });
    const primary = replStatus.members.find(m => m.state === 1);

    for (const member of replStatus.members) {
      if (member.state === 2) {
        const lag = (primary.optimeDate - member.optimeDate) / 1000;
        if (lag > 30) {
          await sendAlert(`Replication lag on ${member.name}: ${lag}s`);
        }
      }
    }
  }

  await client.close();
}

async function sendAlert(message) {
  // Send email, Slack message, etc.
  console.error(`ALERT: ${message}`);

  const transporter = nodemailer.createTransporter({...});
  await transporter.sendMail({
    to: 'admin@example.com',
    subject: 'MongoDB Alert',
    text: message
  });
}

// Run every minute
setInterval(monitorMongoDB, 60000);
```

## Monitoring Checklist

- [ ] Enable profiler for slow queries
- [ ] Monitor connection count
- [ ] Track operations per second
- [ ] Monitor memory usage
- [ ] Check replication lag (if replica set)
- [ ] Monitor disk usage
- [ ] Track slow queries
- [ ] Review index usage
- [ ] Monitor lock percentage
- [ ] Set up alerts for critical metrics
- [ ] Regular performance reviews
- [ ] Test alert notifications
- [ ] Document baseline metrics
- [ ] Monitor backup success

## Performance Baselines

```javascript
// Establish baselines for your workload
{
  connections: {
    normal: 50-100,
    peak: 200,
    max: 1000
  },
  operations: {
    inserts: 1000/sec,
    queries: 5000/sec,
    updates: 500/sec
  },
  memory: {
    resident: 4000-6000 MB,
    cache: 80% hit ratio
  },
  replication: {
    lag: < 1 second normally,
    alert: > 10 seconds
  },
  queries: {
    p50: 10ms,
    p95: 100ms,
    p99: 500ms
  }
}
```
