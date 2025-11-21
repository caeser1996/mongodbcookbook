# MongoDB Change Streams

## What are Change Streams?

Change Streams allow applications to subscribe to real-time data changes in MongoDB. Available in MongoDB 3.6+ for replica sets and 4.0+ for sharded clusters.

## Use Cases

- **Real-time notifications**: Notify users of changes
- **Data synchronization**: Sync data to other systems
- **Caching invalidation**: Update caches when data changes
- **Audit logging**: Track all changes
- **Event-driven architecture**: Trigger workflows
- **Real-time dashboards**: Update UI in real-time
- **ETL pipelines**: Extract changed data

## Basic Change Stream

### Node.js

```javascript
const { MongoClient } = require('mongodb');

async function watchCollection() {
  const client = new MongoClient('mongodb://localhost:27017');
  await client.connect();

  const collection = client.db('myDB').collection('users');

  // Open change stream
  const changeStream = collection.watch();

  console.log('Watching for changes...');

  // Listen for changes
  changeStream.on('change', (change) => {
    console.log('Change detected:', change);
  });

  // Handle errors
  changeStream.on('error', (error) => {
    console.error('Change stream error:', error);
  });

  // Close after some time (example)
  // setTimeout(() => changeStream.close(), 60000);
}

watchCollection();
```

### Python

```python
from pymongo import MongoClient

client = MongoClient('mongodb://localhost:27017')
collection = client.myDB.users

# Watch collection
with collection.watch() as change_stream:
    for change in change_stream:
        print(f'Change detected: {change}')
```

### mongosh

```javascript
// Watch collection
const changeStream = db.users.watch();

while (!changeStream.isClosed()) {
  if (changeStream.hasNext()) {
    const change = changeStream.next();
    printjson(change);
  }
}
```

## Change Event Structure

```javascript
{
  _id: {
    _data: 'resume token...'
  },
  operationType: 'insert',  // insert, update, replace, delete
  clusterTime: Timestamp(1234567890, 1),
  ns: {
    db: 'myDB',
    coll: 'users'
  },
  documentKey: {
    _id: ObjectId('...')
  },
  fullDocument: {
    _id: ObjectId('...'),
    name: 'John Doe',
    email: 'john@example.com'
  },
  updateDescription: {
    updatedFields: { name: 'Jane Doe' },
    removedFields: ['tempField']
  }
}
```

## Filtering Change Streams

### Filter by Operation Type

```javascript
// Watch only inserts
const changeStream = collection.watch([
  { $match: { operationType: 'insert' } }
]);

// Watch inserts and updates
const changeStream = collection.watch([
  { $match: { operationType: { $in: ['insert', 'update'] } } }
]);

// Watch deletes
const changeStream = collection.watch([
  { $match: { operationType: 'delete' } }
]);
```

### Filter by Field Value

```javascript
// Watch changes to active users
const changeStream = collection.watch([
  {
    $match: {
      'fullDocument.status': 'active'
    }
  }
]);

// Watch specific field updates
const changeStream = collection.watch([
  {
    $match: {
      operationType: 'update',
      'updateDescription.updatedFields.email': { $exists: true }
    }
  }
]);

// Watch specific document
const changeStream = collection.watch([
  {
    $match: {
      'documentKey._id': ObjectId('...')
    }
  }
]);
```

### Complex Filters

```javascript
// Multiple conditions
const pipeline = [
  {
    $match: {
      $or: [
        { operationType: 'insert' },
        {
          operationType: 'update',
          'updateDescription.updatedFields.status': 'premium'
        }
      ]
    }
  }
];

const changeStream = collection.watch(pipeline);
```

## Full Document Lookup

```javascript
// Include full document for updates
const changeStream = collection.watch([], {
  fullDocument: 'updateLookup'
});

// For updates, fullDocument contains entire updated document
changeStream.on('change', (change) => {
  if (change.operationType === 'update') {
    console.log('Updated document:', change.fullDocument);
  }
});

// Options:
// - 'default': Only for insert and replace
// - 'updateLookup': Fetch full document for updates (additional read)
// - 'whenAvailable': Return if available, null otherwise
// - 'required': Error if not available
```

## Resume After Interruption

```javascript
let resumeToken = null;

function watchWithResume() {
  const changeStream = resumeToken
    ? collection.watch([], { resumeAfter: resumeToken })
    : collection.watch();

  changeStream.on('change', (change) => {
    // Save resume token
    resumeToken = change._id;

    // Process change
    console.log('Change:', change);
  });

  changeStream.on('error', (error) => {
    console.error('Error:', error);
    // Reconnect with resume token
    setTimeout(watchWithResume, 1000);
  });
}

watchWithResume();
```

