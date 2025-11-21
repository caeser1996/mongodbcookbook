# Delete Operations in MongoDB

## Delete One Document

### mongosh

```javascript
// Delete first matching document
db.users.deleteOne({ name: "John Doe" });

// Response
{
  acknowledged: true,
  deletedCount: 1
}

// Delete by _id
db.users.deleteOne({ _id: ObjectId("507f1f77bcf86cd799439011") });
```

### Node.js

```javascript
const result = await collection.deleteOne({ name: "John Doe" });
console.log(`Deleted ${result.deletedCount} document(s)`);
```

### Python

```python
result = collection.delete_one({"name": "John Doe"})
print(f"Deleted {result.deleted_count} document(s)")
```

## Delete Multiple Documents

### mongosh

```javascript
// Delete all matching documents
db.users.deleteMany({ status: "inactive" });

// Delete with condition
db.users.deleteMany({ age: { $lt: 18 } });

// Delete all documents in collection
db.users.deleteMany({});
```

### Node.js

```javascript
// Delete multiple
const result = await collection.deleteMany({ status: "inactive" });
console.log(`Deleted ${result.deletedCount} document(s)`);

// Delete with multiple conditions
const result = await collection.deleteMany({
  status: "inactive",
  lastLogin: { $lt: new Date("2023-01-01") }
});
```

### Python

```python
# Delete multiple
result = collection.delete_many({"status": "inactive"})
print(f"Deleted {result.deleted_count} document(s)")

# Delete with conditions
result = collection.delete_many({
    "status": "inactive",
    "lastLogin": {"$lt": datetime(2023, 1, 1)}
})
```

## Delete with Filters

### Comparison Operators

```javascript
// Delete documents where age is greater than 65
db.users.deleteMany({ age: { $gt: 65 } });

// Delete documents where status is in array
db.users.deleteMany({ status: { $in: ["deleted", "banned"] } });

// Delete documents where field doesn't exist
db.users.deleteMany({ email: { $exists: false } });
```

### Date-based Deletion

```javascript
// Delete old records
const thirtyDaysAgo = new Date();
thirtyDaysAgo.setDate(thirtyDaysAgo.getDate() - 30);

db.logs.deleteMany({
  createdAt: { $lt: thirtyDaysAgo }
});

// Delete by date range
db.events.deleteMany({
  eventDate: {
    $gte: new Date("2023-01-01"),
    $lt: new Date("2023-02-01")
  }
});
```

### Array-based Deletion

```javascript
// Delete if array is empty
db.users.deleteMany({ tags: { $size: 0 } });

// Delete if array contains value
db.products.deleteMany({ tags: "discontinued" });

// Delete if array has all values
db.products.deleteMany({
  tags: { $all: ["obsolete", "discontinued"] }
});
```

## Find and Delete

### findOneAndDelete

```javascript
// Delete and return the document
const deletedDoc = db.users.findOneAndDelete(
  { status: "inactive" }
);

// With sort (delete oldest inactive user)
const deletedDoc = db.users.findOneAndDelete(
  { status: "inactive" },
  { sort: { createdAt: 1 } }
);

// With projection
const deletedDoc = db.users.findOneAndDelete(
  { status: "inactive" },
  { projection: { name: 1, email: 1 } }
);
```

### Node.js

```javascript
const deletedDoc = await collection.findOneAndDelete(
  { status: "inactive" },
  { sort: { createdAt: 1 } }
);

if (deletedDoc.value) {
  console.log("Deleted document:", deletedDoc.value);
} else {
  console.log("No document found to delete");
}
```

### Python

```python
deleted_doc = collection.find_one_and_delete(
    {"status": "inactive"},
    sort=[("createdAt", 1)]
)

if deleted_doc:
    print(f"Deleted document: {deleted_doc}")
else:
    print("No document found to delete")
```

## Bulk Delete Operations

```javascript
db.users.bulkWrite([
  {
    deleteOne: {
      filter: { _id: 1 }
    }
  },
  {
    deleteMany: {
      filter: { status: "inactive" }
    }
  }
]);
```

## Drop Collection

```javascript
// Drop entire collection
db.users.drop();

// Drop if exists
if (db.getCollectionNames().includes('tempCollection')) {
  db.tempCollection.drop();
}
```

## Soft Delete Pattern

### Add Deleted Flag

```javascript
// Instead of deleting, mark as deleted
db.users.updateOne(
  { _id: 1 },
  {
    $set: {
      deleted: true,
      deletedAt: new Date()
    }
  }
);

// Query only active documents
db.users.find({ deleted: { $ne: true } });

// Or use null for non-deleted
db.users.updateOne(
  { _id: 1 },
  {
    $set: {
      deletedAt: new Date()
    }
  }
);

db.users.find({ deletedAt: null });
```

