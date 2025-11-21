# Atlas Vector Search

## What is Vector Search?

Atlas Vector Search enables semantic search using vector embeddings, allowing you to find similar items based on meaning rather than exact text matches. Perfect for AI applications, recommendation systems, and similarity searches.

## Use Cases

- **Semantic Search**: Find documents by meaning, not keywords
- **Recommendation Systems**: Similar products, articles, content
- **Image Search**: Find similar images
- **Question Answering**: RAG (Retrieval Augmented Generation)
- **Anomaly Detection**: Find unusual patterns
- **Chatbots**: Context-aware responses
- **Document Similarity**: Find related documents

## Prerequisites

- MongoDB Atlas cluster (M10+ or serverless)
- Embedding model (OpenAI, Hugging Face, etc.)
- Vector embeddings stored in MongoDB

## Quick Start

### 1. Generate Embeddings

```javascript
// Using OpenAI API
const { Configuration, OpenAIApi } = require('openai');

const configuration = new Configuration({
  apiKey: process.env.OPENAI_API_KEY
});
const openai = new OpenAIApi(configuration);

async function getEmbedding(text) {
  const response = await openai.createEmbedding({
    model: "text-embedding-ada-002",
    input: text
  });

  return response.data.data[0].embedding;
}

// Generate embedding for a product
const productDescription = "Wireless bluetooth headphones with noise cancellation";
const embedding = await getEmbedding(productDescription);

// embedding is an array of 1536 numbers
console.log(embedding.length);  // 1536
```

### 2. Store Embeddings in MongoDB

```javascript
const { MongoClient } = require('mongodb');

const client = new MongoClient(process.env.MONGODB_URI);
await client.connect();

const db = client.db('ecommerce');
const products = db.collection('products');

// Insert product with embedding
await products.insertOne({
  name: "Premium Bluetooth Headphones",
  description: "Wireless bluetooth headphones with noise cancellation",
  price: 199.99,
  category: "Electronics",
  embedding: embedding  // Vector embedding (1536 dimensions)
});
```

### 3. Create Vector Search Index

```javascript
// In Atlas UI:
// 1. Navigate to Search -> Create Index
// 2. Select "Atlas Vector Search"
// 3. Use this configuration:

{
  "fields": [
    {
      "type": "vector",
      "path": "embedding",
      "numDimensions": 1536,  // For OpenAI ada-002
      "similarity": "cosine"   // or "euclidean" or "dotProduct"
    }
  ]
}

// Or using CLI
atlas search indexes create \
  --clusterName MyCluster \
  --collection products \
  --database ecommerce \
  --file vector-search-index.json
```

### 4. Perform Vector Search

```javascript
// Search for similar products
const searchQuery = "noise canceling wireless earbuds";
const queryEmbedding = await getEmbedding(searchQuery);

const results = await products.aggregate([
  {
    $vectorSearch: {
      index: "vector_index",
      path: "embedding",
      queryVector: queryEmbedding,
      numCandidates: 100,  // Number of candidates to consider
      limit: 10            // Return top 10 results
    }
  },
  {
    $project: {
      name: 1,
      description: 1,
      price: 1,
      score: { $meta: "vectorSearchScore" }
    }
  }
]).toArray();

console.log(results);
```

## Complete Example: Product Search

```javascript
const { MongoClient } = require('mongodb');
const { Configuration, OpenAIApi } = require('openai');

// Setup OpenAI
const openai = new OpenAIApi(new Configuration({
  apiKey: process.env.OPENAI_API_KEY
}));

// Setup MongoDB
const client = new MongoClient(process.env.MONGODB_URI);

async function getEmbedding(text) {
  const response = await openai.createEmbedding({
    model: "text-embedding-ada-002",
    input: text
  });
  return response.data.data[0].embedding;
}

async function indexProducts() {
  await client.connect();
  const products = client.db('ecommerce').collection('products');

  // Sample products
  const productData = [
    {
      name: "Wireless Bluetooth Headphones",
      description: "Premium over-ear headphones with active noise cancellation",
      price: 199.99,
      category: "Electronics"
    },
    {
      name: "Running Shoes",
      description: "Lightweight athletic shoes for marathon training",
      price: 89.99,
      category: "Sports"
    },
    {
      name: "Smart Watch",
      description: "Fitness tracker with heart rate monitor and GPS",
      price: 299.99,
      category: "Electronics"
    }
  ];

  // Generate and store embeddings
  for (const product of productData) {
    const embedding = await getEmbedding(product.description);
    await products.insertOne({
      ...product,
      embedding: embedding
    });
  }

  console.log("Products indexed with embeddings");
}

async function searchProducts(query) {
  await client.connect();
  const products = client.db('ecommerce').collection('products');

  // Generate query embedding
  const queryEmbedding = await getEmbedding(query);

  // Vector search
  const results = await products.aggregate([
    {
      $vectorSearch: {
        index: "vector_index",
        path: "embedding",
        queryVector: queryEmbedding,
        numCandidates: 100,
        limit: 5
      }
    },
    {
      $project: {
        name: 1,
        description: 1,
        price: 1,
        category: 1,
        score: { $meta: "vectorSearchScore" }
      }
    }
  ]).toArray();

  return results;
}

// Usage
async function main() {
  // Index products (one time)
  // await indexProducts();

  // Search
  const results = await searchProducts("noise canceling headphones for music");
  console.log("Search results:");
  results.forEach(result => {
    console.log(`${result.name} (score: ${result.score})`);
    console.log(`  ${result.description}`);
    console.log(`  $${result.price}\n`);
  });

  await client.close();
}

main();
```

