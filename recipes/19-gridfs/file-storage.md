# GridFS - File Storage in MongoDB

## What is GridFS?

GridFS is a specification for storing large files in MongoDB. It divides files into chunks (typically 255KB) and stores them in two collections:
- **fs.files**: File metadata
- **fs.chunks**: File data chunks

## When to Use GridFS

### Use GridFS When:
- File size > 16MB (document size limit)
- Storing large files (videos, images, PDFs)
- Need to access portions of files without loading entire file
- Want to leverage MongoDB's replication and sharding
- Need file versioning

### Don't Use GridFS When:
- Files are small (<16MB) - use BSON binary type instead
- Need filesystem-level access
- Require atomic updates across file content and metadata
- High performance file access needed - use CDN/S3 instead

## Basic Operations

### Node.js

#### Upload File

```javascript
const { MongoClient, GridFSBucket } = require('mongodb');
const fs = require('fs');

async function uploadFile(filePath, filename) {
  const client = new MongoClient('mongodb://localhost:27017');
  await client.connect();

  const db = client.db('myDB');
  const bucket = new GridFSBucket(db);

  // Create upload stream
  const uploadStream = bucket.openUploadStream(filename, {
    metadata: {
      uploadedBy: 'user123',
      uploadDate: new Date(),
      fileType: 'application/pdf'
    }
  });

  // Pipe file to GridFS
  fs.createReadStream(filePath)
    .pipe(uploadStream)
    .on('finish', () => {
      console.log('Upload complete!');
      console.log('File ID:', uploadStream.id);
      client.close();
    })
    .on('error', (error) => {
      console.error('Upload failed:', error);
      client.close();
    });
}

uploadFile('./document.pdf', 'document.pdf');
```

#### Download File

```javascript
async function downloadFile(fileId, downloadPath) {
  const client = new MongoClient('mongodb://localhost:27017');
  await client.connect();

  const db = client.db('myDB');
  const bucket = new GridFSBucket(db);

  // Create download stream
  const downloadStream = bucket.openDownloadStream(fileId);

  // Pipe to file
  downloadStream
    .pipe(fs.createWriteStream(downloadPath))
    .on('finish', () => {
      console.log('Download complete!');
      client.close();
    })
    .on('error', (error) => {
      console.error('Download failed:', error);
      client.close();
    });
}

downloadFile(ObjectId('...'), './downloaded.pdf');
```

#### Download by Filename

```javascript
async function downloadByFilename(filename, downloadPath) {
  const client = new MongoClient('mongodb://localhost:27017');
  await client.connect();

  const db = client.db('myDB');
  const bucket = new GridFSBucket(db);

  bucket.openDownloadStreamByName(filename)
    .pipe(fs.createWriteStream(downloadPath))
    .on('finish', () => {
      console.log('Download complete!');
      client.close();
    });
}
```

#### Delete File

```javascript
async function deleteFile(fileId) {
  const client = new MongoClient('mongodb://localhost:27017');
  await client.connect();

  const db = client.db('myDB');
  const bucket = new GridFSBucket(db);

  try {
    await bucket.delete(fileId);
    console.log('File deleted');
  } catch (error) {
    console.error('Delete failed:', error);
  } finally {
    await client.close();
  }
}
```

### Python

#### Upload File

```python
from pymongo import MongoClient
import gridfs

client = MongoClient('mongodb://localhost:27017')
db = client.myDB
fs = gridfs.GridFS(db)

# Upload file
with open('document.pdf', 'rb') as f:
    file_id = fs.put(
        f,
        filename='document.pdf',
        metadata={
            'uploadedBy': 'user123',
            'fileType': 'application/pdf'
        }
    )
    print(f'File uploaded with ID: {file_id}')
```

#### Download File

```python
# Download by ID
file_data = fs.get(file_id)
with open('downloaded.pdf', 'wb') as f:
    f.write(file_data.read())

# Download by filename
file_data = fs.get_last_version('document.pdf')
with open('downloaded.pdf', 'wb') as f:
    f.write(file_data.read())
```

#### Delete File

```python
fs.delete(file_id)
```

## File Metadata

### Query Files

```javascript
// List all files
const files = await db.collection('fs.files').find().toArray();

// Find by filename
const file = await db.collection('fs.files').findOne({
  filename: 'document.pdf'
});

// Find by metadata
const files = await db.collection('fs.files').find({
  'metadata.uploadedBy': 'user123',
  'metadata.fileType': 'application/pdf'
}).toArray();

// File metadata structure:
{
  _id: ObjectId('...'),
  length: 1048576,        // File size in bytes
  chunkSize: 261120,      // Chunk size (default 255KB)
  uploadDate: ISODate('...'),
  filename: 'document.pdf',
  metadata: {
    uploadedBy: 'user123',
    fileType: 'application/pdf'
  },
  md5: 'a1b2c3d4...'     // MD5 hash (deprecated)
}
```

