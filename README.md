# Insurellm Expert Assistant — RAG Pipeline POC

A Retrieval-Augmented Generation (RAG) chatbot that lets users ask questions about **Insurellm** — a suite of AI-powered insurance products — backed by a ChromaDB vector store and an OpenAI LLM.

## Architecture

```
knowledge-base/          Markdown documents (products + contracts)
       │
       ▼
  ingest.py              Loads, chunks, and embeds documents → vector_db/
       │
       ▼
  vector_db/             ChromaDB persistent store (text-embedding-3-large)
       │
       ▼
  answer.py              Retrieves top-k context chunks, calls gpt-4.1-nano
       │
       ▼
  app.py                 Gradio chat UI with side-by-side retrieved context
```

## Knowledge Base

| Category | Contents |
|----------|----------|
| `knowledge-base/products/` | Product sheets for Rellm, Claimllm, Bizllm, Lifellm, Healthllm, Markellm, Homellm, Carllm |
| `knowledge-base/contracts/` | Sample contracts between Insurellm clients and individual products |

## Setup

**Requirements:** Python 3.12

```bash
pip install gradio langchain langchain-community langchain-openai langchain-chroma langchain-huggingface chromadb tiktoken python-dotenv
```

Create a `.env` file:

```
OPENAI_API_KEY=sk-...
```

## Usage

### 1. Build the vector store (run once, or after updating the knowledge base)

```bash
python ingest.py
```

This loads all Markdown files from `knowledge-base/`, splits them into 500-character chunks with 200-character overlap, embeds them with `text-embedding-3-large`, and persists to `vector_db/`.

> `vectorize_knowledge_base.py` is an exploratory script that also prints token counts and chunk statistics — useful for tuning but not required for normal operation.

### 2. Launch the chat UI

```bash
python app.py
```

Opens a Gradio interface in your browser. The left panel is the conversation; the right panel shows the exact document chunks retrieved for each answer.

## Key Files

| File | Role |
|------|------|
| `app.py` | Gradio UI entry point |
| `answer.py` | RAG answer logic — retrieval + LLM call |
| `ingest.py` | Document loading, chunking, and embedding pipeline |
| `vectorize_knowledge_base.py` | One-off exploration/diagnostic script |

## Models

| Purpose | Model |
|---------|-------|
| Embeddings | `text-embedding-3-large` (OpenAI) |
| Chat completion | `gpt-4.1-nano` (OpenAI) |

HuggingFace (`all-MiniLM-L6-v2`) is available as a drop-in embedding alternative — uncomment the relevant lines in `ingest.py` and `answer.py`.
