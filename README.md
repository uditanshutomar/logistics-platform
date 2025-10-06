# Logistics Automation Platform

A comprehensive, production-ready logistics and supply chain automation platform with AI-powered features, workflow automation, and real-time notifications.

## 🌟 Features

### Core Functionality
- **Customer & Shipment Management** - Track customers, shipments, and delivery status
- **Automated Invoice Pipeline** - Generate invoices, render PDFs, and send emails automatically
- **Knowledge Base with RAG** - Vector search using pgvector and local embeddings
- **LLM Gateway** - AI assistant with tool calling for factual queries and RAG for knowledge
- **Realtime Notifications** - WebSocket-based live updates via Socket.IO
- **Event Audit Trail** - Immutable event log for all entities
- **Workflow Automation** - n8n integration for complex business processes
- **Kaggle Dataset ETL** - Import and refresh data from Kaggle datasets

### Technical Stack
- **Backend**: FastAPI (Python 3.11+), Uvicorn/Gunicorn
- **Database**: PostgreSQL 16 with pgvector extension
- **Workflows**: n8n (self-hosted)
- **Realtime**: Socket.IO for WebSockets
- **Queue/Cache**: Redis
- **PDF**: WeasyPrint microservice
- **Email**: SendGrid (free tier) with SMTP fallback
- **Storage**: Supabase Storage (free) with local filesystem fallback
- **Embeddings**: Local sentence-transformers (all-MiniLM-L6-v2)
- **LLM**: Ollama (local llama3) with OpenAI/Anthropic support
- **Orchestration**: Docker Compose

## 🏗️ Architecture

```
┌─────────────┐     ┌──────────────┐     ┌─────────────┐
│   Client    │────▶│  FastAPI     │────▶│ PostgreSQL  │
│ (Web/Mobile)│     │  + Socket.IO │     │ + pgvector  │
└─────────────┘     └──────────────┘     └─────────────┘
                           │                     │
                           ├─────────────────────┤
                           │                     │
                    ┌──────▼──────┐      ┌──────▼──────┐
                    │   n8n       │      │   Redis     │
                    │ Workflows   │      │   Cache     │
                    └─────────────┘      └─────────────┘
                           │
                    ┌──────▼──────┐
                    │ PDF Service │
                    │ (WeasyPrint)│
                    └─────────────┘
```

## 🚀 Quick Start

### Prerequisites
- Docker & Docker Compose
- Git
- (Optional) Kaggle API credentials for dataset import
- (Optional) SendGrid API key for email
- (Optional) Supabase account for cloud storage

### 1. Clone and Setup

```bash
git clone <repository-url>
cd logistics-platform

# Copy environment file
cp .env.example .env

# Edit .env with your configurations (optional)
nano .env
```

### 2. Start Services

```bash
# Start all services
make up

# Or using docker compose directly
docker compose up --build
```

Services will be available at:
- **API**: http://localhost:8000
- **API Docs**: http://localhost:8000/docs
- **n8n**: http://localhost:5678 (admin/admin)
- **PostgreSQL**: localhost:5432

### 3. Seed Demo Data

```bash
# Wait for services to be ready, then seed data
make seed

# Or manually
docker compose exec api python -m db.seeds.seed_demo
```

This creates:
- 3 users (admin, ops, customer)
- 2 customers
- 3 shipments
- 1 invoice with PDF
- 3 knowledge base documents

### 4. Embed Knowledge Base

```bash
# Generate embeddings for KB documents
curl -X POST http://localhost:8000/v1/kb/embeddings/reindex \
  -H "Authorization: Bearer <admin_token>" \
  -H "Content-Type: application/json"
```

## 📖 Usage Guide

### Authentication

Get a JWT token:

```bash
curl -X POST http://localhost:8000/v1/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "admin@logistics.example.com",
    "password": "admin123"
  }'
```

Response:
```json
{
  "access_token": "eyJ...",
  "token_type": "bearer",
  "expires_in": 2592000
}
```

Use the token in subsequent requests:
```bash
export TOKEN="eyJ..."
curl -H "Authorization: Bearer $TOKEN" http://localhost:8000/v1/users/me
```

