# Multi-Document Transactions in MongoDB

## What are Transactions?

Transactions allow you to execute multiple operations atomically - either all succeed or all fail. Available in MongoDB 4.0+ for replica sets and 4.2+ for sharded clusters.

## ACID Properties

- **Atomicity**: All operations succeed or all fail
- **Consistency**: Data remains valid
- **Isolation**: Transactions don't interfere with each other
- **Durability**: Committed changes persist

## Basic Transaction Example

### Node.js

```javascript
const { MongoClient } = require('mongodb');

async function transferMoney(fromAccount, toAccount, amount) {
  const client = new MongoClient('mongodb://localhost:27017');
  await client.connect();

  const session = client.startSession();

  try {
    // Start transaction
    session.startTransaction({
      readConcern: { level: 'snapshot' },
      writeConcern: { w: 'majority' },
      readPreference: 'primary'
    });

    const accounts = client.db('banking').collection('accounts');

    // Debit from account
    await accounts.updateOne(
      { _id: fromAccount },
      { $inc: { balance: -amount } },
      { session }
    );

    // Credit to account
    await accounts.updateOne(
      { _id: toAccount },
      { $inc: { balance: amount } },
      { session }
    );

    // Commit transaction
    await session.commitTransaction();
    console.log('Transfer successful');

  } catch (error) {
    // Abort transaction on error
    await session.abortTransaction();
    console.error('Transfer failed:', error);
    throw error;

  } finally {
    await session.endSession();
    await client.close();
  }
}

// Usage
transferMoney('account1', 'account2', 100);
```

### Python

```python
from pymongo import MongoClient

def transfer_money(from_account, to_account, amount):
    client = MongoClient('mongodb://localhost:27017')

    with client.start_session() as session:
        with session.start_transaction():
            accounts = client.banking.accounts

            # Debit
            accounts.update_one(
                {'_id': from_account},
                {'$inc': {'balance': -amount}},
                session=session
            )

            # Credit
            accounts.update_one(
                {'_id': to_account},
                {'$inc': {'balance': amount}},
                session=session
            )

            # Transaction commits automatically if no exception

# Usage
transfer_money('account1', 'account2', 100)
```

### mongosh

```javascript
// Start session
const session = db.getMongo().startSession();

// Start transaction
session.startTransaction({
  readConcern: { level: 'snapshot' },
  writeConcern: { w: 'majority' }
});

try {
  const accounts = session.getDatabase('banking').getCollection('accounts');

  // Debit
  accounts.updateOne(
    { _id: 'account1' },
    { $inc: { balance: -100 } }
  );

  // Credit
  accounts.updateOne(
    { _id: 'account2' },
    { $inc: { balance: 100 } }
  );

  // Commit
  session.commitTransaction();
  print('Transfer successful');

} catch (error) {
  session.abortTransaction();
  print('Transfer failed:', error);

} finally {
  session.endSession();
}
```

## Transaction Options

### Read Concern

```javascript
// snapshot: Reads from snapshot of committed data
// local: Reads latest data (default)
// majority: Reads data acknowledged by majority

session.startTransaction({
  readConcern: { level: 'snapshot' }
});
```

### Write Concern

```javascript
// w: 'majority' - wait for majority acknowledgment
// w: 1 - wait for primary acknowledgment
// j: true - wait for journal write

session.startTransaction({
  writeConcern: { w: 'majority', j: true, wtimeout: 5000 }
});
```

### Read Preference

```javascript
// primary: Read from primary (required for transactions)
// Transaction must use primary read preference

session.startTransaction({
  readPreference: 'primary'
});
```

## Advanced Transaction Patterns

### Retry Logic

```javascript
async function withRetry(operation, maxRetries = 3) {
  for (let i = 0; i < maxRetries; i++) {
    try {
      return await operation();
    } catch (error) {
      // Retry on transient errors
      if (error.hasErrorLabel('TransientTransactionError')) {
        if (i === maxRetries - 1) throw error;
        console.log(`Retry attempt ${i + 1}`);
        await new Promise(resolve => setTimeout(resolve, 1000 * (i + 1)));
      } else {
        throw error;
      }
    }
  }
}

// Usage
await withRetry(async () => {
  await transferMoney('account1', 'account2', 100);
});
```

### Commit with Retry

```javascript
async function commitWithRetry(session) {
  while (true) {
    try {
      await session.commitTransaction();
      console.log('Transaction committed');
      break;
    } catch (error) {
      if (error.hasErrorLabel('UnknownTransactionCommitResult')) {
        console.log('Retrying commit');
        continue;
      } else {
        throw error;
      }
    }
  }
}
```

