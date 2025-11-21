# Production Deployment Checklist

## Pre-Deployment Planning

### Hardware/Infrastructure
- [ ] CPU: 4+ cores recommended for production
- [ ] RAM: 8GB minimum, 32GB+ for large datasets
- [ ] Storage: SSD for better IOPS
- [ ] Network: Low latency between replica set members
- [ ] Separate servers for mongos, config servers, shards

### Architecture Decisions
- [ ] Standalone, Replica Set, or Sharded Cluster?
- [ ] Number of replica set members (3, 5, or 7 recommended)
- [ ] Geographic distribution for disaster recovery
- [ ] Sharding strategy and shard key chosen
- [ ] Read/write concern levels defined
- [ ] Connection pooling configuration

## Security Configuration

### Authentication
- [ ] Enable authentication
- [ ] Create admin user
- [ ] Create application-specific users with least privilege
- [ ] Use SCRAM-SHA-256 authentication (MongoDB 4.0+)
- [ ] Configure LDAP/Kerberos if required

```javascript
// Enable authentication in mongod.conf
security:
  authorization: enabled
  javascriptEnabled: false  // Disable server-side JS if not needed

// Create admin user
use admin
db.createUser({
  user: "admin",
  pwd: "strongPassword123!",
  roles: ["root"]
});

// Create application user
use myDatabase
db.createUser({
  user: "appUser",
  pwd: "appPassword123!",
  roles: [
    { role: "readWrite", db: "myDatabase" }
  ]
});
```

### Encryption
- [ ] Enable encryption at rest
- [ ] Enable TLS/SSL for network encryption
- [ ] Implement CSFLE for sensitive fields
- [ ] Rotate encryption keys regularly

```yaml
# mongod.conf
security:
  enableEncryption: true
  encryptionKeyFile: /path/to/keyfile

net:
  tls:
    mode: requireTLS
    certificateKeyFile: /path/to/cert.pem
    CAFile: /path/to/ca.pem
```

### Network Security
- [ ] Firewall rules configured
- [ ] Bind to specific IP (not 0.0.0.0)
- [ ] VPC/VPN for cross-region communication
- [ ] IP whitelist for Atlas clusters

```yaml
# mongod.conf
net:
  bindIp: 192.168.1.10,127.0.0.1  # Specific IPs only
  port: 27017
```

### Auditing
- [ ] Enable audit logging
- [ ] Configure audit filters
- [ ] Set up log rotation
- [ ] Monitor audit logs

```yaml
# mongod.conf
auditLog:
  destination: file
  format: JSON
  path: /var/log/mongodb/audit.json
  filter: '{ atype: { $in: ["authenticate", "authCheck"] } }'
```

## Performance Configuration

### Indexes
- [ ] All queries use indexes
- [ ] Indexes created for sort operations
- [ ] Compound indexes follow ESR rule
- [ ] No unused indexes
- [ ] Index build completed before production

```javascript
// Verify index usage
db.collection.find({ field: value }).explain("executionStats")

// Check for collection scans
db.system.profile.find({ "planSummary": "COLLSCAN" })
```

### Write Concern
- [ ] Appropriate write concern configured
- [ ] Majority write concern for critical data
- [ ] Journal enabled

```javascript
// Application level
db.collection.insertOne(
  { ... },
  { writeConcern: { w: "majority", j: true, wtimeout: 5000 } }
);

// Server level
db.adminCommand({
  setDefaultRWConcern: 1,
  defaultWriteConcern: {
    w: "majority",
    wtimeout: 5000
  }
});
```

### Read Preference
- [ ] Primary for strong consistency
- [ ] Secondary for analytics workloads
- [ ] Nearest for geo-distributed apps

```javascript
// Read from secondaries for reports
db.collection.find({})
  .readPref('secondary')
  .toArray();
```

### Connection Pooling
- [ ] Connection pool size configured
- [ ] Min pool size set
- [ ] Connection timeout configured

```javascript
// Node.js
const client = new MongoClient(uri, {
  maxPoolSize: 100,
  minPoolSize: 10,
  maxIdleTimeMS: 30000,
  serverSelectionTimeoutMS: 5000,
  socketTimeoutMS: 45000
});
```

## Monitoring Setup

### Metrics to Monitor
- [ ] CPU usage
- [ ] Memory usage
- [ ] Disk I/O
- [ ] Network I/O
- [ ] Connection count
- [ ] Query performance
- [ ] Replication lag
- [ ] Lock percentage
- [ ] Page faults

### Monitoring Tools
- [ ] MongoDB Atlas metrics (if using Atlas)
- [ ] Prometheus + Grafana
- [ ] PMM (Percona Monitoring)
- [ ] Cloud provider monitoring

