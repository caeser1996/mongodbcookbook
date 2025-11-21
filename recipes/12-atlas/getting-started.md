# MongoDB Atlas - Getting Started

## What is MongoDB Atlas?

MongoDB Atlas is a fully managed cloud database service that handles deployment, management, and scaling of MongoDB databases across AWS, Azure, and Google Cloud.

## Key Features

- **Automated Backups**: Continuous backups with point-in-time recovery
- **Auto-Scaling**: Automatic scaling based on workload
- **Global Clusters**: Deploy across multiple regions
- **Built-in Security**: Encryption, authentication, network isolation
- **Performance Monitoring**: Real-time metrics and alerts
- **Search**: Full-text search with Atlas Search
- **Vector Search**: AI-powered semantic search
- **Data Federation**: Query data across Atlas, S3, HTTP sources

## Creating Your First Cluster

### Step 1: Sign Up

1. Go to https://www.mongodb.com/cloud/atlas/register
2. Create free account
3. Verify email

### Step 2: Create Cluster

```bash
# Using Atlas UI:
# 1. Click "Build a Database"
# 2. Choose deployment type:
#    - Serverless (pay per operation)
#    - Dedicated (M10+, production)
#    - Shared (M0, free tier)

# Free Tier (M0):
# - 512 MB storage
# - Shared RAM
# - No credit card required
# - Perfect for learning

# Production (M10+):
# - Dedicated resources
# - Auto-scaling
# - Advanced features
```

### Step 3: Configure Cluster

```yaml
Cluster Name: MyCluster
Cloud Provider: AWS / Azure / GCP
Region: Choose closest to users
Tier: M0 (Free) or M10+ (Production)
MongoDB Version: Latest stable
```

### Step 4: Security Setup

```bash
# Database Access
# 1. Create database user
Username: myUser
Password: StrongPassword123
Role: Atlas Admin / Read Write

# Network Access
# 2. Add IP to whitelist
# - Add current IP
# - Or allow access from anywhere: 0.0.0.0/0 (testing only)
# - Production: Specific IPs or VPC peering
```

### Step 5: Connect to Cluster

```javascript
// Get connection string from Atlas UI
// Connect -> Drivers -> Node.js

const { MongoClient } = require('mongodb');

const uri = "mongodb+srv://myUser:StrongPassword123@mycluster.xxxxx.mongodb.net/?retryWrites=true&w=majority";

const client = new MongoClient(uri);

async function run() {
  try {
    await client.connect();
    console.log("Connected to Atlas!");

    const db = client.db('myDatabase');
    const collection = db.collection('users');

    await collection.insertOne({ name: 'John Doe' });
    console.log("Document inserted");

  } finally {
    await client.close();
  }
}

run();
```

## Atlas CLI

### Installation

```bash
# macOS
brew install mongodb-atlas

# Linux
curl -s https://raw.githubusercontent.com/mongodb/mongodb-atlas-cli/master/install.sh | bash

# Windows
# Download from GitHub releases
```

### Authentication

```bash
# Login to Atlas
atlas auth login

# Set default organization
atlas config set org_id <org-id>

# Set default project
atlas config set project_id <project-id>
```

### Cluster Management

```bash
# List clusters
atlas clusters list

# Describe cluster
atlas clusters describe MyCluster

# Create cluster
atlas clusters create MyNewCluster \
  --provider AWS \
  --region US_EAST_1 \
  --tier M10 \
  --diskSizeGB 10

# Scale cluster
atlas clusters update MyCluster --tier M20

# Delete cluster
atlas clusters delete MyCluster
```

## Connection Strings

### Standard Connection String

```javascript
mongodb+srv://username:password@cluster.xxxxx.mongodb.net/database
```

### With Options

```javascript
mongodb+srv://username:password@cluster.xxxxx.mongodb.net/database?retryWrites=true&w=majority&readPreference=secondaryPreferred
```

### SRV vs Standard

```javascript
// SRV (recommended for Atlas)
mongodb+srv://cluster.xxxxx.mongodb.net/

// Standard
mongodb://host1:27017,host2:27017,host3:27017/
```

## Atlas Features

### 1. Automated Backups

```bash
# Configure in Atlas UI:
# Backup -> Configure

# Snapshot frequency
Snapshot Every: 6 hours, 12 hours, 24 hours

# Retention
Daily: Keep for X days
Weekly: Keep for X weeks
Monthly: Keep for X months

# Point-in-time restore
Restore to any point within the last 24 hours
```

### 2. Performance Advisor

```javascript
// Automatically suggests indexes based on query patterns

// View in Atlas UI:
// Performance Advisor -> View Recommendations

// Example recommendation:
{
  "index": { "email": 1, "status": 1 },
  "namespace": "myDB.users",
  "impact": "High",
  "queries": [
    "db.users.find({ email: '...', status: 'active' })"
  ]
}
```

### 3. Real-Time Performance Panel

```bash
# Monitor in Atlas UI:
# Metrics -> Real-time

# Key metrics:
- Operations per second
- Query targeting
- Connections
- Network utilization
- Disk IOPS
- CPU utilization
- Memory usage
```

### 4. Alerts

```bash
# Configure in Atlas UI:
# Alerts -> Add Alert

# Common alerts:
- CPU usage > 80%
- Connections > 90% of max
- Disk usage > 90%
- Replication lag > X seconds
- Query execution time > X ms
```

### 5. Database Access Management