### Complex Multi-Collection Transaction

```javascript
async function createOrder(userId, items) {
  const client = new MongoClient(uri);
  await client.connect();

  const session = client.startSession();

  try {
    session.startTransaction();

    const db = client.db('ecommerce');
    const orders = db.collection('orders');
    const inventory = db.collection('inventory');
    const users = db.collection('users');

    // 1. Create order
    const order = {
      userId,
      items,
      total: items.reduce((sum, item) => sum + item.price * item.qty, 0),
      status: 'pending',
      createdAt: new Date()
    };

    const orderResult = await orders.insertOne(order, { session });

    // 2. Update inventory
    for (const item of items) {
      const result = await inventory.updateOne(
        {
          _id: item.productId,
          quantity: { $gte: item.qty }
        },
        {
          $inc: { quantity: -item.qty }
        },
        { session }
      );

      if (result.modifiedCount === 0) {
        throw new Error(`Insufficient inventory for ${item.productId}`);
      }
    }

    // 3. Update user's order history
    await users.updateOne(
      { _id: userId },
      {
        $push: {
          orderHistory: {
            orderId: orderResult.insertedId,
            date: new Date(),
            total: order.total
          }
        },
        $inc: { totalOrders: 1 }
      },
      { session }
    );

    await session.commitTransaction();
    return orderResult.insertedId;

  } catch (error) {
    await session.abortTransaction();
    throw error;

  } finally {
    await session.endSession();
    await client.close();
  }
}
```

## Transaction Best Practices

### 1. Keep Transactions Short

```javascript
// Good: Quick operations
session.startTransaction();
await collection.updateOne({ _id: 1 }, { $set: { status: 'active' } }, { session });
await session.commitTransaction();

// Bad: Long-running operations
session.startTransaction();
await processMillionsOfRecords();  // Takes minutes
await session.commitTransaction();  // Likely to fail
```

### 2. Limit Document Size

```javascript
// Transaction limited to 16MB of data
// Split large operations into smaller transactions

async function bulkUpdate(docs) {
  const BATCH_SIZE = 100;

  for (let i = 0; i < docs.length; i += BATCH_SIZE) {
    const batch = docs.slice(i, i + BATCH_SIZE);

    const session = client.startSession();
    session.startTransaction();

    try {
      for (const doc of batch) {
        await collection.updateOne({ _id: doc._id }, { $set: doc }, { session });
      }
      await session.commitTransaction();
    } catch (error) {
      await session.abortTransaction();
      throw error;
    } finally {
      await session.endSession();
    }
  }
}
```

### 3. Use Indexes

```javascript
// Ensure operations use indexes to avoid lock contention
db.accounts.createIndex({ accountId: 1 });
db.orders.createIndex({ userId: 1, orderDate: -1 });

// Operations in transaction use these indexes
```

### 4. Error Handling

```javascript
async function robustTransaction(operations) {
  const session = client.startSession();

  const transactionOptions = {
    readConcern: { level: 'snapshot' },
    writeConcern: { w: 'majority' },
    maxCommitTimeMS: 30000  // 30 seconds max
  };

  try {
    await session.withTransaction(async () => {
      await operations(session);
    }, transactionOptions);

    console.log('Transaction successful');

  } catch (error) {
    if (error.hasErrorLabel('TransientTransactionError')) {
      console.log('Transient error, safe to retry');
    } else if (error.hasErrorLabel('UnknownTransactionCommitResult')) {
      console.log('Commit result unknown, check data');
    } else {
      console.error('Transaction failed:', error);
    }
    throw error;

  } finally {
    await session.endSession();
  }
}
```

## Transaction Guarantees

### Snapshot Isolation

```javascript
// Transaction sees consistent snapshot of data
session.startTransaction({
  readConcern: { level: 'snapshot' }
});

// Read 1: balance = 100
const balance1 = await accounts.findOne({ _id: 'account1' }, { session });

// Another transaction updates balance to 200 (outside this transaction)

// Read 2: still sees balance = 100 (snapshot isolation)
const balance2 = await accounts.findOne({ _id: 'account1' }, { session });

await session.commitTransaction();
```

### Write Conflicts

```javascript
// Two transactions updating same document
// First commit wins, second aborts with WriteConflict error

// Transaction 1
session1.startTransaction();
await accounts.updateOne({ _id: 'account1' }, { $inc: { balance: 100 } }, { session: session1 });
await session1.commitTransaction();  // Success

// Transaction 2 (started before T1 committed)
session2.startTransaction();
await accounts.updateOne({ _id: 'account1' }, { $inc: { balance: 200 } }, { session: session2 });
await session2.commitTransaction();  // Fails with WriteConflict

// Handle by retrying transaction 2
```