### Alerts
- [ ] CPU > 80%
- [ ] Memory > 85%
- [ ] Disk > 90%
- [ ] Connections > 80% of max
- [ ] Replication lag > 10 seconds
- [ ] Slow queries > 1000ms
- [ ] Database down

```javascript
// Sample monitoring script
function checkHealth() {
  const status = db.serverStatus();

  // Check connections
  const connUsage = status.connections.current / status.connections.available;
  if (connUsage > 0.8) {
    alert(`High connection usage: ${connUsage * 100}%`);
  }

  // Check replication lag
  const replStatus = rs.status();
  const primary = replStatus.members.find(m => m.state === 1);

  replStatus.members.forEach(member => {
    if (member.state === 2) {
      const lag = (primary.optimeDate - member.optimeDate) / 1000;
      if (lag > 10) {
        alert(`Replication lag on ${member.name}: ${lag}s`);
      }
    }
  });
}
```

## Backup Strategy

### Backup Configuration
- [ ] Automated daily backups
- [ ] Backup retention policy defined
- [ ] Backup storage location configured
- [ ] Backup encryption enabled
- [ ] Test restore procedures

### Backup Methods
```bash
# mongodump for small databases
mongodump --uri="mongodb://localhost:27017/myDB" --gzip --out=/backup/

# File system snapshots for large databases
# LVM, EBS, etc.

# Atlas automated backups
# Configure in Atlas UI
```

### Disaster Recovery
- [ ] DR plan documented
- [ ] RTO/RPO defined
- [ ] DR drills scheduled
- [ ] Offsite backup copies

## High Availability

### Replica Set
- [ ] Minimum 3 members
- [ ] Odd number of voting members
- [ ] Members in different availability zones
- [ ] Arbiter added if needed
- [ ] Priority configured for preferred primary

```javascript
// Replica set configuration
rs.initiate({
  _id: "rs0",
  members: [
    { _id: 0, host: "mongo1:27017", priority: 2 },
    { _id: 1, host: "mongo2:27017", priority: 1 },
    { _id: 2, host: "mongo3:27017", priority: 1 }
  ]
});
```

### Sharding (if applicable)
- [ ] Shard key chosen carefully
- [ ] Config server replica set configured
- [ ] Mongos instances deployed
- [ ] Balancer configured
- [ ] Zone sharding configured if needed

## Application Configuration

### Connection String
- [ ] Production connection string configured
- [ ] All replica set members listed
- [ ] Replica set name included
- [ ] Authentication credentials secure
- [ ] Read preference specified

```javascript
// Production connection string
mongodb://user:password@mongo1:27017,mongo2:27017,mongo3:27017/myDB?replicaSet=rs0&authSource=admin&readPreference=primaryPreferred&w=majority
```

### Error Handling
- [ ] Connection retry logic
- [ ] Transaction retry logic
- [ ] Graceful degradation
- [ ] Proper logging

```javascript
// Retry logic
async function withRetry(operation, maxRetries = 3) {
  for (let i = 0; i < maxRetries; i++) {
    try {
      return await operation();
    } catch (error) {
      if (i === maxRetries - 1) throw error;
      await new Promise(resolve => setTimeout(resolve, 1000 * (i + 1)));
    }
  }
}
```

### Graceful Shutdown
- [ ] Application closes connections on shutdown
- [ ] Pending operations completed
- [ ] New connections rejected during shutdown

```javascript
// Node.js graceful shutdown
process.on('SIGINT', async () => {
  console.log('Shutting down gracefully...');
  await client.close();
  process.exit(0);
});
```

## Resource Limits

### Operating System
- [ ] File descriptor limits increased
- [ ] Swap disabled or minimized
- [ ] Transparent Huge Pages disabled
- [ ] NUMA configured properly

```bash
# Increase file descriptors
ulimit -n 64000

# Disable Transparent Huge Pages
echo never > /sys/kernel/mm/transparent_hugepage/enabled

# Disable swap
swapoff -a
```

### MongoDB Configuration
- [ ] WiredTiger cache size configured
- [ ] Max connections configured
- [ ] Oplog size appropriate

```yaml
# mongod.conf
storage:
  wiredTiger:
    engineConfig:
      cacheSizeGB: 16  # 50% of RAM

net:
  maxIncomingConnections: 1000
```

## Logging

### Log Configuration
- [ ] Log level set appropriately
- [ ] Log rotation configured
- [ ] Log retention policy
- [ ] Centralized logging (ELK, Splunk)

```yaml
# mongod.conf
systemLog:
  destination: file
  path: /var/log/mongodb/mongod.log
  logAppend: true
  logRotate: reopen

# Set up logrotate
/var/log/mongodb/*.log {
    daily
    rotate 7
    compress
    delaycompress
    notifempty
    create 0640 mongodb mongodb
    sharedscripts
    postrotate
        /bin/kill -SIGUSR1 `cat /var/run/mongodb/mongod.pid`
    endscript
}
```