## Watch Entire Database

```javascript
// Watch all collections in database
const db = client.db('myDB');
const changeStream = db.watch();

changeStream.on('change', (change) => {
  console.log(`Change in ${change.ns.coll}:`, change);
});
```

## Watch Entire Deployment

```javascript
// Watch all databases (requires admin)
const adminDb = client.db('admin');
const changeStream = adminDb.watch();

changeStream.on('change', (change) => {
  console.log(`Change in ${change.ns.db}.${change.ns.coll}:`, change);
});
```

## Real-World Examples

### 1. Real-Time Notifications

```javascript
const { MongoClient } = require('mongodb');
const WebSocket = require('ws');

// WebSocket server
const wss = new WebSocket.Server({ port: 8080 });

async function setupNotifications() {
  const client = new MongoClient(uri);
  await client.connect();

  const notifications = client.db('app').collection('notifications');

  // Watch for new notifications
  const changeStream = notifications.watch([
    { $match: { operationType: 'insert' } }
  ]);

  changeStream.on('change', (change) => {
    const notification = change.fullDocument;

    // Send to user's WebSocket connection
    wss.clients.forEach(client => {
      if (client.userId === notification.userId) {
        client.send(JSON.stringify(notification));
      }
    });
  });
}

setupNotifications();
```

### 2. Cache Invalidation

```javascript
const Redis = require('redis');
const redis = Redis.createClient();

async function setupCacheInvalidation() {
  const client = new MongoClient(uri);
  await client.connect();

  const products = client.db('ecommerce').collection('products');

  // Watch for product updates
  const changeStream = products.watch([
    {
      $match: {
        operationType: { $in: ['update', 'replace', 'delete'] }
      }
    }
  ]);

  changeStream.on('change', async (change) => {
    const productId = change.documentKey._id.toString();

    // Invalidate cache
    await redis.del(`product:${productId}`);

    console.log(`Cache invalidated for product ${productId}`);
  });
}

setupCacheInvalidation();
```

### 3. Data Synchronization

```javascript
async function syncToElasticsearch() {
  const client = new MongoClient(mongoUri);
  await client.connect();

  const { Client: ElasticsearchClient } = require('@elastic/elasticsearch');
  const esClient = new ElasticsearchClient({ node: esUrl });

  const products = client.db('ecommerce').collection('products');
  const changeStream = products.watch();

  changeStream.on('change', async (change) => {
    switch (change.operationType) {
      case 'insert':
      case 'update':
      case 'replace':
        // Index document
        await esClient.index({
          index: 'products',
          id: change.documentKey._id.toString(),
          document: change.fullDocument
        });
        break;

      case 'delete':
        // Delete from index
        await esClient.delete({
          index: 'products',
          id: change.documentKey._id.toString()
        });
        break;
    }
  });
}

syncToElasticsearch();
```

### 4. Audit Logging

```javascript
async function auditLogger() {
  const client = new MongoClient(uri);
  await client.connect();

  const db = client.db('myApp');
  const auditLog = db.collection('audit_log');

  // Watch all changes to users collection
  const changeStream = db.collection('users').watch();

  changeStream.on('change', async (change) => {
    const auditEntry = {
      timestamp: new Date(),
      operation: change.operationType,
      collection: change.ns.coll,
      documentId: change.documentKey._id,
      changes: change.updateDescription,
      user: change.fullDocument?.lastModifiedBy
    };

    await auditLog.insertOne(auditEntry);
    console.log('Audit entry created:', auditEntry);
  });
}

auditLogger();
```

### 5. Event-Driven Workflow

```javascript
async function orderWorkflow() {
  const client = new MongoClient(uri);
  await client.connect();

  const orders = client.db('ecommerce').collection('orders');

  // Watch for new orders
  const changeStream = orders.watch([
    {
      $match: {
        operationType: 'insert',
        'fullDocument.status': 'pending'
      }
    }
  ]);

  changeStream.on('change', async (change) => {
    const order = change.fullDocument;

    try {
      // 1. Process payment
      await processPayment(order);

      // 2. Update inventory
      await updateInventory(order.items);

      // 3. Send confirmation email
      await sendEmail(order.customerEmail, order);

      // 4. Update order status
      await orders.updateOne(
        { _id: order._id },
        { $set: { status: 'confirmed' } }
      );

    } catch (error) {
      await orders.updateOne(
        { _id: order._id },
        {
          $set: {
            status: 'failed',
            error: error.message
          }
        }
      );
    }
  });
}

orderWorkflow();
```

## Change Stream Options

