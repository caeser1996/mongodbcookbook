# MongoDB with LLMs (Large Language Models)

## Overview

MongoDB is an ideal database for LLM applications because:
- **Vector Storage**: Native support for embeddings via Atlas Vector Search
- **Flexible Schema**: Store varied LLM inputs/outputs
- **Scalability**: Handle large amounts of data
- **Real-time**: Fast retrieval for RAG applications
- **Multi-modal**: Store text, images, audio metadata

## Common LLM + MongoDB Patterns

### 1. Retrieval Augmented Generation (RAG)
### 2. Conversation History Storage
### 3. Semantic Search
### 4. Prompt Management
### 5. LLM Response Caching
### 6. Fine-tuning Data Storage

## RAG (Retrieval Augmented Generation)

### Architecture

```
User Query → Generate Embedding → Vector Search → Retrieve Context → LLM → Response
```

### Complete RAG Implementation

```javascript
const { MongoClient } = require('mongodb');
const { Configuration, OpenAIApi } = require('openai');

class RAGSystem {
  constructor(mongoUri, openaiKey) {
    this.client = new MongoClient(mongoUri);
    this.openai = new OpenAIApi(new Configuration({ apiKey: openaiKey }));
  }

  async initialize() {
    await this.client.connect();
    this.db = this.client.db('knowledge');
    this.documents = this.db.collection('documents');
  }

  async generateEmbedding(text) {
    const response = await this.openai.createEmbedding({
      model: "text-embedding-ada-002",
      input: text
    });
    return response.data.data[0].embedding;
  }

  async indexDocument(document) {
    // Generate embedding for document
    const embedding = await this.generateEmbedding(document.content);

    // Store document with embedding
    await this.documents.insertOne({
      title: document.title,
      content: document.content,
      metadata: document.metadata,
      embedding: embedding,
      createdAt: new Date()
    });
  }

  async retrieveContext(query, limit = 3) {
    // Generate embedding for query
    const queryEmbedding = await this.generateEmbedding(query);

    // Vector search for relevant documents
    const results = await this.documents.aggregate([
      {
        $vectorSearch: {
          index: "vector_index",
          path: "embedding",
          queryVector: queryEmbedding,
          numCandidates: 100,
          limit: limit
        }
      },
      {
        $project: {
          title: 1,
          content: 1,
          metadata: 1,
          score: { $meta: "vectorSearchScore" }
        }
      }
    ]).toArray();

    return results;
  }

  async generateAnswer(question) {
    // 1. Retrieve relevant context
    const relevantDocs = await this.retrieveContext(question);

    // 2. Build context from retrieved documents
    const context = relevantDocs
      .map(doc => `Title: ${doc.title}\nContent: ${doc.content}`)
      .join('\n\n---\n\n');

    // 3. Generate answer using GPT with context
    const response = await this.openai.createChatCompletion({
      model: "gpt-4",
      messages: [
        {
          role: "system",
          content: "You are a helpful assistant. Answer questions based on the provided context. If the context doesn't contain the answer, say so."
        },
        {
          role: "user",
          content: `Context:\n${context}\n\nQuestion: ${question}`
        }
      ],
      temperature: 0.7
    });

    return {
      answer: response.data.choices[0].message.content,
      sources: relevantDocs.map(doc => ({
        title: doc.title,
        score: doc.score
      }))
    };
  }

  async close() {
    await this.client.close();
  }
}

// Usage
async function main() {
  const rag = new RAGSystem(
    process.env.MONGODB_URI,
    process.env.OPENAI_API_KEY
  );

  await rag.initialize();

  // Index documents
  await rag.indexDocument({
    title: "MongoDB Indexes",
    content: "Indexes are special data structures that improve query performance...",
    metadata: { category: "databases" }
  });

  // Ask question
  const result = await rag.generateAnswer("How do indexes improve performance?");
  console.log("Answer:", result.answer);
  console.log("\nSources:");
  result.sources.forEach(source => {
    console.log(`- ${source.title} (relevance: ${source.score})`);
  });

  await rag.close();
}

main();
```

## Conversation History Storage

