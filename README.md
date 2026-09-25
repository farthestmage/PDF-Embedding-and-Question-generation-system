# PDF Embedding and Question Generation System

A fully local Retrieval-Augmented Generation (RAG) app. Upload PDFs, get auto-generated practice questions about them, and ask your own questions. Answers are grounded in the most relevant passages of your documents. Embeddings and inference both run on your machine through [Ollama](https://ollama.com/), so no document data leaves it.

First built at PEC Hackathon.

<!-- TODO: add a screenshot or GIF of the upload → questions → answer flow here -->

## How it works

```
Ingestion (populate_database.py)
  PDF → PyPDF loader → 800-char chunks (80 overlap) → nomic-embed-text → ChromaDB

Query (query_data.py)
  question → nomic-embed-text → top-5 similar chunks → prompt → Mistral → answer + source chunk IDs
```

- **Incremental indexing.** Each chunk gets a deterministic ID, `source:page:index` (for example `data/notes.pdf:4:2`). Re-running ingestion embeds only chunks whose IDs aren't already in ChromaDB, so re-uploading or adding PDFs doesn't re-embed everything.
- **Grounded answers.** The prompt tells Mistral to answer only from the retrieved context. Every answer is returned with the IDs of the chunks it came from.
- **Question generation.** After ingestion, the app asks the same pipeline to generate five questions about the uploaded material.

## Tech stack

| Layer | Tools |
|---|---|
| API | Python, Flask, Flask-WTF |
| RAG orchestration | LangChain |
| Vector store | ChromaDB (persisted in `./chroma`) |
| Models (via Ollama) | `mistral` (generation), `nomic-embed-text` (embeddings) |
| PDF processing | `PyPDFDirectoryLoader`, `RecursiveCharacterTextSplitter` |

## Getting started

Prerequisites: Python 3.9+ and [Ollama](https://ollama.com/).

```bash
ollama pull mistral
ollama pull nomic-embed-text

git clone https://github.com/farthestmage/PDF-Embedding-and-Question-generation-system.git
cd PDF-Embedding-and-Question-generation-system
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt

python main.py            # serves on http://localhost:5000
```

Optional environment variables: `PORT` (default `5000`), `SECRET_KEY` (random per run if unset), `FLASK_DEBUG=1`.

## API

| Method | Endpoint | What it does |
|---|---|---|
| `GET` | `/home` | Simple upload form |
| `POST` | `/upload` | Upload a PDF (`multipart/form-data`, field `file`). Indexes it and returns 5 generated questions. |
| `GET`/`POST` | `/dataup` | Re-index everything in `./data` and return 5 generated questions |
| `POST` | `/query/` | Ask a question: `{"query": "..."}` returns `{"ans": {"response": "...", "sources": [...]}}` |

```bash
curl -F "file=@notes.pdf" http://localhost:5000/upload
curl -X POST http://localhost:5000/query/ \
     -H "Content-Type: application/json" \
     -d '{"query": "What is the main argument of chapter 2?"}'
```

From the command line:

```bash
python populate_database.py            # index PDFs in ./data
python populate_database.py --reset    # clear the vector store and re-index
python query_data.py "your question"
```

## Project structure

```
main.py                    Flask app and routes
populate_database.py       Load → chunk → embed → store, with incremental chunk IDs
query_data.py              Retrieve top-5 chunks and prompt Mistral
get_embedding_function.py  Embedding model (nomic-embed-text via Ollama)
templates/index.html       Upload form
```

## Limitations

- Scanned (image-only) PDFs aren't OCR'd, so they produce no text.
- All uploads share one vector store; there's no per-user separation.
- Retrieval uses a fixed `k=5` with no re-ranking.
