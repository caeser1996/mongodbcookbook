# Connecting to MongoDB

## Using mongosh (MongoDB Shell)

### Local Connection

```bash
# Connect to localhost
mongosh

# Connect with specific host and port
mongosh --host localhost --port 27017

# Connect to specific database
mongosh myDatabase
```

### Remote Connection

```bash
# Connect to remote server
mongosh "mongodb://username:password@hostname:27017/database"

# With authentication database
mongosh "mongodb://username:password@hostname:27017/database?authSource=admin"
```

### MongoDB Atlas Connection

```bash
# Standard connection string
mongosh "mongodb+srv://username:password@cluster0.xxxxx.mongodb.net/myDatabase"

# With options
mongosh "mongodb+srv://username:password@cluster0.xxxxx.mongodb.net/myDatabase?retryWrites=true&w=majority"
```

## Connection Strings

### Standard Format

```
mongodb://[username:password@]host1[:port1][,...hostN[:portN]][/[defaultauthdb][?options]]
```

### Examples

```javascript
// Local without auth
mongodb://localhost:27017/mydb

// With authentication
mongodb://myUser:myPassword@localhost:27017/mydb?authSource=admin

// Replica set
mongodb://host1:27017,host2:27017,host3:27017/mydb?replicaSet=myReplicaSet

// With SSL
mongodb://username:password@hostname:27017/database?ssl=true

// Atlas (DNS seedlist)
mongodb+srv://username:password@cluster.xxxxx.mongodb.net/database
```

## Programming Language Connections

### Node.js

```javascript
const { MongoClient } = require('mongodb');

const uri = "mongodb://localhost:27017";
const client = new MongoClient(uri);

async function connect() {
  try {
    await client.connect();
    console.log("Connected to MongoDB");

    const database = client.db('myDatabase');
    const collection = database.collection('myCollection');

    // Your operations here

  } finally {
    await client.close();
  }
}

connect();
```

### Python

```python
from pymongo import MongoClient

# Local connection
client = MongoClient('mongodb://localhost:27017/')

# With authentication
client = MongoClient('mongodb://username:password@localhost:27017/')

# Access database and collection
db = client['myDatabase']
collection = db['myCollection']

# Operations
result = collection.find_one({"name": "John"})
print(result)

# Close connection
client.close()
```

### Java

```java
import com.mongodb.client.MongoClients;
import com.mongodb.client.MongoClient;
import com.mongodb.client.MongoDatabase;
import com.mongodb.client.MongoCollection;
import org.bson.Document;

public class MongoDBConnection {
    public static void main(String[] args) {
        String uri = "mongodb://localhost:27017";

        try (MongoClient mongoClient = MongoClients.create(uri)) {
            MongoDatabase database = mongoClient.getDatabase("myDatabase");
            MongoCollection<Document> collection = database.getCollection("myCollection");

            // Your operations here
            Document doc = collection.find().first();
            System.out.println(doc.toJson());
        }
    }
}
```

### PHP

```php
<?php
require 'vendor/autoload.php';

$client = new MongoDB\Client("mongodb://localhost:27017");

$database = $client->myDatabase;
$collection = $database->myCollection;

$result = $collection->findOne(['name' => 'John']);
var_dump($result);
?>
```

## Connection Pooling

### Node.js with Pool Options

```javascript
const { MongoClient } = require('mongodb');

const uri = "mongodb://localhost:27017";
const client = new MongoClient(uri, {
  maxPoolSize: 50,
  minPoolSize: 10,
  maxIdleTimeMS: 30000,
  waitQueueTimeoutMS: 5000
});
```

### Python with Pool Options

```python
from pymongo import MongoClient

client = MongoClient(
    'mongodb://localhost:27017/',
    maxPoolSize=50,
    minPoolSize=10,
    maxIdleTimeMS=30000
)
```

## Troubleshooting Connection Issues

### Test Connection

```javascript
// Node.js - Test connection
const { MongoClient } = require('mongodb');

async function testConnection() {
  const uri = "mongodb://localhost:27017";
  const client = new MongoClient(uri);

  try {
    await client.connect();
    await client.db("admin").command({ ping: 1 });
    console.log("Successfully connected to MongoDB");
  } catch (error) {
    console.error("Connection failed:", error);
  } finally {
    await client.close();
  }
}

testConnection();
```

### Common Connection Errors

**Error: connect ECONNREFUSED**
- MongoDB service is not running
- Wrong host or port
- Firewall blocking connection

**Error: Authentication failed**
- Wrong username or password
- Wrong authSource database
- User doesn't have required permissions

**Error: connection timeout**
- Network issues
- MongoDB not accessible from current location
- IP not whitelisted (for Atlas)

### Check MongoDB is Running

```bash
# Linux/Mac
ps aux | grep mongod

# Check port
netstat -an | grep 27017

# Check MongoDB status
sudo systemctl status mongod
```