### Schema Design

```javascript
// Conversation schema
{
  _id: ObjectId("..."),
  sessionId: "user123_session456",
  userId: "user123",
  messages: [
    {
      role: "user",
      content: "What is MongoDB?",
      timestamp: ISODate("2024-01-01T10:00:00Z")
    },
    {
      role: "assistant",
      content: "MongoDB is a NoSQL database...",
      timestamp: ISODate("2024-01-01T10:00:05Z")
    }
  ],
  metadata: {
    model: "gpt-4",
    totalTokens: 150
  },
  createdAt: ISODate("2024-01-01T10:00:00Z"),
  updatedAt: ISODate("2024-01-01T10:00:05Z")
}
```

### Implementation

```javascript
class ConversationManager {
  constructor(client) {
    this.conversations = client.db('chatbot').collection('conversations');
  }

  async startConversation(userId, sessionId) {
    return await this.conversations.insertOne({
      sessionId,
      userId,
      messages: [],
      metadata: {},
      createdAt: new Date(),
      updatedAt: new Date()
    });
  }

  async addMessage(sessionId, role, content) {
    return await this.conversations.updateOne(
      { sessionId },
      {
        $push: {
          messages: {
            role,
            content,
            timestamp: new Date()
          }
        },
        $set: { updatedAt: new Date() }
      }
    );
  }

  async getConversationHistory(sessionId, limit = 10) {
    const conversation = await this.conversations.findOne(
      { sessionId },
      {
        projection: {
          messages: { $slice: -limit }
        }
      }
    );

    return conversation?.messages || [];
  }

  async generateResponse(sessionId, userMessage) {
    // Add user message
    await this.addMessage(sessionId, 'user', userMessage);

    // Get conversation history
    const history = await this.getConversationHistory(sessionId);

    // Build messages for GPT
    const messages = [
      {
        role: 'system',
        content: 'You are a helpful assistant.'
      },
      ...history.map(msg => ({
        role: msg.role,
        content: msg.content
      }))
    ];

    // Generate response
    const response = await openai.createChatCompletion({
      model: 'gpt-4',
      messages
    });

    const assistantMessage = response.data.choices[0].message.content;

    // Save assistant response
    await this.addMessage(sessionId, 'assistant', assistantMessage);

    // Update token usage
    await this.conversations.updateOne(
      { sessionId },
      {
        $set: {
          'metadata.totalTokens': response.data.usage.total_tokens,
          'metadata.model': 'gpt-4'
        }
      }
    );

    return assistantMessage;
  }

  async deleteOldConversations(daysOld = 30) {
    const cutoffDate = new Date();
    cutoffDate.setDate(cutoffDate.getDate() - daysOld);

    return await this.conversations.deleteMany({
      updatedAt: { $lt: cutoffDate }
    });
  }
}

// Usage
const convManager = new ConversationManager(client);

const sessionId = "user123_session456";
await convManager.startConversation("user123", sessionId);

const response = await convManager.generateResponse(
  sessionId,
  "What is MongoDB?"
);
console.log(response);
```

## Prompt Management

```javascript
// Store and version prompts
const prompts = db.collection('prompts');

await prompts.insertOne({
  name: "customer_support_agent",
  version: 1,
  systemPrompt: "You are a helpful customer support agent...",
  template: "Customer question: {question}\n\nContext: {context}",
  parameters: {
    temperature: 0.7,
    max_tokens: 500
  },
  isActive: true,
  createdAt: new Date()
});

// Retrieve active prompt
async function getPrompt(name) {
  return await prompts.findOne({
    name,
    isActive: true
  }, {
    sort: { version: -1 }
  });
}

// Use prompt
const prompt = await getPrompt("customer_support_agent");
const formattedPrompt = prompt.template
  .replace('{question}', userQuestion)
  .replace('{context}', context);
```

## LLM Response Caching