## Advanced Vector Search

### Filtering with Vector Search

```javascript
// Combine vector search with filters
const results = await products.aggregate([
  {
    $vectorSearch: {
      index: "vector_index",
      path: "embedding",
      queryVector: queryEmbedding,
      numCandidates: 100,
      limit: 10,
      filter: {
        category: "Electronics",
        price: { $lte: 300 }
      }
    }
  },
  {
    $project: {
      name: 1,
      price: 1,
      score: { $meta: "vectorSearchScore" }
    }
  }
]).toArray();
```

### Multiple Vector Fields

```javascript
// Index configuration with multiple vector fields
{
  "fields": [
    {
      "type": "vector",
      "path": "titleEmbedding",
      "numDimensions": 1536,
      "similarity": "cosine"
    },
    {
      "type": "vector",
      "path": "descriptionEmbedding",
      "numDimensions": 1536,
      "similarity": "cosine"
    }
  ]
}

// Search across multiple fields
const results = await collection.aggregate([
  {
    $vectorSearch: {
      index: "multi_vector_index",
      path: "titleEmbedding",
      queryVector: titleEmbedding,
      numCandidates: 50,
      limit: 5
    }
  }
]).toArray();
```

### Hybrid Search (Vector + Text)

```javascript
// Combine vector search with traditional text search
const results = await products.aggregate([
  {
    $vectorSearch: {
      index: "vector_index",
      path: "embedding",
      queryVector: queryEmbedding,
      numCandidates: 100,
      limit: 20
    }
  },
  {
    $addFields: {
      vectorScore: { $meta: "vectorSearchScore" }
    }
  },
  {
    $match: {
      $text: { $search: "bluetooth wireless" }
    }
  },
  {
    $addFields: {
      textScore: { $meta: "textScore" },
      combinedScore: {
        $add: [
          { $multiply: ["$vectorScore", 0.7] },  // 70% weight
          { $multiply: ["$textScore", 0.3] }     // 30% weight
        ]
      }
    }
  },
  {
    $sort: { combinedScore: -1 }
  },
  {
    $limit: 10
  }
]).toArray();
```

## Vector Search for RAG (Retrieval Augmented Generation)

```javascript
const { MongoClient } = require('mongodb');
const { Configuration, OpenAIApi } = require('openai');

const openai = new OpenAIApi(new Configuration({
  apiKey: process.env.OPENAI_API_KEY
}));

const client = new MongoClient(process.env.MONGODB_URI);

async function getEmbedding(text) {
  const response = await openai.createEmbedding({
    model: "text-embedding-ada-002",
    input: text
  });
  return response.data.data[0].embedding;
}

async function ragSearch(userQuestion) {
  await client.connect();
  const knowledge = client.db('knowledgebase').collection('documents');

  // 1. Get embedding for user question
  const questionEmbedding = await getEmbedding(userQuestion);

  // 2. Find relevant documents
  const relevantDocs = await knowledge.aggregate([
    {
      $vectorSearch: {
        index: "vector_index",
        path: "embedding",
        queryVector: questionEmbedding,
        numCandidates: 100,
        limit: 3  // Top 3 most relevant
      }
    },
    {
      $project: {
        content: 1,
        title: 1,
        score: { $meta: "vectorSearchScore" }
      }
    }
  ]).toArray();

  // 3. Build context from relevant documents
  const context = relevantDocs
    .map(doc => `${doc.title}\n${doc.content}`)
    .join('\n\n');

  // 4. Generate answer using GPT with context
  const response = await openai.createChatCompletion({
    model: "gpt-4",
    messages: [
      {
        role: "system",
        content: "You are a helpful assistant. Answer questions based on the provided context."
      },
      {
        role: "user",
        content: `Context:\n${context}\n\nQuestion: ${userQuestion}`
      }
    ]
  });

  return {
    answer: response.data.choices[0].message.content,
    sources: relevantDocs.map(doc => ({
      title: doc.title,
      score: doc.score
    }))
  };
}

// Usage
async function main() {
  const result = await ragSearch("How do I create an index in MongoDB?");
  console.log("Answer:", result.answer);
  console.log("\nSources:");
  result.sources.forEach(source => {
    console.log(`- ${source.title} (relevance: ${source.score})`);
  });

  await client.close();
}

main();
```

