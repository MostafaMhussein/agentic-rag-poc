# 🤖 Agentic RAG POC

[![CrewAI](https://img.shields.io/badge/CrewAI-%F0%9F%9A%A2-blue?style=for-the-badge&logo=docker&logoColor=white)](https://crewai.com)
[![LlamaIndex](https://img.shields.io/badge/LlamaIndex-%F0%9F%A6%99-green?style=for-the-badge&logo=python&logoColor=white)](https://llamaindex.ai)
[![Ollama](https://img.shields.io/badge/Ollama-%F0%9F%A6%99-orange?style=for-the-badge&logo=llama&logoColor=white)](https://ollama.ai)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-%F0%9F%90%98-blue?style=for-the-badge&logo=postgresql&logoColor=white)](https://postgresql.org)
[![Docker](https://img.shields.io/badge/Docker-%F0%9F%90%B3-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://docker.com)

**🎯 An intelligent agentic RAG system with multi-agent workflows, powered by CrewAI and local LLMs**

---

## 🌟 Features

| Feature | Description |
|---------|-------------|
| 🧠 **Multi-Agent Workflow** | Specialized agents for research & synthesis using CrewAI |
| 🦙 **Local LLM Integration** | Ollama with Gemma 3 (131K context window) |
| 🎯 **Contextual RAG** | AI-generated context for each document chunk |
| 📊 **Smart Document Processing** | PDF/DOCX parsing with Docling |
| 🚀 **Vector Search** | PostgreSQL + pgvector for fast retrieval |
| 💬 **OpenWebUI Integration** | Beautiful chat interface |
| 🔗 **OpenAI-Compatible API** | Standard REST endpoints |
| 📈 **RAGAS Evaluation** | Quality metrics for RAG performance |
| 🐦 **Phoenix Observability** | Request tracing and monitoring |

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        User Interface                           │
│                    (OpenWebUI / API Client)                     │
└─────────────────────────────┬───────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                      FastAPI Server                             │
│                (OpenAI-Compatible Endpoints)                    │
└─────────────────────────────┬───────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                     CrewAI Orchestrator                         │
│  ┌─────────────────────┐    ┌─────────────────────┐            │
│  │  Document Researcher │───▶│  Insight Synthesizer │           │
│  │  - Vector Search     │    │  - Response Generation│          │
│  │  - Hybrid Retrieval  │    │  - Source Attribution │          │
│  └─────────────────────┘    └─────────────────────┘            │
└─────────────────────────────┬───────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                     Retrieval Layer                             │
│  ┌─────────────────┐  ┌─────────────────┐  ┌────────────────┐  │
│  │ PostgreSQL +    │  │ Ollama LLM      │  │ Ollama         │  │
│  │ pgvector        │  │ (Gemma 3)       │  │ Embeddings     │  │
│  │ 768-dim vectors │  │ 131K context    │  │ nomic-embed    │  │
│  └─────────────────┘  └─────────────────┘  └────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
```

---

## 📋 Prerequisites

| Component | Requirement |
|-----------|-------------|
| 🐳 Docker | Docker & Docker Compose |
| 🦙 Ollama | Local LLM inference |
| 🐍 Python | 3.10+ (for local development) |
| 💻 System | 8GB+ RAM, 50GB+ disk |

---

## ⚡ Quick Start

### 1️⃣ Setup Ollama

```bash
# Install Ollama (macOS/Linux)
curl -fsSL https://ollama.ai/install.sh | sh

# Pull required models
ollama pull gemma3:4b
ollama pull nomic-embed-text

# Start Ollama with network access
OLLAMA_HOST=0.0.0.0 ollama serve
```

### 2️⃣ Clone & Configure

```bash
# Clone repository
git clone https://github.com/yourusername/agentic-rag-poc.git
cd agentic-rag-poc

# Copy environment file
cp .env.example .env
```

### 3️⃣ Deploy with Docker

```bash
# Start PostgreSQL and RAG API
docker-compose up -d

# Optional: Add Phoenix observability
docker-compose --profile observability up -d

# Optional: Add OpenWebUI
docker-compose --profile webui up -d
```

### 4️⃣ Ingest Documents

```bash
# Place documents in data/raw/
cp your-documents/*.pdf data/raw/

# Run document ingestion (local Python)
pip install -r requirements.txt
python src/data_ingestion/ingestion_docling.py
python src/data_ingestion/ingest_contextual_rag.py
```

### 5️⃣ Access Applications

| Service | URL | Description |
|---------|-----|-------------|
| 🌐 OpenWebUI | http://localhost:3000 | Chat interface |
| ⚡ RAG API | http://localhost:8000 | API endpoints |
| 📊 Phoenix | http://localhost:6006 | Tracing & monitoring |

---

## 📖 Usage

### Via OpenWebUI

1. Open http://localhost:3000
2. Go to **Settings** → **Connections** → **OpenAI API**
3. Set API Base URL: `http://rag-api:8000/v1`
4. Leave API Key empty
5. Select "crew-ai-rag" model and start chatting!

### Via API

```bash
# List models
curl http://localhost:8000/v1/models

# Chat completion
curl -X POST http://localhost:8000/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "crew-ai-rag",
    "messages": [
      {"role": "user", "content": "What are the key procurement requirements?"}
    ]
  }'
```

### Via CLI

```bash
# Interactive mode
python main.py

# Single query
python main.py "What are the HR policies?"

# Simple mode (single agent)
python main.py --simple "Quick question about leave policy"

# Start API server
python main.py --server
```

---

## 📁 Project Structure

```
agentic-rag-poc/
├── src/
│   ├── config/              # Configuration settings
│   │   └── settings.py
│   ├── data_ingestion/      # Document processing
│   │   ├── ingestion_docling.py    # Docling converter
│   │   └── ingest_contextual_rag.py # Contextual RAG indexer
│   ├── rag_system/          # Core RAG implementation
│   │   ├── agents.py        # CrewAI agent definitions
│   │   ├── crew.py          # Workflow orchestration
│   │   └── tools.py         # Retrieval tools
│   └── evaluation/          # Quality evaluation
│       └── run_ragas_eval.py
├── data/
│   ├── raw/                 # Input documents
│   ├── processed/           # Converted files
│   └── evaluation/          # Eval datasets
├── api.py                   # FastAPI server
├── main.py                  # CLI entry point
├── docker-compose.yml       # Docker orchestration
├── Dockerfile               # Container build
└── requirements.txt         # Python dependencies
```

---

## 🔧 Configuration

### Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `OLLAMA_BASE_URL` | http://localhost:11434 | Ollama server URL |
| `OLLAMA_LLM_MODEL` | gemma3:4b | LLM model name |
| `OLLAMA_EMBEDDING_MODEL` | nomic-embed-text | Embedding model |
| `DB_HOST` | localhost | PostgreSQL host |
| `DB_PORT` | 5432 | PostgreSQL port |
| `CHUNK_SIZE` | 512 | Document chunk size |
| `SIMILARITY_TOP_K` | 5 | Number of results to retrieve |

---

## 📊 Evaluation

Run RAGAS evaluation to measure RAG quality:

```bash
# Create sample evaluation dataset
python src/evaluation/run_ragas_eval.py --create-sample

# Run evaluation
python src/evaluation/run_ragas_eval.py
```

**Metrics:**
- **Faithfulness**: Are answers grounded in context?
- **Answer Relevancy**: Does the answer address the question?
- **Context Recall**: Did we retrieve all relevant info?
- **Context Precision**: Is retrieved context focused?

---

## 🐛 Troubleshooting

### Container Cannot Connect to Ollama

```bash
# Ensure Ollama is running with network access
OLLAMA_HOST=0.0.0.0 ollama serve

# Test from container
docker exec -it rag-api curl http://host.docker.internal:11434/api/tags
```

### Database Connection Issues

```bash
# Check PostgreSQL is running
docker ps | grep postgres

# View logs
docker logs rag-postgres
```

### Models Not Showing in OpenWebUI

```bash
# Verify API is accessible
curl http://localhost:8000/v1/models

# Check API logs
docker logs rag-api
```

---

## 🤝 Contributing

1. Fork the repository
2. Create feature branch (`git checkout -b feature/amazing-feature`)
3. Commit changes (`git commit -m 'Add amazing feature'`)
4. Push to branch (`git push origin feature/amazing-feature`)
5. Open Pull Request

---

## 📄 License

This project is licensed under the MIT License.

---

## 🙏 Acknowledgments

- [CrewAI](https://crewai.com) - Multi-agent orchestration
- [LlamaIndex](https://llamaindex.ai) - Document processing & retrieval
- [Ollama](https://ollama.ai) - Local LLM inference
- [pgvector](https://github.com/pgvector/pgvector) - Vector similarity search
- [OpenWebUI](https://openwebui.com) - Chat interface
- [Arize Phoenix](https://phoenix.arize.com) - Observability

---

**⭐ Star this repo if it helped you! ⭐**
