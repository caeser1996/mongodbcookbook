# MongoDB Aggregation Framework

## What is Aggregation?

The aggregation framework processes data records and returns computed results. It's like SQL's GROUP BY but much more powerful.

## Basic Aggregation

### $match - Filter Documents

```javascript
// Filter like find()
db.orders.aggregate([
  { $match: { status: "completed" } }
]);

// Multiple conditions
db.orders.aggregate([
  {
    $match: {
      status: "completed",
      total: { $gt: 100 }
    }
  }
]);
```

### $project - Select/Transform Fields

```javascript
// Include/exclude fields
db.users.aggregate([
  {
    $project: {
      name: 1,
      email: 1,
      _id: 0
    }
  }
]);

// Computed fields
db.products.aggregate([
  {
    $project: {
      name: 1,
      discountedPrice: {
        $multiply: ["$price", 0.9]
      }
    }
  }
]);

// String concatenation
db.users.aggregate([
  {
    $project: {
      fullName: {
        $concat: ["$firstName", " ", "$lastName"]
      }
    }
  }
]);
```

### $group - Group Documents

```javascript
// Count by field
db.orders.aggregate([
  {
    $group: {
      _id: "$status",
      count: { $sum: 1 }
    }
  }
]);

// Sum values
db.orders.aggregate([
  {
    $group: {
      _id: "$customerId",
      totalSpent: { $sum: "$amount" }
    }
  }
]);

// Multiple accumulators
db.sales.aggregate([
  {
    $group: {
      _id: "$productId",
      totalSales: { $sum: "$quantity" },
      avgPrice: { $avg: "$price" },
      minPrice: { $min: "$price" },
      maxPrice: { $max: "$price" }
    }
  }
]);

// Group all documents
db.orders.aggregate([
  {
    $group: {
      _id: null,
      totalRevenue: { $sum: "$amount" },
      avgOrderValue: { $avg: "$amount" }
    }
  }
]);
```

### $sort - Sort Documents

```javascript
// Sort ascending
db.users.aggregate([
  { $sort: { age: 1 } }
]);

// Sort descending
db.users.aggregate([
  { $sort: { createdAt: -1 } }
]);

// Multiple fields
db.users.aggregate([
  { $sort: { lastName: 1, firstName: 1 } }
]);
```

### $limit and $skip - Pagination

```javascript
// Get first 10 documents
db.users.aggregate([
  { $limit: 10 }
]);

// Skip first 20, get next 10
db.users.aggregate([
  { $skip: 20 },
  { $limit: 10 }
]);
```

### $count - Count Documents

```javascript
db.orders.aggregate([
  { $match: { status: "completed" } },
  { $count: "completedOrders" }
]);
```

## Aggregation Operators

### $sum

```javascript
db.orders.aggregate([
  {
    $group: {
      _id: "$customerId",
      // Sum field values
      totalAmount: { $sum: "$amount" },
      // Count documents
      orderCount: { $sum: 1 }
    }
  }
]);
```

### $avg, $min, $max

```javascript
db.products.aggregate([
  {
    $group: {
      _id: "$category",
      avgPrice: { $avg: "$price" },
      minPrice: { $min: "$price" },
      maxPrice: { $max: "$price" }
    }
  }
]);
```

### $push and $addToSet

```javascript
// Collect values into array
db.orders.aggregate([
  {
    $group: {
      _id: "$customerId",
      orderIds: { $push: "$_id" },  // All values (duplicates allowed)
      statuses: { $addToSet: "$status" }  // Unique values only
    }
  }
]);
```

### $first and $last

```javascript
db.orders.aggregate([
  { $sort: { orderDate: -1 } },
  {
    $group: {
      _id: "$customerId",
      latestOrder: { $first: "$$ROOT" },
      firstOrder: { $last: "$$ROOT" }
    }
  }
]);
```

## Advanced Stages

### $lookup - Join Collections

```javascript
// Basic lookup
db.orders.aggregate([
  {
    $lookup: {
      from: "customers",
      localField: "customerId",
      foreignField: "_id",
      as: "customer"
    }
  }
]);

// Uncorrelated lookup with pipeline
db.orders.aggregate([
  {
    $lookup: {
      from: "products",
      let: { orderItems: "$items" },
      pipeline: [
        {
          $match: {
            $expr: { $in: ["$_id", "$$orderItems.productId"] }
          }
        }
      ],
      as: "productDetails"
    }
  }
]);

// Multiple lookups
db.orders.aggregate([
  {
    $lookup: {
      from: "customers",
      localField: "customerId",
      foreignField: "_id",
      as: "customer"
    }
  },
  {
    $lookup: {
      from: "products",
      localField: "productId",
      foreignField: "_id",
      as: "product"
    }
  }
]);
```

### $unwind - Deconstruct Arrays

```javascript
// Unwind array field
db.orders.aggregate([
  { $unwind: "$items" }
]);

// Preserve null and empty arrays
db.orders.aggregate([
  {
    $unwind: {
      path: "$items",
      preserveNullAndEmptyArrays: true
    }
  }
]);

// Include array index
db.orders.aggregate([
  {
    $unwind: {
      path: "$items",
      includeArrayIndex: "itemIndex"
    }
  }
]);
```