```javascript
// Cache LLM responses to save costs and improve speed
class LLMCache {
  constructor(client) {
    this.cache = client.db('llm').collection('cache');

    // Create index on promptHash and TTL
    this.cache.createIndex({ promptHash: 1 }, { unique: true });
    this.cache.createIndex({ createdAt: 1 }, { expireAfterSeconds: 86400 }); // 24 hours
  }

  async hashPrompt(messages) {
    const crypto = require('crypto');
    const content = JSON.stringify(messages);
    return crypto.createHash('sha256').update(content).digest('hex');
  }

  async get(messages) {
    const hash = await this.hashPrompt(messages);
    const cached = await this.cache.findOne({ promptHash: hash });

    if (cached) {
      console.log('Cache hit!');
      return cached.response;
    }

    return null;
  }

  async set(messages, response) {
    const hash = await this.hashPrompt(messages);

    await this.cache.updateOne(
      { promptHash: hash },
      {
        $set: {
          promptHash: hash,
          messages,
          response,
          createdAt: new Date()
        }
      },
      { upsert: true }
    );
  }

  async generateWithCache(messages) {
    // Check cache first
    const cached = await this.get(messages);
    if (cached) return cached;

    // Generate new response
    const response = await openai.createChatCompletion({
      model: 'gpt-4',
      messages
    });

    const content = response.data.choices[0].message.content;

    // Cache response
    await this.set(messages, content);

    return content;
  }
}

// Usage
const llmCache = new LLMCache(client);

const messages = [
  { role: 'system', content: 'You are a helpful assistant.' },
  { role: 'user', content: 'What is MongoDB?' }
];

const response = await llmCache.generateWithCache(messages);
```

## Semantic Search with LLMs

```javascript
class SemanticSearch {
  constructor(client, openai) {
    this.articles = client.db('content').collection('articles');
    this.openai = openai;
  }

  async search(query, options = {}) {
    const {
      limit = 10,
      filters = {},
      useReranking = true
    } = options;

    // 1. Vector search
    const queryEmbedding = await this.generateEmbedding(query);

    const results = await this.articles.aggregate([
      {
        $vectorSearch: {
          index: "vector_index",
          path: "embedding",
          queryVector: queryEmbedding,
          numCandidates: useReranking ? limit * 5 : limit * 2,
          limit: useReranking ? limit * 5 : limit,
          filter: filters
        }
      },
      {
        $project: {
          title: 1,
          content: 1,
          metadata: 1,
          score: { $meta: "vectorSearchScore" }
        }
      }
    ]).toArray();

    // 2. Optional: LLM reranking for better relevance
    if (useReranking && results.length > 0) {
      const reranked = await this.rerankWithLLM(query, results, limit);
      return reranked;
    }

    return results.slice(0, limit);
  }

  async rerankWithLLM(query, results, limit) {
    const prompt = `
Given the query: "${query}"

Rank the following articles from most to least relevant. Return only the indices (0-${results.length - 1}) in order, comma-separated.

Articles:
${results.map((r, i) => `${i}. ${r.title}\n${r.content.substring(0, 200)}...`).join('\n\n')}

Ranked indices:`;

    const response = await this.openai.createChatCompletion({
      model: 'gpt-4',
      messages: [{ role: 'user', content: prompt }],
      temperature: 0
    });

    const rankedIndices = response.data.choices[0].message.content
      .split(',')
      .map(i => parseInt(i.trim()));

    return rankedIndices
      .slice(0, limit)
      .map(i => results[i])
      .filter(r => r !== undefined);
  }

  async generateEmbedding(text) {
    const response = await this.openai.createEmbedding({
      model: "text-embedding-ada-002",
      input: text
    });
    return response.data.data[0].embedding;
  }
}
```

## Fine-tuning Data Management

