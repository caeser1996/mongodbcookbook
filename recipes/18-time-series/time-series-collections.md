# Time Series Collections (MongoDB 5.0+)

## What are Time Series Collections?

Time Series Collections are optimized for storing and querying time-stamped data like IoT sensor readings, stock prices, metrics, and logs. Available in MongoDB 5.0+.

## Benefits

- **Optimized Storage**: Up to 90% storage reduction
- **Faster Queries**: Automatic bucketing and indexes
- **Better Performance**: Optimized for time-based queries
- **Automatic TTL**: Built-in data expiration
- **Compression**: Efficient columnar storage

## Use Cases

- IoT sensor data
- Application metrics
- Server logs
- Financial tick data
- Weather data
- Network monitoring
- Application performance monitoring (APM)

## Creating Time Series Collection

```javascript
// Basic time series collection
db.createCollection("weather", {
  timeseries: {
    timeField: "timestamp",
    metaField: "metadata",
    granularity: "hours"
  }
});

// With expiration (TTL)
db.createCollection("logs", {
  timeseries: {
    timeField: "timestamp",
    metaField: "metadata",
    granularity: "seconds"
  },
  expireAfterSeconds: 86400  // 24 hours
});
```

### Fields

#### timeField (required)
- Field containing timestamp
- Must be BSON date type

#### metaField (optional)
- Field containing metadata
- Groups related measurements
- Can be object or scalar

#### granularity (optional)
- "seconds": High-frequency data (default)
- "minutes": Medium-frequency data
- "hours": Low-frequency data

## Inserting Data

```javascript
// Insert single measurement
db.weather.insertOne({
  timestamp: new Date(),
  metadata: {
    sensorId: "sensor-001",
    location: "New York"
  },
  temperature: 72.5,
  humidity: 45,
  pressure: 1013.25
});

// Insert multiple measurements
db.weather.insertMany([
  {
    timestamp: new Date("2024-01-01T10:00:00Z"),
    metadata: { sensorId: "sensor-001", location: "New York" },
    temperature: 72.5,
    humidity: 45
  },
  {
    timestamp: new Date("2024-01-01T10:01:00Z"),
    metadata: { sensorId: "sensor-001", location: "New York" },
    temperature: 72.6,
    humidity: 46
  }
]);
```

## Querying Time Series Data

### Basic Queries

```javascript
// Find recent measurements
db.weather.find({
  timestamp: {
    $gte: new Date("2024-01-01T00:00:00Z"),
    $lt: new Date("2024-01-02T00:00:00Z")
  }
});

// Find by metadata
db.weather.find({
  "metadata.sensorId": "sensor-001",
  timestamp: { $gte: ISODate("2024-01-01") }
});

// Find by measurement value
db.weather.find({
  temperature: { $gt: 80 },
  timestamp: { $gte: new Date(Date.now() - 3600000) }  // Last hour
});
```

### Aggregation Queries

#### Calculate Average Over Time

```javascript
// Hourly averages
db.weather.aggregate([
  {
    $match: {
      timestamp: {
        $gte: ISODate("2024-01-01"),
        $lt: ISODate("2024-01-02")
      }
    }
  },
  {
    $group: {
      _id: {
        $dateTrunc: {
          date: "$timestamp",
          unit: "hour"
        }
      },
      avgTemp: { $avg: "$temperature" },
      avgHumidity: { $avg: "$humidity" },
      count: { $sum: 1 }
    }
  },
  { $sort: { _id: 1 } }
]);
```

#### Window Functions

```javascript
// Moving average
db.stockPrices.aggregate([
  {
    $match: {
      "metadata.symbol": "AAPL"
    }
  },
  {
    $setWindowFields: {
      partitionBy: "$metadata.symbol",
      sortBy: { timestamp: 1 },
      output: {
        movingAvg: {
          $avg: "$price",
          window: {
            documents: [-4, 0]  // 5-period moving average
          }
        }
      }
    }
  }
]);
```

#### Find Min/Max/Avg

```javascript
// Daily statistics
db.weather.aggregate([
  {
    $match: {
      "metadata.sensorId": "sensor-001",
      timestamp: {
        $gte: ISODate("2024-01-01"),
        $lt: ISODate("2024-02-01")
      }
    }
  },
  {
    $group: {
      _id: {
        $dateToString: {
          format: "%Y-%m-%d",
          date: "$timestamp"
        }
      },
      minTemp: { $min: "$temperature" },
      maxTemp: { $max: "$temperature" },
      avgTemp: { $avg: "$temperature" },
      readings: { $sum: 1 }
    }
  },
  { $sort: { _id: 1 } }
]);
```

#### Downsampling

