# Qdrant Vector Database Setup

A Docker Compose configuration for running [Qdrant](https://qdrant.tech/), a high-performance vector database engine for similarity search and AI applications.

## 📋 Prerequisites

Before you begin, ensure you have the following installed:

- **Docker** (v20.10 or higher)
- **Docker Compose** (v2.0 or higher)
- **curl** (for health checks and API testing)

To verify your installation:
```bash
docker --version
docker-compose --version
```

## 🚀 Quick Start

### 1. Clone the Repository
```bash
git clone <repository-url>
cd Qdrant
```

### 2. Configure Environment Variables

Copy the example configuration:
```bash
cp .env.example .env
```

Generate a strong API key:
```bash
openssl rand -base64 32
```

Edit `.env` and replace the placeholder with your generated key:
```bash
nano .env
# or use your preferred editor
```

Your `.env` file should look like:
```env
QDRANT_API_KEY=your_generated_secure_key_here
```

### 3. Start Qdrant

```bash
docker-compose up -d
```

This will:
- Pull the latest Qdrant image
- Start the Qdrant container
- Create a persistent storage volume
- Expose REST API on port `6333`
- Expose gRPC API on port `6334`

### 4. Verify the Setup

Check if Qdrant is running:
```bash
curl -H "Authorization: Bearer YOUR_API_KEY" http://localhost:6333/healthz
```

Expected response:
```
{"status":"ok"}
```

## 📝 Configuration

### Environment Variables

The setup uses the following environment variable (define in `.env`):

| Variable | Description | Default |
|----------|-------------|---------|
| `QDRANT_API_KEY` | Secure API key for authentication | Required - generate with `openssl rand -base64 32` |
| `QDRANT__LOG_LEVEL` | Logging level (DEBUG, INFO, WARN, ERROR) | INFO |

### Docker Compose Services

**qdrant:**
- **Image:** `qdrant/qdrant:latest`
- **Container Name:** `qdrant`
- **Restart Policy:** `unless-stopped` (auto-restarts on failure)
- **REST API Port:** `6333`
- **gRPC API Port:** `6334`
- **Data Volume:** `./qdrant_storage` (persistent storage)
- **Health Check:** Every 30 seconds with 3 retry attempts

## 📖 API Usage Examples

### REST API

**Health Check:**
```bash
curl -H "Authorization: Bearer YOUR_API_KEY" http://localhost:6333/healthz
```

**List Collections:**
```bash
curl -H "Authorization: Bearer YOUR_API_KEY" http://localhost:6333/collections
```

## 📊 Data Persistence

Your Qdrant data is stored in the `./qdrant_storage` directory:
- Persists across container restarts
- Mounted as a Docker volume
- Ignored by git (see `.gitignore`)
- Safe to backup this directory for disaster recovery

**Backup your data:**
```bash
tar -czf qdrant_storage_backup.tar.gz qdrant_storage/
```

## 🐛 Troubleshooting

### Container won't start
```bash
docker-compose logs qdrant
```
Check logs for specific error messages.

### API Key authentication fails
- Verify the API key in `.env` file
- Ensure the Bearer token is correctly formatted in the Authorization header
- Check that the key doesn't contain special characters that need escaping

### Port already in use
If ports 6333 or 6334 are already in use, modify the `docker-compose.yml`:
```yaml
ports:
  - "16333:6333"  # Changed from 6333
  - "16334:6334"  # Changed from 6334
```

### Health check fails
```bash
curl http://localhost:6333/healthz
```
This should return `{"status":"ok"}` without authentication if the container is healthy.

### Persistent storage issues
Ensure the `qdrant_storage` directory exists and has proper permissions:
```bash
mkdir -p qdrant_storage
chmod 755 qdrant_storage
```

## 📝 License

This Docker Compose configuration is provided as-is. See Qdrant's [license](https://github.com/qdrant/qdrant/blob/master/LICENSE) for terms.
