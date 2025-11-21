# Create Operations in MongoDB

## Insert One Document

### mongosh

```javascript
// Insert a single document
db.users.insertOne({
  name: "John Doe",
  email: "john@example.com",
  age: 30,
  created: new Date()
});

// Response
{
  acknowledged: true,
  insertedId: ObjectId("507f1f77bcf86cd799439011")
}
```

### Node.js

```javascript
const result = await collection.insertOne({
  name: "John Doe",
  email: "john@example.com",
  age: 30,
  created: new Date()
});

console.log(`Inserted document with _id: ${result.insertedId}`);
```

### Python

```python
result = collection.insert_one({
    "name": "John Doe",
    "email": "john@example.com",
    "age": 30,
    "created": datetime.datetime.now()
})

print(f"Inserted document with _id: {result.inserted_id}")
```

## Insert Multiple Documents

### mongosh

```javascript
db.users.insertMany([
  {
    name: "Alice Smith",
    email: "alice@example.com",
    age: 25
  },
  {
    name: "Bob Johnson",
    email: "bob@example.com",
    age: 35
  },
  {
    name: "Carol White",
    email: "carol@example.com",
    age: 28
  }
]);

// Response
{
  acknowledged: true,
  insertedIds: {
    '0': ObjectId("507f1f77bcf86cd799439012"),
    '1': ObjectId("507f1f77bcf86cd799439013"),
    '2': ObjectId("507f1f77bcf86cd799439014")
  }
}
```

### Node.js

```javascript
const docs = [
  { name: "Alice Smith", email: "alice@example.com", age: 25 },
  { name: "Bob Johnson", email: "bob@example.com", age: 35 },
  { name: "Carol White", email: "carol@example.com", age: 28 }
];

const result = await collection.insertMany(docs);
console.log(`${result.insertedCount} documents inserted`);
```

### Python

```python
docs = [
    {"name": "Alice Smith", "email": "alice@example.com", "age": 25},
    {"name": "Bob Johnson", "email": "bob@example.com", "age": 35},
    {"name": "Carol White", "email": "carol@example.com", "age": 28}
]

result = collection.insert_many(docs)
print(f"{len(result.inserted_ids)} documents inserted")
```

## Insert with Specific _id

```javascript
db.products.insertOne({
  _id: "PROD-001",
  name: "Laptop",
  price: 999.99,
  category: "Electronics"
});
```

## Ordered vs Unordered Inserts

### Ordered Insert (default)

```javascript
// Stops on first error
db.users.insertMany([
  { _id: 1, name: "User 1" },
  { _id: 2, name: "User 2" },
  { _id: 2, name: "User 3" },  // Duplicate _id - will fail
  { _id: 3, name: "User 4" }   // Won't be inserted
], { ordered: true });
```

### Unordered Insert

```javascript
// Continues despite errors
db.users.insertMany([
  { _id: 1, name: "User 1" },
  { _id: 2, name: "User 2" },
  { _id: 2, name: "User 3" },  // Will fail
  { _id: 3, name: "User 4" }   // Will still be inserted
], { ordered: false });
```

## Insert with Validation

```javascript
// Create collection with validation rules
db.createCollection("users", {
  validator: {
    $jsonSchema: {
      bsonType: "object",
      required: ["name", "email"],
      properties: {
        name: {
          bsonType: "string",
          description: "must be a string and is required"
        },
        email: {
          bsonType: "string",
          pattern: "^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\\.[a-zA-Z]{2,}$",
          description: "must be a valid email and is required"
        },
        age: {
          bsonType: "int",
          minimum: 0,
          maximum: 150,
          description: "must be an integer between 0 and 150"
        }
      }
    }
  }
});

// Valid insert
db.users.insertOne({
  name: "John Doe",
  email: "john@example.com",
  age: 30
});

// Invalid insert - will fail
db.users.insertOne({
  name: "Jane Doe"
  // Missing required email field
});
```

## Bulk Write Operations

```javascript
db.users.bulkWrite([
  {
    insertOne: {
      document: {
        name: "User 1",
        email: "user1@example.com"
      }
    }
  },
  {
    insertOne: {
      document: {
        name: "User 2",
        email: "user2@example.com"
      }
    }
  },
  {
    updateOne: {
      filter: { name: "User 1" },
      update: { $set: { status: "active" } }
    }
  }
]);
```

## Insert with Write Concern

```javascript
// Require acknowledgment from majority of replica set members
db.users.insertOne(
  {
    name: "John Doe",
    email: "john@example.com"
  },
  {
    writeConcern: {
      w: "majority",
      wtimeout: 5000
    }
  }
);
```

## Common Patterns

### Insert with Auto-generated Fields

```javascript
db.posts.insertOne({
  title: "My First Post",
  content: "This is the content",
  author: "John Doe",
  createdAt: new Date(),
  updatedAt: new Date(),
  views: 0,
  tags: ["mongodb", "database"],
  metadata: {
    featured: false,
    published: true
  }
});
```

### Insert Nested Documents

```javascript
db.orders.insertOne({
  orderNumber: "ORD-001",
  customer: {
    name: "John Doe",
    email: "john@example.com",
    address: {
      street: "123 Main St",
      city: "New York",
      state: "NY",
      zip: "10001"
    }
  },
  items: [
    {
      productId: "PROD-001",
      name: "Laptop",
      quantity: 1,
      price: 999.99
    },
    {
      productId: "PROD-002",
      name: "Mouse",
      quantity: 2,
      price: 29.99
    }
  ],
  total: 1059.97,
  status: "pending",
  createdAt: new Date()
});
```

## Error Handling

### Node.js

```javascript
try {
  const result = await collection.insertOne({
    name: "John Doe",
    email: "john@example.com"
  });
  console.log("Document inserted:", result.insertedId);
} catch (error) {
  if (error.code === 11000) {
    console.error("Duplicate key error");
  } else {
    console.error("Insert failed:", error);
  }
}
```

### Python

```python
from pymongo.errors import DuplicateKeyError

try:
    result = collection.insert_one({
        "name": "John Doe",
        "email": "john@example.com"
    })
    print(f"Document inserted: {result.inserted_id}")
except DuplicateKeyError:
    print("Duplicate key error")
except Exception as e:
    print(f"Insert failed: {e}")
```
