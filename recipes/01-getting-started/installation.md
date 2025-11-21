# MongoDB Installation

## Ubuntu/Debian

```bash
# Import MongoDB public GPG key
curl -fsSL https://www.mongodb.org/static/pgp/server-7.0.asc | \
   sudo gpg -o /usr/share/keyrings/mongodb-server-7.0.gpg \
   --dearmor

# Create list file
echo "deb [ arch=amd64,arm64 signed-by=/usr/share/keyrings/mongodb-server-7.0.gpg ] https://repo.mongodb.org/apt/ubuntu jammy/mongodb-org/7.0 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-7.0.list

# Update package database
sudo apt-get update

# Install MongoDB
sudo apt-get install -y mongodb-org

# Start MongoDB
sudo systemctl start mongod

# Enable MongoDB to start on boot
sudo systemctl enable mongod

# Check status
sudo systemctl status mongod
```

## macOS

```bash
# Using Homebrew
brew tap mongodb/brew
brew update
brew install mongodb-community@7.0

# Start MongoDB
brew services start mongodb-community@7.0

# Stop MongoDB
brew services stop mongodb-community@7.0
```

## Windows

1. Download MongoDB installer from https://www.mongodb.com/try/download/community
2. Run the MSI installer
3. Choose "Complete" installation
4. Install MongoDB as a Service
5. Install MongoDB Compass (GUI) if needed

## Docker

```bash
# Pull MongoDB image
docker pull mongo:7.0

# Run MongoDB container
docker run -d \
  --name mongodb \
  -p 27017:27017 \
  -e MONGO_INITDB_ROOT_USERNAME=admin \
  -e MONGO_INITDB_ROOT_PASSWORD=password \
  -v mongodb_data:/data/db \
  mongo:7.0

# Connect to MongoDB
docker exec -it mongodb mongosh -u admin -p password
```

## Verify Installation

```bash
# Check MongoDB version
mongod --version

# Connect to MongoDB shell
mongosh

# In mongosh
db.version()
```

## Common Installation Issues

### Port Already in Use

```bash
# Check what's using port 27017
sudo lsof -i :27017

# Kill the process
sudo kill -9 <PID>
```

### Permission Denied

```bash
# Fix data directory permissions
sudo chown -R mongodb:mongodb /var/lib/mongodb
sudo chown mongodb:mongodb /tmp/mongodb-27017.sock
```

### MongoDB Won't Start

```bash
# Check logs
sudo tail -f /var/log/mongodb/mongod.log

# Check if port is available
netstat -an | grep 27017
```