```javascript
const options = {
  // Include full document for updates
  fullDocument: 'updateLookup',

  // Resume from token
  resumeAfter: resumeToken,

  // Start at specific time
  startAtOperationTime: Timestamp(1234567890, 1),

  // Start after specific token
  startAfter: resumeToken,

  // Maximum wait time
  maxAwaitTimeMS: 1000,

  // Batch size
  batchSize: 100,

  // Collation
  collation: { locale: 'en', strength: 2 }
};

const changeStream = collection.watch(pipeline, options);
```

## Handling Failures

```javascript
async function resilientChangeStream() {
  let resumeToken = null;
  let retryCount = 0;
  const MAX_RETRIES = 5;

  async function watch() {
    try {
      const client = new MongoClient(uri);
      await client.connect();

      const options = resumeToken
        ? { resumeAfter: resumeToken }
        : {};

      const changeStream = collection.watch([], options);

      changeStream.on('change', (change) => {
        resumeToken = change._id;
        retryCount = 0;  // Reset on successful change

        processChange(change);
      });

      changeStream.on('error', async (error) => {
        console.error('Change stream error:', error);

        if (retryCount < MAX_RETRIES) {
          retryCount++;
          const delay = Math.min(1000 * Math.pow(2, retryCount), 30000);
          console.log(`Retrying in ${delay}ms...`);

          await changeStream.close();
          await client.close();

          setTimeout(watch, delay);
        } else {
          console.error('Max retries exceeded');
          // Alert ops team
        }
      });

      changeStream.on('close', () => {
        console.log('Change stream closed');
      });

    } catch (error) {
      console.error('Failed to start change stream:', error);
      setTimeout(watch, 5000);
    }
  }

  watch();
}

resilientChangeStream();
```

## Performance Considerations

```javascript
// 1. Use appropriate filters to reduce traffic
const changeStream = collection.watch([
  {
    $match: {
      operationType: 'insert',
      'fullDocument.priority': 'high'
    }
  }
]);

// 2. Project only needed fields
const changeStream = collection.watch([
  {
    $project: {
      _id: 1,
      operationType: 1,
      'fullDocument._id': 1,
      'fullDocument.status': 1
    }
  }
]);

// 3. Batch processing
const changes = [];
const BATCH_SIZE = 100;

changeStream.on('change', async (change) => {
  changes.push(change);

  if (changes.length >= BATCH_SIZE) {
    await processBatch(changes);
    changes.length = 0;
  }
});

// 4. Don't use fullDocument: 'updateLookup' unless necessary
// It performs additional read operation
```

## Change Streams with Aggregation

```javascript
// Transform change events
const pipeline = [
  {
    $match: {
      operationType: 'update',
      'updateDescription.updatedFields.status': { $exists: true }
    }
  },
  {
    $project: {
      _id: 1,
      orderId: '$documentKey._id',
      newStatus: '$updateDescription.updatedFields.status',
      timestamp: '$clusterTime'
    }
  }
];

const changeStream = orders.watch(pipeline);

changeStream.on('change', (change) => {
  // Simplified change event
  console.log(`Order ${change.orderId} status: ${change.newStatus}`);
});
```

## Testing Change Streams

```javascript
const { MongoClient } = require('mongodb');
const assert = require('assert');

describe('Change Streams', () => {
  let client, collection, changeStream;

  before(async () => {
    client = new MongoClient(uri);
    await client.connect();
    collection = client.db('test').collection('changes');
  });

  after(async () => {
    if (changeStream) await changeStream.close();
    await client.close();
  });

  it('should detect insert', (done) => {
    changeStream = collection.watch([
      { $match: { operationType: 'insert' } }
    ]);

    changeStream.on('change', (change) => {
      assert.strictEqual(change.operationType, 'insert');
      assert.strictEqual(change.fullDocument.name, 'Test');
      done();
    });

    // Trigger change
    setTimeout(() => {
      collection.insertOne({ name: 'Test' });
    }, 100);
  });
});
```

## Best Practices

1. **Always handle errors**: Connection failures, network issues
2. **Implement resume logic**: Save resume tokens
3. **Filter early**: Use aggregation pipeline to reduce traffic
4. **Monitor change streams**: Track lag, errors
5. **Graceful shutdown**: Close change streams properly
6. **Idempotent processing**: Handle duplicate events
7. **Batch when possible**: Reduce processing overhead
8. **Test failure scenarios**: Network issues, database failover
9. **Set appropriate timeouts**: maxAwaitTimeMS
10. **Document event handling**: What each change triggers

## Limitations

- Requires replica set or sharded cluster
- Cannot watch system collections
- Events may arrive out of order in sharded clusters
- Resume tokens expire after oplog window
- fullDocument: 'updateLookup' requires additional read
- Can't use with capped collections
- Maximum 1000 open change streams per deployment
