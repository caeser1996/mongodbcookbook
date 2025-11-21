# Client-Side Field Level Encryption (CSFLE)

## What is CSFLE?

Client-Side Field Level Encryption (CSFLE) allows you to encrypt sensitive data on the client side before sending it to MongoDB. The database stores encrypted data and cannot decrypt it, ensuring end-to-end encryption.

## Key Concepts

- **Data Encryption Keys (DEK)**: Encrypt your data
- **Customer Master Key (CMK)**: Encrypts the DEKs
- **Key Management Service (KMS)**: Stores and manages CMKs
- **Key Vault**: MongoDB collection storing encrypted DEKs

## Supported KMS Providers

- AWS KMS
- Azure Key Vault
- Google Cloud KMS
- Local Key Provider (development only)

## Setup CSFLE with Local Key Provider

### Node.js Implementation

```javascript
const { MongoClient, Binary } = require('mongodb');
const crypto = require('crypto');

// Generate a local master key (96 bytes)
const localMasterKey = crypto.randomBytes(96);

// KMS providers configuration
const kmsProviders = {
  local: {
    key: localMasterKey
  }
};

// Key vault namespace
const keyVaultNamespace = 'encryption.__keyVault';

// Auto encryption options
const autoEncryptionOpts = {
  keyVaultNamespace,
  kmsProviders,
  schemaMap: {
    'myDatabase.users': {
      bsonType: 'object',
      properties: {
        ssn: {
          encrypt: {
            bsonType: 'string',
            algorithm: 'AEAD_AES_256_CBC_HMAC_SHA_512-Deterministic',
            keyId: [dataEncryptionKey]  // Will be set after creating DEK
          }
        },
        creditCard: {
          encrypt: {
            bsonType: 'string',
            algorithm: 'AEAD_AES_256_CBC_HMAC_SHA_512-Random'
          }
        }
      }
    }
  }
};

// Connect with encryption
const client = new MongoClient(uri, {
  autoEncryption: autoEncryptionOpts
});

await client.connect();
```

### Create Data Encryption Key

```javascript
const { ClientEncryption } = require('mongodb');

// Setup client encryption
const encryption = new ClientEncryption(client, {
  keyVaultNamespace,
  kmsProviders
});

// Create a data encryption key
const dataEncryptionKey = await encryption.createDataKey('local', {
  keyAltNames: ['myDataKey']
});

console.log('Data Encryption Key ID:', dataEncryptionKey.toString('base64'));
```

### Insert Encrypted Data

```javascript
const db = client.db('myDatabase');
const users = db.collection('users');

// Data is automatically encrypted based on schema
await users.insertOne({
  name: 'John Doe',
  email: 'john@example.com',
  ssn: '123-45-6789',        // Encrypted deterministically
  creditCard: '4111-1111-1111-1111'  // Encrypted randomly
});

// When querying, CSFLE automatically decrypts
const user = await users.findOne({ name: 'John Doe' });
console.log(user.ssn);  // Decrypted: '123-45-6789'
```

## Encryption Algorithms

### Deterministic Encryption

- Same plaintext always produces same ciphertext
- Allows equality queries
- Use for fields you need to query

```javascript
{
  encrypt: {
    bsonType: 'string',
    algorithm: 'AEAD_AES_256_CBC_HMAC_SHA_512-Deterministic',
    keyId: [dataEncryptionKey]
  }
}
```

### Random Encryption

- Same plaintext produces different ciphertext each time
- More secure, but cannot query
- Use for highly sensitive data

```javascript
{
  encrypt: {
    bsonType: 'string',
    algorithm: 'AEAD_AES_256_CBC_HMAC_SHA_512-Random',
    keyId: [dataEncryptionKey]
  }
}
```

## Explicit Encryption

### Manual Encryption

```javascript
const { ClientEncryption } = require('mongodb');

const encryption = new ClientEncryption(client, {
  keyVaultNamespace,
  kmsProviders
});

// Encrypt a value
const encryptedValue = await encryption.encrypt('sensitive-data', {
  algorithm: 'AEAD_AES_256_CBC_HMAC_SHA_512-Deterministic',
  keyId: dataEncryptionKey
});

// Insert with encrypted value
await collection.insertOne({
  name: 'John',
  secretField: encryptedValue
});

// Decrypt a value
const decryptedValue = await encryption.decrypt(encryptedValue);
console.log(decryptedValue);  // 'sensitive-data'
```

## AWS KMS Integration

```javascript
const kmsProviders = {
  aws: {
    accessKeyId: process.env.AWS_ACCESS_KEY_ID,
    secretAccessKey: process.env.AWS_SECRET_ACCESS_KEY
  }
};

const masterKey = {
  key: process.env.AWS_KMS_KEY_ARN,
  region: 'us-east-1'
};

// Create data encryption key with AWS KMS
const encryption = new ClientEncryption(client, {
  keyVaultNamespace,
  kmsProviders
});

const dataKey = await encryption.createDataKey('aws', {
  masterKey,
  keyAltNames: ['aws-dek-1']
});
```

## Azure Key Vault Integration

```javascript
const kmsProviders = {
  azure: {
    tenantId: process.env.AZURE_TENANT_ID,
    clientId: process.env.AZURE_CLIENT_ID,
    clientSecret: process.env.AZURE_CLIENT_SECRET
  }
};

const masterKey = {
  keyVaultEndpoint: process.env.AZURE_KEY_VAULT_ENDPOINT,
  keyName: process.env.AZURE_KEY_NAME
};

const dataKey = await encryption.createDataKey('azure', {
  masterKey,
  keyAltNames: ['azure-dek-1']
});
```

## GCP KMS Integration