### $addFields - Add New Fields

```javascript
db.products.aggregate([
  {
    $addFields: {
      discountedPrice: {
        $multiply: ["$price", 0.9]
      },
      inStock: { $gt: ["$quantity", 0] }
    }
  }
]);
```

### $replaceRoot - Replace Document Root

```javascript
// Promote nested document
db.orders.aggregate([
  {
    $replaceRoot: {
      newRoot: "$customer"
    }
  }
]);

// Merge fields
db.users.aggregate([
  {
    $replaceRoot: {
      newRoot: {
        $mergeObjects: [
          "$$ROOT",
          "$metadata"
        ]
      }
    }
  }
]);
```

### $facet - Multiple Pipelines

```javascript
db.products.aggregate([
  {
    $facet: {
      // Group by category
      byCategory: [
        {
          $group: {
            _id: "$category",
            count: { $sum: 1 }
          }
        }
      ],
      // Price statistics
      priceStats: [
        {
          $group: {
            _id: null,
            avgPrice: { $avg: "$price" },
            maxPrice: { $max: "$price" }
          }
        }
      ],
      // Top products
      topProducts: [
        { $sort: { sales: -1 } },
        { $limit: 5 }
      ]
    }
  }
]);
```

### $bucket - Categorize into Buckets

```javascript
// Age groups
db.users.aggregate([
  {
    $bucket: {
      groupBy: "$age",
      boundaries: [0, 18, 30, 50, 100],
      default: "Other",
      output: {
        count: { $sum: 1 },
        users: { $push: "$name" }
      }
    }
  }
]);

// Auto bucket
db.products.aggregate([
  {
    $bucketAuto: {
      groupBy: "$price",
      buckets: 5,
      output: {
        count: { $sum: 1 },
        avgPrice: { $avg: "$price" }
      }
    }
  }
]);
```

### $sortByCount - Group and Count

```javascript
// Shortcut for $group + $sort
db.orders.aggregate([
  { $sortByCount: "$status" }
]);

// Equivalent to:
db.orders.aggregate([
  { $group: { _id: "$status", count: { $sum: 1 } } },
  { $sort: { count: -1 } }
]);
```

## Real-World Examples

### Sales Report by Month

```javascript
db.sales.aggregate([
  {
    $group: {
      _id: {
        year: { $year: "$saleDate" },
        month: { $month: "$saleDate" }
      },
      totalSales: { $sum: "$amount" },
      orderCount: { $sum: 1 },
      avgOrderValue: { $avg: "$amount" }
    }
  },
  { $sort: { "_id.year": -1, "_id.month": -1 } }
]);
```

### Top Customers

```javascript
db.orders.aggregate([
  { $match: { status: "completed" } },
  {
    $group: {
      _id: "$customerId",
      totalSpent: { $sum: "$amount" },
      orderCount: { $sum: 1 }
    }
  },
  { $sort: { totalSpent: -1 } },
  { $limit: 10 },
  {
    $lookup: {
      from: "customers",
      localField: "_id",
      foreignField: "_id",
      as: "customer"
    }
  },
  { $unwind: "$customer" },
  {
    $project: {
      customerName: "$customer.name",
      customerEmail: "$customer.email",
      totalSpent: 1,
      orderCount: 1
    }
  }
]);
```

### Product Inventory Summary

```javascript
db.products.aggregate([
  {
    $group: {
      _id: "$category",
      totalProducts: { $sum: 1 },
      totalValue: {
        $sum: { $multiply: ["$price", "$quantity"] }
      },
      avgPrice: { $avg: "$price" },
      lowStockItems: {
        $sum: {
          $cond: [{ $lt: ["$quantity", 10] }, 1, 0]
        }
      }
    }
  },
  { $sort: { totalValue: -1 } }
]);
```

### User Activity Summary

```javascript
db.activities.aggregate([
  {
    $match: {
      timestamp: {
        $gte: new Date("2024-01-01"),
        $lt: new Date("2024-02-01")
      }
    }
  },
  {
    $group: {
      _id: {
        userId: "$userId",
        activityType: "$type"
      },
      count: { $sum: 1 }
    }
  },
  {
    $group: {
      _id: "$_id.userId",
      activities: {
        $push: {
          type: "$_id.activityType",
          count: "$count"
        }
      },
      totalActivities: { $sum: "$count" }
    }
  },
  { $sort: { totalActivities: -1 } }
]);
```

## Performance Tips

```javascript
// 1. Match early to reduce documents
db.orders.aggregate([
  { $match: { status: "completed" } },  // Filter first
  { $group: { _id: "$customerId", total: { $sum: "$amount" } } }
]);

// 2. Project early to reduce field size
db.orders.aggregate([
  { $match: { status: "completed" } },
  { $project: { customerId: 1, amount: 1 } },  // Only needed fields
  { $group: { _id: "$customerId", total: { $sum: "$amount" } } }
]);

// 3. Use indexes for $match and $sort
db.orders.createIndex({ status: 1, customerId: 1 });

// 4. Use allowDiskUse for large aggregations
db.orders.aggregate(
  [...pipeline],
  { allowDiskUse: true }
);
```