## Transactions vs WriteConcern

```javascript
// Without transaction
await collection.updateOne(
  { _id: 1 },
  { $set: { status: 'active' } },
  { writeConcern: { w: 'majority' } }
);
// Single operation atomic

// With transaction
session.startTransaction({ writeConcern: { w: 'majority' } });
await collection.updateOne({ _id: 1 }, { $set: { status: 'active' } }, { session });
await collection.updateOne({ _id: 2 }, { $set: { status: 'active' } }, { session });
await session.commitTransaction();
// Multiple operations atomic together
```

## Monitoring Transactions

```javascript
// Current transactions
db.currentOp({
  active: true,
  'transaction': { $exists: true }
});

// Transaction stats
db.serverStatus().transactions;

{
  currentActive: 2,
  currentInactive: 0,
  currentOpen: 2,
  totalAborted: 5,
  totalCommitted: 100,
  totalStarted: 105
}
```

## Limitations

```javascript
// 1. Maximum transaction time: 60 seconds (configurable)
db.adminCommand({
  setParameter: 1,
  transactionLifetimeLimitSeconds: 60
});

// 2. Maximum operations: limited by 16MB oplog entry
// 3. Cannot write to capped collections
// 4. Cannot read/write config, admin, or local databases
// 5. DDL operations (createCollection, dropCollection) allowed but with limitations
```

## When to Use Transactions

### Use Transactions When:
- Multiple documents must be updated together
- Cross-collection consistency required
- Banking/financial operations
- Inventory management
- Order processing
- Complex state machines

### Avoid Transactions When:
- Single document operations (already atomic)
- Performance is critical (transactions add overhead)
- Long-running operations
- Batch processing (use bulk operations instead)
- Can use alternative design (embedded documents)

## Alternative Patterns

### Two-Phase Commit Pattern

```javascript
// Manual two-phase commit for older MongoDB versions
// or when transactions aren't available

// Phase 1: Prepare
await orders.updateOne(
  { _id: orderId },
  { $set: { state: 'pending' } }
);

await inventory.updateMany(
  { _id: { $in: productIds } },
  { $set: { pendingOrder: orderId } }
);

// Phase 2: Commit or Rollback
try {
  // Business logic
  await orders.updateOne(
    { _id: orderId },
    { $set: { state: 'committed' } }
  );

  await inventory.updateMany(
    { pendingOrder: orderId },
    {
      $unset: { pendingOrder: '' },
      $inc: { quantity: -1 }
    }
  );
} catch (error) {
  // Rollback
  await orders.updateOne(
    { _id: orderId },
    { $set: { state: 'cancelled' } }
  );

  await inventory.updateMany(
    { pendingOrder: orderId },
    { $unset: { pendingOrder: '' } }
  );
}
```

## Real-World Example: E-Commerce Checkout

```javascript
async function checkout(userId, cartItems) {
  const session = client.startSession();

  const transactionOptions = {
    readConcern: { level: 'snapshot' },
    writeConcern: { w: 'majority' },
    readPreference: 'primary'
  };

  try {
    await session.withTransaction(async () => {
      const db = client.db('ecommerce');

      // 1. Verify and reserve inventory
      for (const item of cartItems) {
        const product = await db.collection('products').findOneAndUpdate(
          {
            _id: item.productId,
            stock: { $gte: item.quantity }
          },
          {
            $inc: { stock: -item.quantity }
          },
          {
            session,
            returnDocument: 'after'
          }
        );

        if (!product.value) {
          throw new Error(`Insufficient stock for ${item.productId}`);
        }
      }

      // 2. Create order
      const order = {
        userId,
        items: cartItems,
        total: cartItems.reduce((sum, item) => sum + item.price * item.quantity, 0),
        status: 'confirmed',
        createdAt: new Date()
      };

      const result = await db.collection('orders').insertOne(order, { session });

      // 3. Clear user's cart
      await db.collection('users').updateOne(
        { _id: userId },
        {
          $set: { cart: [] },
          $push: { orders: result.insertedId }
        },
        { session }
      );

      // 4. Update analytics
      await db.collection('analytics').updateOne(
        { type: 'daily_sales', date: new Date().toISOString().split('T')[0] },
        {
          $inc: {
            totalOrders: 1,
            totalRevenue: order.total
          }
        },
        { session, upsert: true }
      );

      return result.insertedId;

    }, transactionOptions);

    console.log('Checkout successful');

  } catch (error) {
    console.error('Checkout failed:', error);
    throw error;
  } finally {
    await session.endSession();
  }
}
```
