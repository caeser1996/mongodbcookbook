# MongoDB Cookbook

A comprehensive collection of recipes, guides, and solutions for MongoDB - from basics to advanced topics including Atlas, Vector Search, LLM integration, and scaling.

## What's Inside

This cookbook contains practical recipes for:

- CRUD operations and query patterns
- Performance optimization and indexing
- Aggregation framework
- Replication and high availability
- Sharding and horizontal scaling
- Schema design best practices
- Security and encryption (including CSFLE)
- MongoDB Atlas cloud deployment
- Vector Search for AI applications
- LLM integration and RAG systems
- Troubleshooting common problems
- Backup, recovery, and monitoring

## Quick Navigation

### Getting Started

- [Installation Guide](recipes/01-getting-started/installation.md) - Install MongoDB on various platforms
- [Connection Guide](recipes/01-getting-started/connection.md) - Connect from shell and programming languages

### CRUD Operations

- [Create Operations](recipes/02-crud-operations/create.md) - Insert documents
- [Read Operations](recipes/02-crud-operations/read.md) - Query and find documents
- [Update Operations](recipes/02-crud-operations/update.md) - Modify existing documents
- [Delete Operations](recipes/02-crud-operations/delete.md) - Remove documents

### Indexing & Performance

- [Indexes](recipes/03-indexing-performance/indexes.md) - Create and manage indexes
- [Query Optimization](recipes/03-indexing-performance/query-optimization.md) - Optimize query performance

### Aggregation Framework

- [Aggregation Basics](recipes/04-aggregation/aggregation-basics.md) - Pipeline operations and patterns

### Replication

- [Replica Sets](recipes/06-replication/replica-sets.md) - High availability and failover

### Security

- [Client-Side Field Level Encryption (CSFLE)](recipes/09-security/csfle.md) - Encrypt sensitive data

### Troubleshooting

- [Common Problems](recipes/08-troubleshooting/common-problems.md) - Solutions to frequent issues

### MongoDB Atlas

- [Getting Started with Atlas](recipes/12-atlas/getting-started.md) - Cloud deployment and management

### Vector Search & AI

- [Atlas Vector Search](recipes/13-vector-search/atlas-vector-search.md) - Semantic search with embeddings
- [MongoDB with LLMs](recipes/14-llm-integration/mongodb-with-llms.md) - RAG, conversation storage, prompt management

### Scaling

- [Scaling MongoDB](recipes/15-scaling/scaling-mongodb.md) - Horizontal and vertical scaling strategies

## Recipe Categories

### 01. Getting Started
Basic installation and connection

### 02. CRUD Operations
Create, Read, Update, Delete operations with examples in multiple languages

### 03. Indexing & Performance
Index types, query optimization, performance tuning

### 04. Aggregation
Pipeline stages, operators, real-world examples

### 05. Schema Design
Data modeling, embedded vs referenced documents, design patterns

### 06. Replication
Replica sets, failover, read preferences, write concerns

### 07. Sharding
Horizontal scaling, shard keys, zone sharding

### 08. Troubleshooting
Common problems and solutions, debugging techniques

### 09. Security
Authentication, authorization, encryption, CSFLE

### 10. Backup & Recovery
Backup strategies, point-in-time recovery, disaster recovery

### 11. Monitoring
Performance metrics, profiling, alerts

### 12. MongoDB Atlas
Cloud deployment, features, configuration

### 13. Vector Search
Semantic search, embeddings, similarity search for AI applications

### 14. LLM Integration
RAG systems, conversation storage, prompt management, caching

### 15. Scaling
Vertical scaling, horizontal scaling, sharding, global distribution

## Code Examples

All recipes include practical code examples in multiple languages:
- **JavaScript/Node.js** - Most common for modern applications
- **Python** - Popular for data science and backend
- **mongosh** - MongoDB Shell for interactive use
- **Java**, **PHP**, **Go** - Where applicable

## Use Cases Covered

### E-Commerce
- Product catalogs
- Shopping carts
- Order management
- Inventory tracking
- Recommendation systems

### Content Management
- Articles and blogs
- Media storage with GridFS
- Full-text search
- Content versioning

### Analytics
- Time-series data
- Event logging
- Real-time dashboards
- Aggregation pipelines

### AI/ML Applications
- Vector embeddings storage
- Semantic search
- RAG (Retrieval Augmented Generation)
- Conversation history
- Training data management

### SaaS Applications
- Multi-tenancy
- User management
- Session storage
- API rate limiting

### IoT
- Sensor data collection
- Time-series analysis
- Device management
- Real-time monitoring

## Modern Features

### Atlas Vector Search
Build AI-powered semantic search applications:
- Store vector embeddings
- Similarity search
- Recommendation engines
- RAG for LLMs
- Multi-modal search

### Client-Side Field Level Encryption
Protect sensitive data with end-to-end encryption:
- Encrypt before sending to database
- Query encrypted fields
- Multiple KMS provider support
- Compliance (HIPAA, GDPR)

### Atlas App Services
Serverless backend:
- Triggers (database, scheduled, authentication)
- Functions
- GraphQL API
- Data API (HTTP endpoints)

### Atlas Search
Full-text search capabilities:
- Fuzzy matching
- Autocomplete
- Faceted search
- Synonyms
- Custom analyzers

## Best Practices

Throughout this cookbook, you'll find best practices for:

1. **Schema Design**: Embed vs reference, denormalization
2. **Indexing**: When and how to create indexes
3. **Query Optimization**: Efficient query patterns
4. **Security**: Authentication, encryption, least privilege
5. **High Availability**: Replica sets, failover
6. **Scalability**: Sharding strategies, connection pooling
7. **Monitoring**: Key metrics to track
8. **Backup**: Regular backups, testing recovery
9. **Performance**: Caching, batching, optimization
10. **Cost Optimization**: Right-sizing, query efficiency

## Common Problems Solved

- Slow queries → Index optimization
- Connection issues → Network and authentication
- Out of memory → Query optimization, indexes
- Replication lag → Oplog sizing, network
- Duplicate keys → Unique indexes, upserts
- Large documents → Schema redesign, GridFS
- High costs → Query optimization, caching
- Data loss → Replication, backups, write concerns
- Security breaches → Authentication, encryption, auditing
- Scaling limits → Sharding, read replicas

## Contributing

This cookbook is designed to help MongoDB developers solve real-world problems. Each recipe focuses on practical solutions with working code examples.

## Technology Stack Examples

### MERN Stack
- MongoDB
- Express.js
- React
- Node.js

### Python Stack
- MongoDB
- FastAPI/Django
- Python

### Java Stack
- MongoDB
- Spring Boot
- Java

## Resources

- [MongoDB Official Documentation](https://docs.mongodb.com/)
- [MongoDB University](https://university.mongodb.com/)
- [MongoDB Community Forums](https://www.mongodb.com/community/forums/)
- [MongoDB Atlas](https://www.mongodb.com/cloud/atlas)

## Version Information

This cookbook covers MongoDB 6.0+ features with compatibility notes for earlier versions where applicable. Atlas-specific features require MongoDB Atlas.

## Quick Start

```bash
# Install MongoDB
# See recipes/01-getting-started/installation.md

# Start MongoDB
mongod

# Connect with mongosh
mongosh

# Create database and insert document
use myapp
db.users.insertOne({ name: "John Doe", email: "john@example.com" })

# Query
db.users.findOne({ name: "John Doe" })
```

## License

This cookbook is provided as-is for educational and reference purposes.

---

**Happy coding with MongoDB!** 🍃
