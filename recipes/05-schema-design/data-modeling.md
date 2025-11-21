# MongoDB Schema Design and Data Modeling

## Schema Design Principles

MongoDB is schema-flexible, but that doesn't mean schema-less. Good schema design is crucial for performance and maintainability.

## Key Concepts

### Document Model
Documents are stored in BSON (Binary JSON) format.

```javascript
{
  _id: ObjectId("..."),
  name: "John Doe",
  email: "john@example.com",
  address: {
    street: "123 Main St",
    city: "New York",
    state: "NY"
  },
  hobbies: ["reading", "cycling"],
  createdAt: ISODate("2024-01-01")
}
```

### Embedded vs Referenced

#### Embedding (Denormalization)

```javascript
// Embed related data in same document
{
  _id: 1,
  name: "John Doe",
  email: "john@example.com",
  orders: [
    {
      orderId: 101,
      product: "Laptop",
      price: 999.99,
      orderDate: ISODate("2024-01-01")
    },
    {
      orderId: 102,
      product: "Mouse",
      price: 29.99,
      orderDate: ISODate("2024-01-05")
    }
  ]
}
```

**Pros:**
- Single query to retrieve all data
- Better read performance
- Atomic updates

**Cons:**
- Document size limits (16MB)
- Data duplication
- Complex updates

#### Referencing (Normalization)

```javascript
// User document
{
  _id: 1,
  name: "John Doe",
  email: "john@example.com"
}

// Orders collection (separate)
{
  _id: 101,
  userId: 1,  // Reference to user
  product: "Laptop",
  price: 999.99,
  orderDate: ISODate("2024-01-01")
}
```

**Pros:**
- No duplication
- Smaller documents
- Easy to update

**Cons:**
- Multiple queries or $lookup
- More complex application code

## Decision Matrix

### Use Embedding When:
- One-to-few relationships
- Data doesn't change often
- Need atomic updates
- Frequently accessed together
- Read performance is critical

### Use Referencing When:
- One-to-many or many-to-many
- Data changes frequently
- Document approaching 16MB limit
- Different access patterns
- Need to query subset independently

## Relationship Patterns

### One-to-One

#### Embedded Approach

```javascript
// User with profile
{
  _id: 1,
  username: "johndoe",
  email: "john@example.com",
  profile: {
    firstName: "John",
    lastName: "Doe",
    bio: "Software developer",
    avatar: "https://..."
  }
}
```

#### Referenced Approach

```javascript
// When profile is large or accessed separately
// User
{
  _id: 1,
  username: "johndoe",
  email: "john@example.com",
  profileId: ObjectId("...")
}

// Profile (separate collection)
{
  _id: ObjectId("..."),
  userId: 1,
  firstName: "John",
  lastName: "Doe",
  bio: "Long biography...",
  // ... more fields
}
```

### One-to-Few

```javascript
// Embed small array
{
  _id: 1,
  name: "John Doe",
  addresses: [
    {
      type: "home",
      street: "123 Main St",
      city: "New York"
    },
    {
      type: "work",
      street: "456 Office Blvd",
      city: "Boston"
    }
  ]
}
```

### One-to-Many

#### Embed References in Parent

```javascript
// Product with reviews
{
  _id: "PROD-001",
  name: "Laptop",
  reviewIds: [
    ObjectId("rev1"),
    ObjectId("rev2"),
    ObjectId("rev3")
  ]
}

// Reviews collection
{
  _id: ObjectId("rev1"),
  productId: "PROD-001",
  rating: 5,
  comment: "Great product!"
}
```

#### Reference Parent from Children

```javascript
// Blog post
{
  _id: ObjectId("post1"),
  title: "My First Post",
  content: "..."
}

// Comments reference post
{
  _id: ObjectId("comment1"),
  postId: ObjectId("post1"),
  author: "Jane",
  text: "Nice post!"
}
```

### One-to-Squillions

```javascript
// When there are too many to embed
// Host document (logs from millions of servers)
{
  _id: "host-001",
  name: "webserver-1",
  ipAddress: "192.168.1.1"
}

// Logs reference host
{
  _id: ObjectId("..."),
  hostId: "host-001",
  timestamp: ISODate("2024-01-01T10:00:00Z"),
  level: "ERROR",
  message: "Connection timeout"
}

// Index on hostId for efficient queries
db.logs.createIndex({ hostId: 1, timestamp: -1 });
```

### Many-to-Many

```javascript
// Students and courses
// Option 1: Embed array of references
{
  _id: 1,
  name: "John Doe",
  courseIds: [101, 102, 103]
}

{
  _id: 101,
  title: "Mathematics",
  studentIds: [1, 2, 3]
}

// Option 2: Junction collection
{
  _id: ObjectId("..."),
  studentId: 1,
  courseId: 101,
  enrollmentDate: ISODate("2024-01-01"),
  grade: "A"
}
```

## Design Patterns

### Extended Reference Pattern

```javascript
// Duplicate frequently accessed fields
{
  _id: 1,
  orderId: "ORD-001",
  customerId: 123,
  // Duplicate customer info for quick access
  customerName: "John Doe",
  customerEmail: "john@example.com",
  items: [...],
  total: 1099.97
}
```

### Subset Pattern