### Demo Flow 1: Invoice Pipeline

Complete end-to-end invoice workflow:

```bash
# 1. Create a shipment
curl -X POST http://localhost:8000/v1/shipments \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "customer_id": "<customer_id_from_seed>",
    "origin": "Los Angeles, CA",
    "destination": "New York, NY",
    "carrier": "FedEx",
    "tracking_number": "FDX123456789",
    "status": "delivered",
    "metadata": {"weight_kg": 500}
  }'

# 2. Create invoice for shipment
curl -X POST http://localhost:8000/v1/invoices \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "customer_id": "<customer_id>",
    "shipment_id": "<shipment_id>",
    "items": [
      {
        "sku": "FRT-STD",
        "description": "Standard Freight Charge",
        "qty": 1,
        "unit_price": 1250.00
      }
    ],
    "tax_rate": 0.08
  }'

# 3. Generate PDF
curl -X POST http://localhost:8000/v1/invoices/<invoice_id>/pdf \
  -H "Authorization: Bearer $TOKEN"

# 4. Send email
curl -X POST http://localhost:8000/v1/invoices/<invoice_id>/send \
  -H "Authorization: Bearer $TOKEN"

# 5. Download PDF
curl http://localhost:8000/v1/invoices/<invoice_id>/pdf \
  -H "Authorization: Bearer $TOKEN" \
  --output invoice.pdf
```

### Demo Flow 2: RAG-Powered Q&A

Search knowledge base and get LLM answers:

```bash
# Search KB
curl -X POST http://localhost:8000/v1/kb/search \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "query": "What are the payment terms?",
    "top_k": 3
  }'

# Ask LLM (with RAG)
curl -X POST http://localhost:8000/v1/llm/answer \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "query": "What are the payment terms for Net 30 customers?",
    "include_context": true
  }'

# Ask LLM with tool calling (factual query)
curl -X POST http://localhost:8000/v1/llm/answer \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "query": "What is the status of tracking number FDX123456789?",
    "include_context": false
  }'
```

### Demo Flow 3: Realtime Notifications

Connect to WebSocket for live updates:

```javascript
// In browser or Node.js
import io from 'socket.io-client';

const socket = io('http://localhost:8000', {
  path: '/v1/realtime'
});

socket.on('connect', () => {
  console.log('Connected to realtime server');

  // Subscribe to rooms
  socket.emit('subscribe', {
    rooms: ['ops', 'customer:CUSTOMER_UUID']
  });
});

// Listen for events
socket.on('shipment.updated', (data) => {
  console.log('Shipment updated:', data);
});

socket.on('invoice.created', (data) => {
  console.log('New invoice:', data);
});
```

### Demo Flow 4: Kaggle Dataset Import

Refresh data from Kaggle (requires credentials in .env):

```bash
# Trigger import (admin only)
curl -X POST http://localhost:8000/v1/admin/kaggle/refresh \
  -H "Authorization: Bearer $TOKEN"

# Check logs
docker compose logs -f api
```

## 🔧 Configuration

### Environment Variables

#### Free/Local Defaults (Zero Configuration)
These work out-of-the-box without any API keys:

- **LLM**: Ollama with llama3 (local)
- **Embeddings**: sentence-transformers (local)
- **Storage**: Local filesystem
- **Email**: SMTP (configure your server)
- **PDF**: WeasyPrint (self-hosted)

#### Paid/Cloud Providers (Optional)
Enable premium features by setting:

```bash
# LLM Providers (choose one)
LLM_PROVIDER=openai
OPENAI_API_KEY=sk-...

# OR
LLM_PROVIDER=anthropic
ANTHROPIC_API_KEY=sk-ant-...

# Email (SendGrid free tier: 100 emails/day)
SENDGRID_API_KEY=SG....

# Storage (Supabase free tier: 1GB)
SUPABASE_URL=https://xxx.supabase.co
SUPABASE_SERVICE_ROLE_KEY=eyJ...
SUPABASE_BUCKET=invoices

# Kaggle Dataset Import
KAGGLE_USERNAME=your_username
KAGGLE_KEY=your_key
```