```javascript
// Store and manage fine-tuning datasets
class FineTuningDataManager {
  constructor(client) {
    this.trainingData = client.db('ml').collection('training_data');
  }

  async addTrainingExample(example) {
    return await this.trainingData.insertOne({
      messages: example.messages,
      metadata: example.metadata,
      quality: example.quality,
      reviewed: false,
      createdAt: new Date()
    });
  }

  async getTrainingDataset(filters = {}) {
    return await this.trainingData.find({
      reviewed: true,
      quality: { $gte: 4 },
      ...filters
    }).toArray();
  }

  async exportForFineTuning(outputFormat = 'jsonl') {
    const data = await this.getTrainingDataset();

    // Convert to OpenAI fine-tuning format
    const formatted = data.map(item => ({
      messages: item.messages
    }));

    if (outputFormat === 'jsonl') {
      return formatted.map(item => JSON.stringify(item)).join('\n');
    }

    return formatted;
  }

  async reviewExample(id, quality, approved) {
    return await this.trainingData.updateOne(
      { _id: id },
      {
        $set: {
          quality,
          reviewed: approved,
          reviewedAt: new Date()
        }
      }
    );
  }
}

// Usage
const ftManager = new FineTuningDataManager(client);

// Add training example
await ftManager.addTrainingExample({
  messages: [
    { role: 'system', content: 'You are a MongoDB expert.' },
    { role: 'user', content: 'How do I create an index?' },
    { role: 'assistant', content: 'To create an index in MongoDB...' }
  ],
  metadata: { topic: 'indexes' },
  quality: 5
});

// Export for fine-tuning
const trainingData = await ftManager.exportForFineTuning('jsonl');
```

## LangChain Integration

```javascript
const { MongoDBAtlasVectorSearch } = require('langchain/vectorstores/mongodb_atlas');
const { OpenAIEmbeddings } = require('langchain/embeddings/openai');
const { ChatOpenAI } = require('langchain/chat_models/openai');
const { ConversationalRetrievalQAChain } = require('langchain/chains');

// Setup vector store
const vectorStore = new MongoDBAtlasVectorSearch(
  new OpenAIEmbeddings(),
  {
    collection: db.collection('documents'),
    indexName: 'vector_index',
    textKey: 'content',
    embeddingKey: 'embedding'
  }
);

// Create QA chain
const model = new ChatOpenAI({
  modelName: 'gpt-4',
  temperature: 0.7
});

const chain = ConversationalRetrievalQAChain.fromLLM(
  model,
  vectorStore.asRetriever(),
  {
    returnSourceDocuments: true
  }
);

// Ask questions
const result = await chain.call({
  question: "How do I optimize MongoDB queries?",
  chat_history: []
});

console.log(result.text);
console.log('Sources:', result.sourceDocuments);
```

## Cost Tracking

```javascript
// Track LLM API costs
const costs = db.collection('llm_costs');

async function trackUsage(model, tokens, operation) {
  const costPerToken = {
    'gpt-4': { input: 0.00003, output: 0.00006 },
    'gpt-3.5-turbo': { input: 0.0000015, output: 0.000002 },
    'text-embedding-ada-002': { input: 0.0000001, output: 0 }
  };

  const cost = tokens.input * costPerToken[model].input +
               tokens.output * costPerToken[model].output;

  await costs.insertOne({
    model,
    operation,
    tokens,
    cost,
    timestamp: new Date()
  });

  return cost;
}

// Analyze costs
async function getCostReport(startDate, endDate) {
  return await costs.aggregate([
    {
      $match: {
        timestamp: { $gte: startDate, $lte: endDate }
      }
    },
    {
      $group: {
        _id: {
          model: '$model',
          operation: '$operation'
        },
        totalCost: { $sum: '$cost' },
        totalTokens: {
          $sum: { $add: ['$tokens.input', '$tokens.output'] }
        },
        count: { $sum: 1 }
      }
    },
    {
      $sort: { totalCost: -1 }
    }
  ]).toArray();
}
```

## Best Practices

1. **Use Vector Search**: Efficient similarity search for RAG
2. **Cache Responses**: Reduce API costs and latency
3. **Store Conversations**: Enable context-aware responses
4. **Version Prompts**: Track prompt engineering changes
5. **Monitor Costs**: Track token usage and API costs
6. **Implement Rate Limiting**: Prevent API abuse
7. **Handle Errors**: Graceful fallbacks for API failures
8. **Optimize Embeddings**: Batch generation, caching
9. **Security**: Protect API keys, sanitize inputs
10. **Compliance**: Follow data privacy regulations