```javascript
// Aggregate to 5-minute buckets
db.metrics.aggregate([
  {
    $match: {
      timestamp: {
        $gte: ISODate("2024-01-01"),
        $lt: ISODate("2024-01-02")
      }
    }
  },
  {
    $group: {
      _id: {
        time: {
          $dateTrunc: {
            date: "$timestamp",
            unit: "minute",
            binSize: 5
          }
        },
        server: "$metadata.serverId"
      },
      avgCPU: { $avg: "$cpu" },
      maxCPU: { $max: "$cpu" },
      avgMemory: { $avg: "$memory" },
      count: { $sum: 1 }
    }
  }
]);
```

## Real-World Examples

### 1. IoT Sensor Monitoring

```javascript
// Create collection
db.createCollection("sensors", {
  timeseries: {
    timeField: "timestamp",
    metaField: "device",
    granularity: "minutes"
  },
  expireAfterSeconds: 2592000  // 30 days
});

// Insert readings
async function recordReading(deviceId, location, readings) {
  await db.sensors.insertOne({
    timestamp: new Date(),
    device: {
      id: deviceId,
      location: location,
      type: "temperature_humidity"
    },
    temperature: readings.temp,
    humidity: readings.humidity,
    battery: readings.battery
  });
}

// Query recent anomalies
db.sensors.find({
  timestamp: { $gte: new Date(Date.now() - 3600000) },  // Last hour
  $or: [
    { temperature: { $gt: 100 } },
    { temperature: { $lt: 0 } },
    { battery: { $lt: 10 } }
  ]
});

// Daily summary by location
db.sensors.aggregate([
  {
    $match: {
      timestamp: {
        $gte: ISODate("2024-01-01"),
        $lt: ISODate("2024-01-02")
      }
    }
  },
  {
    $group: {
      _id: "$device.location",
      avgTemp: { $avg: "$temperature" },
      minTemp: { $min: "$temperature" },
      maxTemp: { $max: "$temperature" },
      readings: { $sum: 1 }
    }
  }
]);
```

### 2. Application Metrics

```javascript
// Create metrics collection
db.createCollection("appMetrics", {
  timeseries: {
    timeField: "timestamp",
    metaField: "tags",
    granularity: "seconds"
  },
  expireAfterSeconds: 604800  // 7 days
});

// Record metric
async function recordMetric(metricName, value, tags = {}) {
  await db.appMetrics.insertOne({
    timestamp: new Date(),
    tags: {
      metric: metricName,
      ...tags
    },
    value: value
  });
}

// Usage
await recordMetric("api.request.duration", 145, {
  endpoint: "/api/users",
  method: "GET",
  status: 200
});

// Query p95 response time
db.appMetrics.aggregate([
  {
    $match: {
      "tags.metric": "api.request.duration",
      "tags.endpoint": "/api/users",
      timestamp: {
        $gte: new Date(Date.now() - 3600000)
      }
    }
  },
  {
    $group: {
      _id: {
        $dateTrunc: {
          date: "$timestamp",
          unit: "minute"
        }
      },
      values: { $push: "$value" }
    }
  },
  {
    $project: {
      p95: {
        $arrayElemAt: [
          {
            $sortArray: {
              input: "$values",
              sortBy: 1
            }
          },
          { $floor: { $multiply: [{ $size: "$values" }, 0.95] } }
        ]
      }
    }
  }
]);
```

### 3. Stock Tick Data

```javascript
// Create stock prices collection
db.createCollection("stockPrices", {
  timeseries: {
    timeField: "timestamp",
    metaField: "stock",
    granularity: "seconds"
  }
});

// Insert tick
await db.stockPrices.insertOne({
  timestamp: new Date(),
  stock: {
    symbol: "AAPL",
    exchange: "NASDAQ"
  },
  price: 150.25,
  volume: 1000
});

// OHLC (Open, High, Low, Close) aggregation
db.stockPrices.aggregate([
  {
    $match: {
      "stock.symbol": "AAPL",
      timestamp: {
        $gte: ISODate("2024-01-01"),
        $lt: ISODate("2024-01-02")
      }
    }
  },
  {
    $group: {
      _id: {
        $dateTrunc: {
          date: "$timestamp",
          unit: "hour"
        }
      },
      open: { $first: "$price" },
      high: { $max: "$price" },
      low: { $min: "$price" },
      close: { $last: "$price" },
      volume: { $sum: "$volume" }
    }
  },
  { $sort: { _id: 1 } }
]);
```

### 4. Server Monitoring

```javascript
// Create server metrics collection
db.createCollection("serverMetrics", {
  timeseries: {
    timeField: "timestamp",
    metaField: "server",
    granularity: "seconds"
  },
  expireAfterSeconds: 2592000  // 30 days
});

// Record metrics
async function recordServerMetrics(serverId, metrics) {
  await db.serverMetrics.insertOne({
    timestamp: new Date(),
    server: {
      id: serverId,
      datacenter: metrics.datacenter,
      role: metrics.role
    },
    cpu: metrics.cpu,
    memory: metrics.memory,
    disk: metrics.disk,
    network: {
      bytesIn: metrics.networkIn,
      bytesOut: metrics.networkOut
    }
  });
}

// Find servers with high CPU
db.serverMetrics.aggregate([
  {
    $match: {
      timestamp: { $gte: new Date(Date.now() - 300000) },  // Last 5 minutes
      cpu: { $gt: 80 }
    }
  },
  {
    $group: {
      _id: "$server.id",
      avgCPU: { $avg: "$cpu" },
      maxCPU: { $max: "$cpu" },
      datacenter: { $first: "$server.datacenter" }
    }
  },
  { $sort: { avgCPU: -1 } }
]);
```