### Provider Comparison

| Feature | Free/Local | Paid/Cloud | Notes |
|---------|-----------|------------|-------|
| **LLM** | Ollama (llama3) | OpenAI GPT-4 / Claude | Local is slower but free |
| **Embeddings** | sentence-transformers | OpenAI Embeddings | Local works great for most use cases |
| **Storage** | Local filesystem | Supabase / S3 / R2 | Local fine for dev, cloud for prod |
| **Email** | SMTP | SendGrid | SendGrid free tier = 100/day |
| **PDF** | Self-hosted WeasyPrint | - | Always self-hosted |

## 🧑‍💻 Development notes

- The project is designed to run reproducibly under Docker Compose. If you run into native build failures when installing Python packages locally, prefer using the Docker Compose environment (recommended) or use Python 3.11 for local development.
- To run the full app for development use:

```bash
cp .env.example .env
docker compose up --build

# then seed demo data (optional)
docker compose exec api python -m db.seeds.seed_demo
```

This avoids issues with native wheels for packages like `pydantic-core`, `psycopg2-binary`, or `torch` on newer local Python versions.

## 🔌 n8n Workflows

### Import Workflows

1. Open n8n at http://localhost:5678
2. Login with `admin` / `admin`
3. Import workflows from `workflows/` directory:
   - `kaggle_import.json` - Weekly data refresh
   - `invoice_pipeline.json` - Auto-invoice on delivery
   - `rag_updater.json` - Add documents to KB
   - `notifications.json` - Event-based alerts

### Workflow: Auto-Invoice on Delivery

Trigger when shipment status = "delivered":

```bash
# Trigger via webhook
curl -X POST http://localhost:5678/webhook/shipment-delivered \
  -H "Content-Type: application/json" \
  -d '{
    "shipment_id": "xxx",
    "customer_id": "yyy",
    "items": [
      {"sku": "FRT-STD", "description": "Freight", "qty": 1, "unit_price": 1000}
    ]
  }'
```

n8n will automatically:
1. Create invoice
2. Generate PDF
3. Send email
4. Wait 7 days
5. Send reminder if unpaid

## 🧪 Testing

```bash
# Run all tests
make test

# Or manually
docker compose exec api pytest tests/ -v

# Run specific test file
docker compose exec api pytest tests/test_invoices.py -v

# With coverage
docker compose exec api pytest --cov=. tests/
```

## 📊 Database

### Migrations

Migrations run automatically on startup. Manual control:

```bash
# Create new migration
docker compose exec api alembic revision --autogenerate -m "description"

# Apply migrations
docker compose exec api alembic upgrade head

# Rollback
docker compose exec api alembic downgrade -1
```

### Direct Database Access

```bash
# PostgreSQL shell
make psql

# Or
docker compose exec postgres psql -U logi -d logi

# Example queries
SELECT * FROM users;
SELECT * FROM invoices ORDER BY created_at DESC LIMIT 5;
SELECT * FROM events WHERE entity_type = 'shipment' LIMIT 10;

# Vector search example
SELECT title, body
FROM kb_docs
JOIN kb_embeddings ON kb_docs.id = kb_embeddings.doc_id
LIMIT 5;
```

## 🎯 API Endpoints

Full API documentation available at: http://localhost:8000/docs

### Key Endpoints

**Authentication**
- `POST /v1/auth/login` - Get JWT token

**Customers**
- `GET /v1/customers` - List customers
- `POST /v1/customers` - Create customer
- `PATCH /v1/customers/{id}` - Update customer

**Shipments**
- `POST /v1/shipments` - Create shipment
- `GET /v1/shipments/{id}` - Get shipment
- `PATCH /v1/shipments/{id}` - Update status/ETA
- `GET /v1/shipments/{id}/timeline` - Event history

**Invoices**
- `POST /v1/invoices` - Create invoice
- `POST /v1/invoices/{id}/pdf` - Generate PDF
- `GET /v1/invoices/{id}/pdf` - Download PDF
- `POST /v1/invoices/{id}/send` - Email invoice