## Advanced Features

### Custom Chunk Size

```javascript
const bucket = new GridFSBucket(db, {
  bucketName: 'myFiles',
  chunkSizeBytes: 1024 * 1024  // 1MB chunks
});
```

### Streaming Upload from Buffer

```javascript
const buffer = Buffer.from('Hello, World!');
const readable = require('stream').Readable.from(buffer);

const uploadStream = bucket.openUploadStream('hello.txt');
readable.pipe(uploadStream);
```

### Partial File Downloads

```javascript
// Download specific byte range
const downloadStream = bucket.openDownloadStream(fileId, {
  start: 1024,      // Start byte
  end: 2048         // End byte
});

downloadStream.pipe(response);  // Stream to HTTP response
```

### File Versioning

```javascript
// Upload new version
const uploadStream = bucket.openUploadStream('document.pdf', {
  metadata: {
    version: 2,
    previousVersion: previousFileId
  }
});

// Get latest version
const latestFile = await db.collection('fs.files')
  .find({ filename: 'document.pdf' })
  .sort({ uploadDate: -1 })
  .limit(1)
  .toArray();

// Get all versions
const versions = await db.collection('fs.files')
  .find({ filename: 'document.pdf' })
  .sort({ uploadDate: -1 })
  .toArray();
```

## Real-World Examples

### 1. Image Upload Service

```javascript
const multer = require('multer');
const sharp = require('sharp');

// Express endpoint
app.post('/upload/image', multer().single('image'), async (req, res) => {
  try {
    const client = new MongoClient(uri);
    await client.connect();
    const bucket = new GridFSBucket(client.db('images'));

    // Original image
    const originalStream = bucket.openUploadStream(req.file.originalname, {
      metadata: {
        uploadedBy: req.user.id,
        mimeType: req.file.mimetype,
        size: req.file.size
      }
    });

    req.file.buffer.pipe(originalStream);

    // Create thumbnail
    const thumbnail = await sharp(req.file.buffer)
      .resize(200, 200)
      .toBuffer();

    const thumbStream = bucket.openUploadStream(
      `thumb_${req.file.originalname}`,
      {
        metadata: {
          type: 'thumbnail',
          originalId: originalStream.id
        }
      }
    );

    thumbStream.end(thumbnail);

    res.json({
      originalId: originalStream.id,
      thumbnailId: thumbStream.id
    });

  } catch (error) {
    res.status(500).json({ error: error.message });
  }
});

// Download endpoint
app.get('/images/:id', async (req, res) => {
  const client = new MongoClient(uri);
  await client.connect();
  const bucket = new GridFSBucket(client.db('images'));

  // Get file metadata
  const file = await client.db('images')
    .collection('fs.files')
    .findOne({ _id: ObjectId(req.params.id) });

  if (!file) {
    return res.status(404).send('File not found');
  }

  // Set headers
  res.set('Content-Type', file.metadata.mimeType);
  res.set('Content-Length', file.length);

  // Stream file
  bucket.openDownloadStream(ObjectId(req.params.id))
    .pipe(res);
});
```

### 2. Video Streaming

```javascript
app.get('/videos/:id', async (req, res) => {
  const client = new MongoClient(uri);
  await client.connect();
  const bucket = new GridFSBucket(client.db('videos'));

  const file = await client.db('videos')
    .collection('fs.files')
    .findOne({ _id: ObjectId(req.params.id) });

  if (!file) {
    return res.status(404).send('Video not found');
  }

  const range = req.headers.range;

  if (!range) {
    // No range, send entire file
    res.set('Content-Type', 'video/mp4');
    res.set('Content-Length', file.length);

    bucket.openDownloadStream(file._id).pipe(res);
  } else {
    // Range request for video seeking
    const parts = range.replace(/bytes=/, '').split('-');
    const start = parseInt(parts[0], 10);
    const end = parts[1] ? parseInt(parts[1], 10) : file.length - 1;
    const chunkSize = (end - start) + 1;

    res.writeHead(206, {
      'Content-Range': `bytes ${start}-${end}/${file.length}`,
      'Accept-Ranges': 'bytes',
      'Content-Length': chunkSize,
      'Content-Type': 'video/mp4'
    });

    bucket.openDownloadStream(file._id, { start, end })
      .pipe(res);
  }
});
```

### 3. PDF Document Management