## Secondary Indexes

```javascript
// Create index on metadata
db.sensors.createIndex({ "device.location": 1, "timestamp": 1 });

// Create compound index
db.appMetrics.createIndex({
  "tags.metric": 1,
  "tags.endpoint": 1,
  "timestamp": 1
});

// View indexes
db.sensors.getIndexes();
```

## Modifying Time Series Collections

```javascript
// Add secondary index
db.runCommand({
  collMod: "sensors",
  index: {
    keyPattern: { "device.location": 1 },
    name: "location_index"
  }
});

// Update TTL
db.runCommand({
  collMod: "sensors",
  expireAfterSeconds: 604800  // Change to 7 days
});
```

## Deletes and Updates

### Deletes

```javascript
// Delete old data (requires MongoDB 5.1+)
db.sensors.deleteMany({
  timestamp: {
    $lt: new Date(Date.now() - 7 * 24 * 3600000)  // Older than 7 days
  }
});

// Delete by metadata
db.sensors.deleteMany({
  "device.id": "sensor-decommissioned"
});
```

### Updates

```javascript
// Updates are limited in time series collections
// Generally, insert new data instead of updating

// Allowed: Update measurements (MongoDB 5.1+)
db.sensors.updateMany(
  {
    "device.id": "sensor-001",
    timestamp: {
      $gte: ISODate("2024-01-01"),
      $lt: ISODate("2024-01-02")
    }
  },
  {
    $set: { calibrated: true }
  }
);
```

## Best Practices

1. **Choose appropriate granularity**:
   - seconds: >1 insert/second/series
   - minutes: 1 insert/minute/series
   - hours: 1 insert/hour/series

2. **Use consistent metadata**:
   ```javascript
   // Good: Consistent structure
   metadata: { sensorId: "001", location: "NYC" }

   // Bad: Inconsistent structure
   metadata: { sensor: "001" }  // Different field name
   ```

3. **Index metadata fields**:
   ```javascript
   db.sensors.createIndex({ "device.id": 1, timestamp: 1 });
   ```

4. **Use TTL for automatic cleanup**:
   ```javascript
   expireAfterSeconds: 2592000  // 30 days
   ```

5. **Batch inserts when possible**:
   ```javascript
   db.sensors.insertMany(readings);  // Better than individual inserts
   ```

6. **Use aggregation for analysis**:
   ```javascript
   // Leverage $dateTrunc, $dateToString, window functions
   ```

7. **Monitor collection statistics**:
   ```javascript
   db.sensors.stats();
   ```

## Performance Tuning

```javascript
// Check collection statistics
db.sensors.stats();

{
  timeseries: {
    bucketsNs: "db.system.buckets.sensors",
    bucketCount: 1000,
    avgBucketSize: 4096
  }
}

// Create covering indexes
db.sensors.createIndex({
  "device.location": 1,
  timestamp: 1,
  temperature: 1
});

// Use $match early in aggregation
db.sensors.aggregate([
  { $match: { timestamp: { $gte: recentDate } } },  // Filter first
  { $group: { ... } }
]);
```

## Migrating to Time Series

```javascript
// From regular collection to time series
// 1. Create new time series collection
db.createCollection("sensors_ts", {
  timeseries: {
    timeField: "timestamp",
    metaField: "device",
    granularity: "minutes"
  }
});

// 2. Copy data
db.sensors.find().forEach(doc => {
  db.sensors_ts.insertOne({
    timestamp: doc.timestamp,
    device: {
      id: doc.deviceId,
      location: doc.location
    },
    temperature: doc.temperature,
    humidity: doc.humidity
  });
});

// 3. Create indexes
db.sensors_ts.createIndex({ "device.id": 1, timestamp: 1 });

// 4. Update application to use new collection
// 5. Drop old collection
db.sensors.drop();
```

## Monitoring

```javascript
// Collection stats
db.sensors.stats().timeseries;

// Current bucket count
db.sensors.stats().timeseries.bucketCount;

// Check index usage
db.sensors.aggregate([{ $indexStats: {} }]);

// Query performance
db.sensors.find({
  timestamp: { $gte: ISODate("2024-01-01") }
}).explain("executionStats");
```

## Limitations

- Cannot shard time series collections (yet)
- Limited update capabilities
- Cannot modify timeField or metaField after creation
- No unique indexes on measurements
- Cannot use as capped collection
- Some aggregation stages have limitations