```javascript
const kmsProviders = {
  gcp: {
    email: process.env.GCP_EMAIL,
    privateKey: process.env.GCP_PRIVATE_KEY
  }
};

const masterKey = {
  projectId: process.env.GCP_PROJECT_ID,
  location: 'global',
  keyRing: process.env.GCP_KEY_RING,
  keyName: process.env.GCP_KEY_NAME
};

const dataKey = await encryption.createDataKey('gcp', {
  masterKey,
  keyAltNames: ['gcp-dek-1']
});
```

## Query Encrypted Fields

### Deterministic Encryption (Queryable)

```javascript
// Can query deterministically encrypted fields
const user = await users.findOne({ ssn: '123-45-6789' });

// Automatically decrypted in result
console.log(user.ssn);  // '123-45-6789'
```

### Random Encryption (Not Queryable)

```javascript
// Cannot query randomly encrypted fields
// This will NOT work:
const user = await users.findOne({ creditCard: '4111-1111-1111-1111' });

// Must retrieve and decrypt manually
const users = await users.find({ name: 'John Doe' }).toArray();
users.forEach(user => {
  console.log(user.creditCard);  // Automatically decrypted
});
```

## Schema Validation with Encryption

```javascript
const encryptedFieldsMap = {
  'myDatabase.patients': {
    fields: [
      {
        path: 'ssn',
        bsonType: 'string',
        keyId: dataEncryptionKey,
        queries: { queryType: 'equality' }  // Queryable Encryption
      },
      {
        path: 'medicalRecord',
        bsonType: 'string',
        keyId: dataEncryptionKey
      }
    ]
  }
};

const client = new MongoClient(uri, {
  autoEncryption: {
    keyVaultNamespace,
    kmsProviders,
    encryptedFieldsMap
  }
});
```

## Queryable Encryption (MongoDB 6.0+)

Allows querying encrypted data while maintaining privacy.

```javascript
// Create encrypted collection
await db.createCollection('patients', {
  encryptedFields: {
    fields: [
      {
        path: 'ssn',
        bsonType: 'string',
        keyId: dataEncryptionKey,
        queries: { queryType: 'equality' }
      },
      {
        path: 'bloodType',
        bsonType: 'string',
        keyId: dataEncryptionKey,
        queries: { queryType: 'equality' }
      }
    ]
  }
});

// Query encrypted fields
const patients = await db.collection('patients').find({
  ssn: '123-45-6789',
  bloodType: 'O+'
}).toArray();
```

## Key Rotation

```javascript
const { ClientEncryption } = require('mongodb');

const encryption = new ClientEncryption(client, {
  keyVaultNamespace,
  kmsProviders
});

// Create new data encryption key
const newDataKey = await encryption.createDataKey('local', {
  keyAltNames: ['myNewDataKey']
});

// Rewrap DEK with new CMK
await encryption.rewrapManyDataKey(
  { keyAltName: 'myDataKey' },
  {
    provider: 'local',
    masterKey: newLocalMasterKey
  }
);
```

## Python Implementation

```python
from pymongo import MongoClient
from pymongo.encryption import ClientEncryption
from pymongo.encryption_options import AutoEncryptionOpts
import os

# Local master key (96 bytes)
local_master_key = os.urandom(96)

kms_providers = {
    "local": {
        "key": local_master_key
    }
}

# Key vault
key_vault_namespace = "encryption.__keyVault"

# Create encryption client
key_vault_client = MongoClient()
client_encryption = ClientEncryption(
    kms_providers,
    key_vault_namespace,
    key_vault_client,
    codec_options=None
)

# Create data encryption key
data_key_id = client_encryption.create_data_key(
    "local",
    key_alt_names=["python_data_key"]
)

# Schema map
schema_map = {
    "myDatabase.users": {
        "bsonType": "object",
        "properties": {
            "ssn": {
                "encrypt": {
                    "bsonType": "string",
                    "algorithm": "AEAD_AES_256_CBC_HMAC_SHA_512-Deterministic",
                    "keyId": [data_key_id]
                }
            }
        }
    }
}

# Connect with auto encryption
auto_encryption_opts = AutoEncryptionOpts(
    kms_providers,
    key_vault_namespace,
    schema_map=schema_map
)

client = MongoClient(auto_encryption_opts=auto_encryption_opts)
db = client.myDatabase

# Insert encrypted data
db.users.insert_one({
    "name": "John Doe",
    "ssn": "123-45-6789"  # Automatically encrypted
})

# Query - automatically decrypted
user = db.users.find_one({"ssn": "123-45-6789"})
print(user["ssn"])  # Decrypted value
```

## Best Practices

1. **Use Cloud KMS in Production**: Never use local key provider in production
2. **Separate Key Vault**: Store key vault in separate database/cluster
3. **Key Rotation**: Regularly rotate encryption keys
4. **Least Privilege**: Limit access to key vault and KMS
5. **Backup Keys**: Secure backup of master keys
6. **Monitor Access**: Audit key access and usage
7. **Use Deterministic for Queries**: Only when you need to query encrypted fields
8. **Random for Sensitive Data**: Use random encryption for highly sensitive data
9. **Test Thoroughly**: Test encryption/decryption in all scenarios
10. **Documentation**: Document which fields are encrypted and with which keys

## Security Considerations

- Encryption keys never leave the client
- MongoDB cannot decrypt data
- Protect master keys and DEKs
- Use RBAC to control key vault access
- Enable audit logging for encryption operations
- Regular security audits
- Compliance with regulations (GDPR, HIPAA, etc.)

## Common Use Cases

1. **Healthcare**: Encrypt patient records (HIPAA compliance)
2. **Financial**: Encrypt credit card numbers, SSNs
3. **PII Protection**: Encrypt personally identifiable information
4. **Compliance**: Meet regulatory requirements
5. **Multi-tenant**: Encrypt tenant-specific data
