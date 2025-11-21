# MongoDB Backup and Recovery

## Backup Strategies

### 1. mongodump / mongorestore

Simple backup using MongoDB tools.

#### Basic Backup

```bash
# Backup entire database
mongodump --db myDatabase --out /backup/path

# Backup specific collection
mongodump --db myDatabase --collection users --out /backup/path

# Backup with authentication
mongodump --uri="mongodb://user:password@localhost:27017/myDatabase" --out /backup/path

# Backup from Atlas
mongodump --uri="mongodb+srv://user:password@cluster.mongodb.net/myDB" --out /backup/path

# Compress backup
mongodump --db myDatabase --archive=/backup/mydb.archive --gzip
```

#### Restore

```bash
# Restore database
mongorestore --db myDatabase /backup/path/myDatabase

# Restore from archive
mongorestore --archive=/backup/mydb.archive --gzip

# Restore to different database
mongorestore --nsFrom="sourceDB.*" --nsTo="targetDB.*" /backup/path

# Restore specific collection
mongorestore --db myDatabase --collection users /backup/path/myDatabase/users.bson

# Drop existing data before restore
mongorestore --drop --db myDatabase /backup/path/myDatabase
```

#### Scheduled Backups

```bash
#!/bin/bash
# backup-script.sh

DATE=$(date +%Y%m%d_%H%M%S)
BACKUP_DIR="/backups/mongodb"
DB_NAME="myDatabase"

# Create backup
mongodump \
  --uri="mongodb://localhost:27017" \
  --db=$DB_NAME \
  --archive=$BACKUP_DIR/backup_${DB_NAME}_${DATE}.archive \
  --gzip

# Keep only last 7 days
find $BACKUP_DIR -name "backup_${DB_NAME}_*.archive" -mtime +7 -delete

echo "Backup completed: backup_${DB_NAME}_${DATE}.archive"
```

```bash
# Add to crontab for daily backups at 2 AM
crontab -e

# Add this line
0 2 * * * /path/to/backup-script.sh
```

### 2. File System Snapshots

Faster for large databases using LVM, EBS, or cloud provider snapshots.

#### Prerequisites

```bash
# Ensure data consistency before snapshot
mongosh

# Flush all writes to disk
db.fsyncLock()

# Take snapshot (method depends on file system)
# LVM snapshot example:
sudo lvcreate --size 10G --snapshot --name mongodb-snap /dev/vg/mongodb

# Unlock
db.fsyncUnlock()
```

#### AWS EBS Snapshot

```bash
# Install AWS CLI
pip install awscli

# Create snapshot
aws ec2 create-snapshot \
  --volume-id vol-1234567890abcdef0 \
  --description "MongoDB backup $(date +%Y%m%d)"

# List snapshots
aws ec2 describe-snapshots --owner-ids self

# Restore from snapshot
# 1. Create volume from snapshot
aws ec2 create-volume \
  --snapshot-id snap-1234567890abcdef0 \
  --availability-zone us-east-1a

# 2. Attach to instance
# 3. Mount and start MongoDB
```

### 3. Atlas Automated Backups

Atlas provides continuous cloud backups.

#### Enable Backups (Atlas UI)

```yaml
Cluster → Backup → Configure

Snapshot Schedule:
  - Every 6, 12, or 24 hours
  - Retention: Daily, Weekly, Monthly

Point-in-Time Restore:
  - Restore to any point in last 24 hours
  - 1-second granularity

Features:
  - Automatic
  - No performance impact
  - Encrypted backups
  - Cross-region backup copies
```

#### Restore from Atlas

```javascript
// Via Atlas UI:
// 1. Cluster → Backup
// 2. Select snapshot or point-in-time
// 3. Choose restore method:
//    - Download
//    - Automated Restore
//    - Query Restore

// Automated Restore creates new cluster
// Point-in-Time Restore: any second in last 24 hours
```

### 4. Replica Set Delayed Member

Natural backup using delayed replica.

```javascript
// Configure delayed member (1 hour delay)
cfg = rs.conf();

cfg.members[2] = {
  _id: 2,
  host: "mongodb3:27017",
  priority: 0,
  hidden: true,
  slaveDelay: 3600  // 1 hour delay
};

rs.reconfig(cfg);

// If data is accidentally deleted, restore from delayed member
// before the change replicates
```

## Point-in-Time Recovery

### Using Oplog

```bash
# 1. Take a base backup
mongodump --db myDatabase --out /backup/base

# 2. Continuously backup oplog
mongodump --db local --collection oplog.rs --out /backup/oplog/$(date +%Y%m%d_%H%M%S)

# 3. Restore to specific point in time
# Restore base backup
mongorestore --db myDatabase /backup/base/myDatabase

# Replay oplog up to specific timestamp
mongorestore \
  --oplogReplay \
  --oplogLimit 1609459200:1 \
  /backup/oplog/*/local/oplog.rs.bson
```

### Atlas Point-in-Time Restore

```yaml
# Atlas provides native point-in-time restore
# Restore to any second within retention period

Steps:
1. Cluster → Backup
2. Select "Point in Time"
3. Choose timestamp
4. Select restore destination:
   - New cluster
   - Download
   - Query specific data
```

## Backup Best Practices

### 1. Regular Testing