## Similarity Metrics

### Cosine Similarity (default)

```javascript
// Best for: Most use cases, text embeddings
// Range: -1 to 1 (higher is more similar)
{
  "similarity": "cosine"
}
```

### Euclidean Distance

```javascript
// Best for: When magnitude matters
// Range: 0 to infinity (lower is more similar)
{
  "similarity": "euclidean"
}
```

### Dot Product

```javascript
// Best for: Normalized embeddings, faster computation
// Range: -infinity to infinity (higher is more similar)
{
  "similarity": "dotProduct"
}
```

## Embedding Models

### OpenAI

```javascript
// text-embedding-ada-002: 1536 dimensions
const embedding = await openai.createEmbedding({
  model: "text-embedding-ada-002",
  input: text
});

// text-embedding-3-small: 1536 dimensions (faster)
// text-embedding-3-large: 3072 dimensions (higher quality)
```

### Hugging Face

```javascript
// Using sentence-transformers
const { pipeline } = require('@xenova/transformers');

const extractor = await pipeline(
  'feature-extraction',
  'Xenova/all-MiniLM-L6-v2'
);

const output = await extractor(text, { pooling: 'mean', normalize: true });
const embedding = Array.from(output.data);
```

### Cohere

```javascript
const cohere = require('cohere-ai');
cohere.init(process.env.COHERE_API_KEY);

const response = await cohere.embed({
  texts: [text],
  model: 'embed-english-v3.0'
});

const embedding = response.body.embeddings[0];
```

## Performance Optimization

```javascript
// 1. Increase numCandidates for better accuracy
{
  numCandidates: 200,  // Check more candidates
  limit: 10
}

// 2. Use filters to reduce search space
{
  filter: {
    category: "Electronics",
    inStock: true
  }
}

// 3. Optimize index with quantization (future feature)

// 4. Batch embedding generation
const texts = ["text1", "text2", "text3"];
const embeddings = await Promise.all(
  texts.map(text => getEmbedding(text))
);

// 5. Cache embeddings
// Don't regenerate embeddings for the same text
```

## Best Practices

1. **Choose Right Dimensions**: Match your embedding model
2. **Normalize Embeddings**: For consistent similarity scores
3. **Use Appropriate Similarity Metric**: Cosine for most cases
4. **Set numCandidates**: 10-20x your limit for better results
5. **Combine with Filters**: Reduce search space
6. **Cache Embeddings**: Don't regenerate unnecessarily
7. **Batch Operations**: Generate multiple embeddings at once
8. **Monitor Costs**: Embedding API calls cost money
9. **Version Control**: Track embedding model changes
10. **Test Relevance**: Evaluate search quality with test queries

## Common Patterns

### Image Similarity Search

```javascript
// Use CLIP or similar model for image embeddings
const clip = require('@xenova/transformers');

const imageEmbedding = await clip.image_to_vec(imageBuffer);

await images.insertOne({
  filename: "photo.jpg",
  embedding: imageEmbedding
});

// Search similar images
const similar = await images.aggregate([
  {
    $vectorSearch: {
      index: "image_vector_index",
      path: "embedding",
      queryVector: queryImageEmbedding,
      limit: 10
    }
  }
]).toArray();
```

### Recommendation System

```javascript
// Find products similar to what user liked
const userLikedProduct = await products.findOne({ _id: productId });

const recommendations = await products.aggregate([
  {
    $vectorSearch: {
      index: "vector_index",
      path: "embedding",
      queryVector: userLikedProduct.embedding,
      numCandidates: 100,
      limit: 10,
      filter: {
        _id: { $ne: productId },  // Exclude the product itself
        category: userLikedProduct.category
      }
    }
  }
]).toArray();
```

### Multi-lingual Search

```javascript
// Use multilingual embedding model
const { pipeline } = require('@xenova/transformers');

const model = await pipeline(
  'feature-extraction',
  'Xenova/multilingual-e5-base'
);

// Works across languages
const queryEmbedding = await model("search query in English");

// Finds documents in any language
const results = await documents.aggregate([
  {
    $vectorSearch: {
      index: "multilingual_index",
      path: "embedding",
      queryVector: queryEmbedding,
      limit: 10
    }
  }
]).toArray();
```