### Profiler
- [ ] Profiler configured for slow queries
- [ ] Profile collection size limited

```javascript
// Enable slow query profiling
db.setProfilingLevel(1, { slowms: 100 });

// Create capped profile collection
db.setProfilingLevel(0);
db.system.profile.drop();
db.createCollection("system.profile", { capped: true, size: 1048576 });
db.setProfilingLevel(1, { slowms: 100 });
```

## Testing

### Pre-Production Testing
- [ ] Load testing completed
- [ ] Failover testing
- [ ] Backup/restore testing
- [ ] Connection pool testing
- [ ] Query performance testing

### Load Testing
```bash
# Use tools like:
# - Apache JMeter
# - Gatling
# - Artillery
# - Custom scripts

# Example with mongoperf
mongoperf < test.json
```

## Documentation

- [ ] Architecture diagram
- [ ] Runbook for common operations
- [ ] Disaster recovery procedures
- [ ] Contact information for on-call
- [ ] Connection strings documented
- [ ] Security procedures documented

## Deployment Day Checklist

### Pre-Deployment
- [ ] Backup current database
- [ ] Notify stakeholders
- [ ] Rollback plan ready
- [ ] Maintenance window scheduled

### Deployment
- [ ] Deploy in order: secondaries → primary
- [ ] Verify each deployment
- [ ] Monitor metrics
- [ ] Test application functionality

### Post-Deployment
- [ ] Verify all services running
- [ ] Check logs for errors
- [ ] Monitor metrics for anomalies
- [ ] Run smoke tests
- [ ] Notify stakeholders of completion

## Post-Deployment

### First 24 Hours
- [ ] Monitor CPU, memory, disk usage
- [ ] Check for slow queries
- [ ] Verify backup completed
- [ ] Review error logs
- [ ] Check replication lag

### First Week
- [ ] Review performance metrics
- [ ] Optimize slow queries
- [ ] Adjust connection pool if needed
- [ ] Review and tune indexes
- [ ] Update documentation

### Ongoing
- [ ] Weekly performance reviews
- [ ] Monthly backup restoration tests
- [ ] Quarterly DR drills
- [ ] Regular security audits
- [ ] Keep MongoDB updated

## Common Production Issues

### High CPU Usage
```javascript
// Check current operations
db.currentOp({ active: true });

// Check slow queries
db.system.profile.find({ millis: { $gt: 1000 } }).sort({ ts: -1 });

// Review missing indexes
db.collection.find().explain("executionStats");
```

### Memory Issues
```javascript
// Check WiredTiger cache
db.serverStatus().wiredTiger.cache;

// Adjust cache size if needed
storage:
  wiredTiger:
    engineConfig:
      cacheSizeGB: 20
```

### Connection Pool Exhaustion
```javascript
// Check connection count
db.serverStatus().connections;

// Increase max connections (with caution)
net:
  maxIncomingConnections: 2000

// Or optimize application connection pooling
```

### Replication Lag
```javascript
// Check oplog size
use local
db.oplog.rs.stats();

// Increase oplog if needed
db.adminCommand({ replSetResizeOplog: 1, size: 16000 });
```

## Security Checklist

- [ ] Authentication enabled
- [ ] Authorization configured
- [ ] TLS/SSL enabled
- [ ] Encryption at rest
- [ ] Network security (firewall, VPC)
- [ ] Audit logging enabled
- [ ] Regular security updates
- [ ] Penetration testing completed
- [ ] Compliance requirements met (GDPR, HIPAA, etc.)
- [ ] Secrets management (no hardcoded credentials)

## Final Checklist

- [ ] All tests passed
- [ ] Documentation complete
- [ ] Monitoring configured
- [ ] Backups automated
- [ ] Alerts configured
- [ ] DR plan tested
- [ ] Security hardened
- [ ] Performance optimized
- [ ] Team trained
- [ ] Go-live approval obtained

## Production Support

### On-Call Runbook

**High CPU**
1. Check current operations: `db.currentOp()`
2. Kill long-running queries if necessary
3. Review slow query log
4. Add missing indexes

**Database Down**
1. Check MongoDB process: `systemctl status mongod`
2. Review logs: `/var/log/mongodb/mongod.log`
3. Check disk space: `df -h`
4. Restart if safe: `systemctl restart mongod`
5. Failover to replica if needed

**Replication Lag**
1. Check network between members
2. Review oplog size
3. Check secondary load
4. Rebuild secondary if necessary

**Out of Disk Space**
1. Archive old data
2. Delete unnecessary files
3. Expand disk
4. Compact collections if needed
