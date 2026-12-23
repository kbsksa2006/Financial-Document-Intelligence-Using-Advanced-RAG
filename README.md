# Financial Document Intelligence Using Advanced RAG

Upload financial reports and policy documents, then ask questions and receive answers with citations.

## Features

- PDF upload & text extraction
- Semantic search with sentence-transformers embeddings
- FAISS vector store
- Hybrid retrieval (dense + BM25) + reranking
- LLM answers with source citations
- Basic hallucination risk detection
- Evaluation metrics: Recall@K and MRR
- FastAPI service

## Quick Start

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

# Put PDF files into data/uploads/
python scripts/build_index.py

# Start API
uvicorn src.api.main:app --reload
```

API docs → http://localhost:8000/docs

## Tech Stack

Python · Hugging Face · LangChain · FAISS · sentence-transformers · FastAPI