```bash
#!/bin/bash
# test-restore.sh

# Restore to test environment
mongorestore \
  --uri="mongodb://test-server:27017" \
  --drop \
  /backup/latest/

# Verify data
mongosh --host test-server --eval "
  db.users.countDocuments();
  db.orders.countDocuments();
"

# Run application tests
npm test
```

### 2. Multiple Backup Locations

```bash
# Local backup
mongodump --archive=/local/backup.archive --gzip

# Upload to S3
aws s3 cp /local/backup.archive s3://my-backups/mongodb/

# Upload to another cloud (Azure/GCP)
# ...

# Keep 3-2-1 backup strategy:
# - 3 copies
# - 2 different media
# - 1 offsite
```

### 3. Encryption

```bash
# Encrypt backup
mongodump --archive | gpg --encrypt --recipient admin@company.com > backup.archive.gpg

# Decrypt and restore
gpg --decrypt backup.archive.gpg | mongorestore --archive
```

### 4. Monitoring

```bash
# Monitor backup size and duration
#!/bin/bash

START_TIME=$(date +%s)

mongodump --archive=/backup/db.archive --gzip

END_TIME=$(date +%s)
DURATION=$((END_TIME - START_TIME))
SIZE=$(du -h /backup/db.archive | cut -f1)

# Send to monitoring system
echo "Backup completed in ${DURATION}s, size: ${SIZE}"

# Alert if duration or size is unusual
if [ $DURATION -gt 3600 ]; then
  echo "WARNING: Backup took over 1 hour"
fi
```

## Disaster Recovery

### Recovery Plan

```yaml
1. Assessment:
   - Identify what was lost
   - Determine recovery point objective (RPO)
   - Determine recovery time objective (RTO)

2. Restore Strategy:
   - Latest backup + oplog replay
   - Point-in-time restore (Atlas)
   - Delayed replica set member

3. Validation:
   - Verify data integrity
   - Check application functionality
   - Compare with production logs

4. Failover:
   - Update connection strings
   - Redirect traffic
   - Monitor performance
```

### Restore Procedures

#### Full Database Restore

```bash
# 1. Stop application
systemctl stop myapp

# 2. Drop existing database
mongosh --eval "db.dropDatabase()"

# 3. Restore backup
mongorestore --db myDatabase /backup/latest/myDatabase

# 4. Verify data
mongosh --eval "
  use myDatabase;
  db.users.countDocuments();
  db.orders.find().limit(1);
"

# 5. Restart application
systemctl start myapp

# 6. Monitor logs
tail -f /var/log/myapp/app.log
```

#### Selective Restore

```bash
# Restore specific collection
mongorestore \
  --db myDatabase \
  --collection users \
  /backup/latest/myDatabase/users.bson

# Restore with query filter
mongoexport \
  --db myDatabase \
  --collection orders \
  --query '{"status": "pending"}' \
  --out pending_orders.json

mongoimport \
  --db myDatabase \
  --collection orders_restored \
  --file pending_orders.json
```

## Export/Import for Data Migration

### Export

```bash
# Export to JSON
mongoexport \
  --db myDatabase \
  --collection users \
  --out users.json

# Export with query
mongoexport \
  --db myDatabase \
  --collection users \
  --query '{"status": "active"}' \
  --out active_users.json

# Export to CSV
mongoexport \
  --db myDatabase \
  --collection users \
  --type=csv \
  --fields name,email,createdAt \
  --out users.csv
```

### Import

```bash
# Import JSON
mongoimport \
  --db myDatabase \
  --collection users \
  --file users.json

# Import CSV
mongoimport \
  --db myDatabase \
  --collection users \
  --type=csv \
  --headerline \
  --file users.csv

# Import with transformation
mongoimport \
  --db myDatabase \
  --collection users \
  --file users.json \
  --mode upsert \
  --upsertFields email
```

## Backup Checklist

- [ ] Automated daily backups
- [ ] Test restores monthly
- [ ] Store backups in multiple locations
- [ ] Encrypt sensitive backups
- [ ] Monitor backup success/failure
- [ ] Document recovery procedures
- [ ] Set up alerts for backup failures
- [ ] Verify backup integrity
- [ ] Maintain backup retention policy
- [ ] Include configuration files in backup
- [ ] Test disaster recovery plan annually
- [ ] Keep backup credentials secure
- [ ] Monitor backup storage usage

## Common Issues

### Backup Too Large

```bash
# Use compression
mongodump --archive --gzip | split -b 1G - backup.archive.gz.

# Backup specific collections
mongodump --db myDatabase --collection large_collection --gzip

# Use incremental backups with oplog
```

### Slow Restore

```bash
# Parallel restore
mongorestore --numParallelCollections=4 /backup/path

# Disable index creation during restore, rebuild after
mongorestore --noIndexRestore /backup/path
mongosh --eval "db.collection.createIndexes([...])"
```

### Out of Disk Space

```bash
# Compress old backups
gzip /backup/*.archive

# Delete old backups
find /backup -mtime +30 -delete

# Use remote storage (S3, Azure Blob)
```

## Backup vs Replication

```yaml
Replication:
  - NOT a backup solution
  - Protects against hardware failure
  - Does NOT protect against data corruption or accidental deletion
  - Replicates all changes (including mistakes)

Backups:
  - Point-in-time recovery
  - Protection against corruption and accidents
  - Offsite storage
  - Long-term retention

Use both for complete protection!
```