### Archive Instead of Delete

```javascript
// Move to archive collection
const docToArchive = db.users.findOne({ _id: 1 });

db.archivedUsers.insertOne({
  ...docToArchive,
  archivedAt: new Date()
});

db.users.deleteOne({ _id: 1 });
```

## Conditional Delete

```javascript
// Delete only if condition is met
db.users.deleteMany({
  $and: [
    { status: "inactive" },
    { lastLogin: { $lt: new Date("2023-01-01") } },
    { emailVerified: false }
  ]
});

// Delete with OR condition
db.users.deleteMany({
  $or: [
    { status: "banned" },
    { emailBounced: true }
  ]
});
```

## Delete with Write Concern

```javascript
// Require acknowledgment from majority
db.users.deleteMany(
  { status: "inactive" },
  { writeConcern: { w: "majority", wtimeout: 5000 } }
);
```

## Cascading Deletes

```javascript
// Delete user and all related documents
const userId = ObjectId("507f1f77bcf86cd799439011");

// Delete user
db.users.deleteOne({ _id: userId });

// Delete related documents
db.posts.deleteMany({ authorId: userId });
db.comments.deleteMany({ userId: userId });
db.likes.deleteMany({ userId: userId });
```

### Using Transactions for Cascading Deletes

```javascript
const session = db.getMongo().startSession();

try {
  session.startTransaction();

  const userId = ObjectId("507f1f77bcf86cd799439011");

  db.users.deleteOne({ _id: userId }, { session });
  db.posts.deleteMany({ authorId: userId }, { session });
  db.comments.deleteMany({ userId: userId }, { session });

  session.commitTransaction();
  console.log("User and related data deleted successfully");
} catch (error) {
  session.abortTransaction();
  console.error("Delete failed:", error);
} finally {
  session.endSession();
}
```

## TTL (Time To Live) Indexes

```javascript
// Create TTL index to auto-delete documents
db.sessions.createIndex(
  { createdAt: 1 },
  { expireAfterSeconds: 3600 }  // Delete after 1 hour
);

// Insert document - will be auto-deleted after 1 hour
db.sessions.insertOne({
  sessionId: "abc123",
  userId: 1,
  createdAt: new Date()
});

// Delete logs older than 30 days
db.logs.createIndex(
  { timestamp: 1 },
  { expireAfterSeconds: 2592000 }  // 30 days
);
```

## Common Delete Patterns

### Delete Duplicates

```javascript
// Find and delete duplicate emails
db.users.aggregate([
  {
    $group: {
      _id: "$email",
      uniqueIds: { $addToSet: "$_id" },
      count: { $sum: 1 }
    }
  },
  {
    $match: { count: { $gt: 1 } }
  }
]).forEach(function(doc) {
  doc.uniqueIds.shift();  // Keep first one
  db.users.deleteMany({ _id: { $in: doc.uniqueIds } });
});
```

### Delete Old Backups

```javascript
// Keep only last 5 backups
db.backups.find()
  .sort({ createdAt: -1 })
  .skip(5)
  .forEach(function(doc) {
    db.backups.deleteOne({ _id: doc._id });
  });
```

### Batch Delete with Limit

```javascript
// Delete in batches to avoid performance issues
let deletedCount = 0;
const batchSize = 1000;

do {
  const result = db.oldLogs.deleteMany(
    { createdAt: { $lt: new Date("2023-01-01") } },
    { limit: batchSize }
  );
  deletedCount = result.deletedCount;
  print(`Deleted ${deletedCount} documents`);
} while (deletedCount === batchSize);
```

## Error Handling

### Node.js

```javascript
try {
  const result = await collection.deleteMany({ status: "inactive" });

  if (result.deletedCount === 0) {
    console.log("No documents matched the filter");
  } else {
    console.log(`Successfully deleted ${result.deletedCount} document(s)`);
  }
} catch (error) {
  console.error("Delete operation failed:", error);
}
```

### Python

```python
try:
    result = collection.delete_many({"status": "inactive"})

    if result.deleted_count == 0:
        print("No documents matched the filter")
    else:
        print(f"Successfully deleted {result.deleted_count} document(s)")
except Exception as e:
    print(f"Delete operation failed: {e}")
```

## Safety Tips

1. **Always test with find() first**
```javascript
// Test the filter first
db.users.find({ status: "inactive" }).count();

// Then delete
db.users.deleteMany({ status: "inactive" });
```

2. **Use transactions for critical deletes**
3. **Implement soft deletes for important data**
4. **Take backups before bulk deletes**
5. **Use write concerns for important operations**
6. **Consider archiving instead of deleting**