```javascript
// Create user via Atlas UI or CLI
atlas dbusers create \
  --username myUser \
  --password myPassword \
  --role readWriteAnyDatabase

// Built-in roles:
// - atlasAdmin: All privileges
// - readWriteAnyDatabase: Read/write all databases
// - readAnyDatabase: Read all databases
// - dbAdmin: Database administration
// - clusterMonitor: Monitoring only

// Custom roles
{
  "role": "myCustomRole",
  "privileges": [
    {
      "resource": { "db": "myDB", "collection": "users" },
      "actions": ["find", "insert"]
    }
  ]
}
```

### 6. Network Security

```bash
# IP Whitelist
atlas accessLists create \
  --entry 203.0.113.0/24 \
  --type cidrBlock

# Private Endpoint (AWS)
atlas privateEndpoints aws create \
  --region us-east-1

# VPC Peering
atlas networking peering create \
  --provider AWS \
  --region us-east-1 \
  --vpcId vpc-abc123
```

## Multi-Region Clusters

```javascript
// Deploy across multiple regions for:
// - Low latency for global users
// - High availability
// - Disaster recovery

// Configuration:
{
  "replicationSpecs": [
    {
      "regionConfigs": [
        {
          "region": "US_EAST_1",
          "priority": 7,
          "electableNodes": 1
        },
        {
          "region": "EU_WEST_1",
          "priority": 6,
          "electableNodes": 1
        },
        {
          "region": "AP_SOUTHEAST_1",
          "priority": 5,
          "electableNodes": 1
        }
      ]
    }
  ]
}
```

## Atlas Data API

```bash
# Enable Data API in Atlas UI
# App Services -> Data API -> Enable

# HTTP endpoints for CRUD operations
# No driver needed!
```

### Read Documents

```bash
curl -X POST \
  https://data.mongodb-api.com/app/myapp-xxxxx/endpoint/data/v1/action/findOne \
  -H 'Content-Type: application/json' \
  -H 'api-key: YOUR_API_KEY' \
  -d '{
    "dataSource": "MyCluster",
    "database": "myDB",
    "collection": "users",
    "filter": { "email": "john@example.com" }
  }'
```

### Insert Document

```bash
curl -X POST \
  https://data.mongodb-api.com/app/myapp-xxxxx/endpoint/data/v1/action/insertOne \
  -H 'Content-Type: application/json' \
  -H 'api-key: YOUR_API_KEY' \
  -d '{
    "dataSource": "MyCluster",
    "database": "myDB",
    "collection": "users",
    "document": {
      "name": "Jane Doe",
      "email": "jane@example.com"
    }
  }'
```

## Atlas App Services

### Triggers

```javascript
// Database triggers - respond to data changes
// Configure in Atlas UI: App Services -> Triggers

{
  "name": "newUserTrigger",
  "type": "DATABASE",
  "config": {
    "operation_types": ["INSERT"],
    "database": "myDB",
    "collection": "users",
    "full_document": true
  },
  "function": "exports = function(changeEvent) { /* send welcome email */ }"
}
```

### Scheduled Triggers

```javascript
// Run functions on a schedule
{
  "name": "dailyReport",
  "type": "SCHEDULED",
  "config": {
    "schedule": "0 0 * * *"  // Every day at midnight
  },
  "function": "exports = function() { /* generate report */ }"
}
```

### Functions

```javascript
// Serverless functions in Atlas
exports = async function(arg) {
  const mongodb = context.services.get("mongodb-atlas");
  const users = mongodb.db("myDB").collection("users");

  return await users.find({ status: "active" }).toArray();
};
```

## Atlas Search

See dedicated Vector Search recipe for AI-powered search capabilities.

```javascript
// Full-text search
db.products.aggregate([
  {
    $search: {
      index: "default",
      text: {
        query: "laptop",
        path: ["name", "description"]
      }
    }
  }
]);
```

## Cost Optimization

```bash
# 1. Use Free Tier (M0) for development
# 2. Right-size clusters
# 3. Enable auto-scaling
# 4. Use serverless for variable workloads
# 5. Archive old data
# 6. Monitor and optimize queries
# 7. Use connection pooling
# 8. Implement caching (Redis, etc.)
```

## Best Practices

1. **Use Free Tier for Development**: M0 clusters for testing
2. **Enable Backups**: Always enable for production
3. **Set Up Alerts**: Monitor cluster health
4. **IP Whitelist**: Restrict network access
5. **Use Strong Passwords**: For database users
6. **Connection Pooling**: Reuse connections
7. **Index Optimization**: Use Performance Advisor
8. **Multi-Region**: For global applications
9. **Regular Monitoring**: Check metrics dashboard
10. **Security**: Enable encryption, audit logs

## Migration to Atlas

```bash
# Using mongodump/mongorestore
mongodump --uri="mongodb://source-host:27017/myDB"
mongorestore --uri="mongodb+srv://user:pass@atlas-cluster.net/myDB" ./dump

# Using Atlas Live Migration
# Atlas UI -> Migrate Data to This Cluster
# - Supports live migration with minimal downtime
# - Syncs data from source to Atlas
# - Switch over when ready
```

## Troubleshooting

### Connection Issues

```bash
# Check IP whitelist
atlas accessLists list

# Test connection
mongosh "mongodb+srv://cluster.net/test"

# Verify credentials
atlas dbusers list
```

### Performance Issues

```bash
# Check slow queries
# Atlas UI -> Performance -> Query Profiler

# Review indexes
# Atlas UI -> Performance -> Performance Advisor

# Monitor metrics
# Atlas UI -> Metrics
```