**Knowledge Base**
- `POST /v1/kb/docs` - Add document (auto-embeds)
- `POST /v1/kb/search` - Vector search
- `POST /v1/kb/embeddings/reindex` - Re-embed all (admin)

**LLM Gateway**
- `POST /v1/llm/answer` - Q&A with RAG + tools

**Admin**
- `POST /v1/admin/kaggle/refresh` - Import Kaggle data

**Webhooks**
- `POST /v1/webhooks/vapi` - Vapi.ai call events
- `POST /v1/webhooks/n8n` - n8n event receiver

**Realtime**
- `GET /v1/realtime` - Socket.IO endpoint

## 🔒 Security Features

- **JWT Authentication** - Secure token-based auth
- **Role-Based Access Control** - admin, ops, customer roles
- **Rate Limiting** - 60 req/min per user (configurable)
- **Idempotency Keys** - Prevent duplicate mutations
- **HMAC Webhook Verification** - Validate inbound webhooks
- **CORS** - Configurable origins
- **Input Validation** - Pydantic models

## 🐛 Troubleshooting

### Services won't start

```bash
# Check logs
docker compose logs -f

# Rebuild from scratch
make clean
make up
```

### Database connection errors

```bash
# Wait for Postgres to be ready
docker compose exec postgres pg_isready -U logi

# Check migrations
docker compose exec api alembic current
docker compose exec api alembic upgrade head
```

### Embeddings failing

```bash
# Check model download
docker compose exec api python -c "from sentence_transformers import SentenceTransformer; SentenceTransformer('sentence-transformers/all-MiniLM-L6-v2')"

# Re-download if needed
docker compose build api --no-cache
```

### Ollama model not available

```bash
# Pull llama3 model
make ollama-pull

# Or manually
docker compose exec ollama ollama pull llama3

# Check available models
docker compose exec ollama ollama list
```

## 📁 Project Structure

```
logistics-platform/
├── api/                          # FastAPI application
│   ├── db/                       # Database
│   │   ├── base.py              # SQLAlchemy models
│   │   ├── session.py           # DB session
│   │   ├── migrations/          # Alembic migrations
│   │   └── seeds/               # Demo data
│   ├── routers/                 # API endpoints
│   ├── services/                # Business logic
│   ├── templates/               # Jinja2 templates
│   ├── tests/                   # Pytest tests
│   ├── config.py                # Configuration
│   ├── deps.py                  # Dependencies
│   ├── security.py              # Auth utilities
│   └── main.py                  # FastAPI app
├── pdf-service/                 # WeasyPrint microservice
├── workflows/                   # n8n workflow JSONs
├── data/                        # Persistent data
│   ├── storage/                 # Local file storage
│   └── kaggle/                  # Downloaded datasets
├── docker-compose.yml           # Service orchestration
├── .env.example                 # Environment template
├── Makefile                     # Helper commands
├── openapi.yaml                 # API specification
└── README.md                    # This file
```

## 🚢 Deployment

### Production Checklist

- [ ] Change `SECRET_KEY` and `WEBHOOK_HMAC_SECRET`
- [ ] Set strong passwords for all users
- [ ] Configure cloud storage (Supabase/S3)
- [ ] Set up SendGrid or SMTP for email
- [ ] Configure LLM provider (OpenAI/Anthropic)
- [ ] Enable HTTPS/TLS
- [ ] Set up database backups
- [ ] Configure monitoring (logs, metrics)
- [ ] Restrict CORS origins
- [ ] Set appropriate rate limits
- [ ] Review n8n workflow credentials

### Docker Production

```bash
# Use Gunicorn for production
docker compose -f docker-compose.prod.yml up -d

# Scale workers
docker compose up -d --scale api=4
```

## 📝 License

MIT License - see LICENSE file for details

## 🤝 Contributing

Contributions welcome! Please read CONTRIBUTING.md first.

## 📧 Support

- GitHub Issues: [repository]/issues
- Email: support@logistics.example.com
- Docs: http://localhost:8000/docs

---

**Built with ❤️ using FastAPI, PostgreSQL, pgvector, n8n, and open-source AI**
