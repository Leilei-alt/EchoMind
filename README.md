# EchoMind

An intelligent customer-support backend built with FastAPI, multi-agent routing, RAG knowledge retrieval, memory management, monitoring, and evaluation.

## Features

- Multi-agent routing for general, technical, and billing support scenarios
- RAG knowledge base powered by ChromaDB
- JSON, Markdown, and text knowledge upload APIs
- Redis working memory plus ChromaDB episodic memory and user profile storage
- Query rewriting, parallel recall, reranking, TTL cache, circuit breaker, and fallback for tool calls
- Prometheus metrics, monitor summary, and LLM-as-Judge evaluation
- Docker Compose deployment with Redis, ChromaDB, Prometheus, and Nginx

## Quick Start

1. Copy the example environment file and fill in your own API key:

```bash
cp .env.example .env
```

2. Start the services:

```bash
docker compose up -d --build
```

3. Check service health:

```bash
curl http://localhost:8000/health
```

4. Import demo knowledge files:

```bash
curl -X POST "http://localhost:8000/knowledge/upload" \
  -F "file=@data/demo_docs/sample_knowledge.json;type=application/json"

curl -X POST "http://localhost:8000/knowledge/upload" \
  -F "file=@data/demo_docs/troubleshooting.md;type=text/markdown"
```

5. Chat with the service:

```bash
curl -X POST "http://localhost:8000/chat" \
  -H "Content-Type: application/json" \
  -d '{"message":"应用登录一直报 401 错误","user_id":"demo_user","conv_id":"demo_conv"}'
```

## Main APIs

- `GET /health`: health check
- `POST /chat`: customer-support chat endpoint
- `POST /search`: knowledge search with query rewriting and reranking
- `POST /knowledge/upload`: upload `.json`, `.md`, or `.txt` knowledge files
- `POST /knowledge/add`: batch add knowledge documents
- `GET /knowledge/stats`: knowledge chunk count
- `GET /monitor`: runtime monitor summary
- `GET /metrics`: Prometheus metrics
- `POST /eval/run`: run built-in evaluation cases

## Notes

- Do not commit `.env`, local ChromaDB data, logs, or IDE files.
- If a real API key has ever been committed, rotate it immediately and consider rewriting Git history before making the repository public.