```javascript
async function uploadPDF(filePath, metadata) {
  const client = new MongoClient(uri);
  await client.connect();
  const bucket = new GridFSBucket(client.db('documents'));

  return new Promise((resolve, reject) => {
    const uploadStream = bucket.openUploadStream(
      path.basename(filePath),
      {
        metadata: {
          ...metadata,
          uploadDate: new Date(),
          fileType: 'application/pdf'
        }
      }
    );

    fs.createReadStream(filePath)
      .pipe(uploadStream)
      .on('finish', () => {
        resolve(uploadStream.id);
      })
      .on('error', reject);
  });
}

// Search documents
async function searchDocuments(query) {
  const client = new MongoClient(uri);
  await client.connect();

  return await client.db('documents')
    .collection('fs.files')
    .find({
      $or: [
        { filename: { $regex: query, $options: 'i' } },
        { 'metadata.title': { $regex: query, $options: 'i' } },
        { 'metadata.tags': query }
      ]
    })
    .toArray();
}
```

## Performance Optimization

### 1. Create Indexes

```javascript
// Index on filename
db.fs.files.createIndex({ filename: 1 });

// Index on metadata
db.fs.files.createIndex({ 'metadata.uploadedBy': 1 });
db.fs.files.createIndex({ 'metadata.fileType': 1 });

// Compound index
db.fs.files.createIndex({
  filename: 1,
  uploadDate: -1
});

// Index on chunks (already created by default)
db.fs.chunks.getIndexes();
// { files_id: 1, n: 1 }
```

### 2. Use CDN for Frequently Accessed Files

```javascript
// Upload to both GridFS and CDN
async function uploadWithCDN(filePath, filename) {
  // Upload to GridFS
  const fileId = await uploadToGridFS(filePath, filename);

  // Upload to CDN (S3, Cloudinary, etc.)
  const cdnUrl = await uploadToCDN(filePath, filename);

  // Save CDN URL in metadata
  await db.collection('fs.files').updateOne(
    { _id: fileId },
    {
      $set: {
        'metadata.cdnUrl': cdnUrl,
        'metadata.cached': true
      }
    }
  );

  return { fileId, cdnUrl };
}

// Serve from CDN if available
async function serveFile(fileId, res) {
  const file = await db.collection('fs.files').findOne({ _id: fileId });

  if (file.metadata.cdnUrl) {
    // Redirect to CDN
    res.redirect(file.metadata.cdnUrl);
  } else {
    // Serve from GridFS
    bucket.openDownloadStream(fileId).pipe(res);
  }
}
```

### 3. Cleanup Old Files

```javascript
// Delete files older than 30 days
const thirtyDaysAgo = new Date();
thirtyDaysAgo.setDate(thirtyDaysAgo.getDate() - 30);

const oldFiles = await db.collection('fs.files').find({
  uploadDate: { $lt: thirtyDaysAgo }
}).toArray();

for (const file of oldFiles) {
  await bucket.delete(file._id);
}

// Or use TTL index
db.fs.files.createIndex(
  { uploadDate: 1 },
  { expireAfterSeconds: 2592000 }  // 30 days
);
```

## Sharding GridFS

```javascript
// Enable sharding on database
sh.enableSharding("myDB");

// Shard fs.chunks collection
sh.shardCollection(
  "myDB.fs.chunks",
  { files_id: 1, n: 1 }
);

// fs.files usually doesn't need sharding (small collection)
```

## Best Practices

1. **Use appropriate chunk size**: Default 255KB works for most cases
2. **Create indexes on metadata**: For fast file lookups
3. **Store frequently accessed files in CDN**: Reduce database load
4. **Implement cleanup**: Delete old/unused files
5. **Use streaming**: Don't load entire files into memory
6. **Validate file types**: Check MIME types on upload
7. **Set size limits**: Prevent abuse
8. **Monitor storage**: Track GridFS storage usage
9. **Consider alternatives**: S3/Cloudinary for large scale
10. **Use transactions**: For atomic operations with metadata

## Monitoring

```javascript
// Check GridFS storage usage
db.fs.files.stats();
db.fs.chunks.stats();

// Total storage
const stats = db.fs.files.stats();
const totalSize = stats.size + db.fs.chunks.stats().size;
console.log(`Total GridFS storage: ${totalSize / 1024 / 1024} MB`);

// File count by type
db.fs.files.aggregate([
  {
    $group: {
      _id: '$metadata.fileType',
      count: { $sum: 1 },
      totalSize: { $sum: '$length' }
    }
  },
  {
    $sort: { totalSize: -1 }
  }
]);
```

## Alternatives to GridFS

### When to Use Alternatives:

- **S3/Azure Blob/GCS**: Better for large-scale file storage, CDN integration
- **Cloudinary**: Image/video management with transformations
- **BSON Binary**: Files < 16MB that fit in document
- **File system + MongoDB metadata**: Simple file storage with metadata in MongoDB

```javascript
// Example: Store file path instead of file content
{
  _id: ObjectId('...'),
  filename: 'document.pdf',
  filePath: '/uploads/2024/01/document.pdf',
  mimeType: 'application/pdf',
  size: 1048576,
  uploadedBy: 'user123',
  uploadDate: ISODate('...')
}
```