```javascript
// Store only most recent/relevant subset
{
  _id: "PROD-001",
  name: "Laptop",
  // Only 5 most recent reviews embedded
  recentReviews: [
    { rating: 5, comment: "Great!", date: ISODate("2024-01-10") },
    { rating: 4, comment: "Good", date: ISODate("2024-01-09") },
    { rating: 5, comment: "Excellent", date: ISODate("2024-01-08") }
  ],
  totalReviews: 1523,  // Total count
  avgRating: 4.5
}

// All reviews in separate collection
```

### Computed Pattern

```javascript
// Store precomputed values
{
  _id: "user123",
  name: "John Doe",
  // Computed/aggregated values
  stats: {
    totalPosts: 45,
    totalLikes: 1234,
    followers: 567,
    lastUpdated: ISODate("2024-01-15")
  }
}

// Update with aggregation pipeline periodically
db.users.updateOne(
  { _id: "user123" },
  [{
    $set: {
      "stats.totalPosts": { $size: "$posts" },
      "stats.lastUpdated": new Date()
    }
  }]
);
```

### Bucket Pattern

```javascript
// Group related data into buckets
// IoT sensor data - bucket by hour
{
  _id: ObjectId("..."),
  sensorId: "sensor-001",
  date: ISODate("2024-01-15T10:00:00Z"),
  measurements: [
    { time: "10:00:00", temp: 20.5, humidity: 45 },
    { time: "10:01:00", temp: 20.6, humidity: 45 },
    { time: "10:02:00", temp: 20.4, humidity: 46 },
    // ... up to 60 measurements
  ],
  count: 60,
  avgTemp: 20.5,
  avgHumidity: 45.2
}
```

### Polymorphic Pattern

```javascript
// Different product types in same collection
{
  _id: 1,
  type: "book",
  name: "MongoDB Guide",
  author: "John Smith",
  pages: 350,
  isbn: "978-..."
}

{
  _id: 2,
  type: "electronic",
  name: "Laptop",
  brand: "Dell",
  warranty: "2 years",
  specs: {
    cpu: "Intel i7",
    ram: "16GB"
  }
}

// Query by type
db.products.find({ type: "book" });
```

### Attribute Pattern

```javascript
// Products with varying attributes
{
  _id: 1,
  name: "Laptop",
  category: "Electronics",
  // Array of key-value pairs for flexible attributes
  attributes: [
    { k: "brand", v: "Dell" },
    { k: "screen_size", v: "15.6" },
    { k: "ram", v: "16GB" },
    { k: "storage", v: "512GB SSD" }
  ]
}

// Create index for efficient queries
db.products.createIndex({ "attributes.k": 1, "attributes.v": 1 });

// Query
db.products.find({
  attributes: {
    $elemMatch: {
      k: "ram",
      v: "16GB"
    }
  }
});
```

### Outlier Pattern

```javascript
// Handle outliers separately
// Most users have few books
{
  _id: 1,
  username: "johndoe",
  books: [
    { title: "Book 1", author: "Author 1" },
    { title: "Book 2", author: "Author 2" }
  ]
}

// Power user with thousands of books
{
  _id: 2,
  username: "booklover",
  books: [],  // Empty array
  hasExtraBooks: true  // Flag for outlier
}

// Separate collection for outlier's books
{
  userId: 2,
  books: [
    { title: "Book 1", author: "Author 1" },
    { title: "Book 2", author: "Author 2" },
    // ... thousands more
  ]
}
```

## Anti-Patterns to Avoid

### 1. Massive Arrays

```javascript
// BAD: Unbounded array growth
{
  _id: 1,
  productId: "PROD-001",
  views: [
    { userId: 1, timestamp: ISODate("...") },
    { userId: 2, timestamp: ISODate("...") },
    // ... millions of views
  ]
}

// GOOD: Use separate collection
{
  productId: "PROD-001",
  userId: 1,
  timestamp: ISODate("...")
}
```

### 2. Deep Nesting

```javascript
// BAD: Too deeply nested
{
  company: {
    departments: {
      engineering: {
        teams: {
          backend: {
            members: [...]
          }
        }
      }
    }
  }
}

// GOOD: Flatten or use references
{
  _id: 1,
  name: "Backend Team",
  departmentId: "engineering",
  companyId: "company1",
  members: [...]
}
```

### 3. Not Using Indexes

```javascript
// Create indexes for frequently queried fields
db.users.createIndex({ email: 1 });
db.orders.createIndex({ userId: 1, orderDate: -1 });
```

### 4. Not Considering Growth

```javascript
// BAD: Design that doesn't scale
{
  userId: 1,
  notifications: [...]  // Will grow forever
}

// GOOD: Use TTL index or separate collection
db.notifications.createIndex(
  { createdAt: 1 },
  { expireAfterSeconds: 2592000 }  // 30 days
);
```

## Schema Versioning

```javascript
// Include schema version in documents
{
  _id: 1,
  schemaVersion: 2,
  email: "john@example.com",
  // ... other fields
}

// Handle different versions in application
function getUser(doc) {
  if (doc.schemaVersion === 1) {
    return migrateV1ToV2(doc);
  }
  return doc;
}
```

## Best Practices

1. **Model for access patterns**: Design based on how you query
2. **Embed when you read together**: Co-located data = faster reads
3. **Reference when scaling**: Unbounded arrays need references
4. **Use indexes**: Critical for query performance
5. **Monitor document size**: Stay well below 16MB limit
6. **Consider write patterns**: Frequent updates favor normalization
7. **Test with real data**: Validate design with production-like data
8. **Plan for growth**: Consider how schema evolves
9. **Use appropriate data types**: Proper types enable optimization
10. **Document your schema**: Make design decisions explicit
