# Phantoms Workspace Chatbot

A hybrid Retrieval-Augmented Generation (RAG) chatbot notebook built on a custom workspace knowledge base, combining dense vector search (**FAISS**) and lexical search (**BM25**) with **Groq** LLM response generation.

## Tech Stack

- **Python** (Jupyter / Google Colab notebook)
- **Retrieval**: FAISS vector index + BM25 hybrid retrieval
- **Embeddings**: Sentence/text embeddings
- **LLM**: Groq API (key entered securely via `getpass`)

## Files

- `Untitled20 (1).ipynb` — End-to-end RAG chatbot notebook (load JSON → embeddings → FAISS & BM25 indexes → hybrid retrieval → Groq response generation)
- `phantoms-workspace-knowledge-base (1).json` — Structured knowledge base (`company`, `source`, `chunk_count`, `chunks`)

## Setup & Run

1. Open `Untitled20 (1).ipynb` in Jupyter Notebook or Google Colab.
2. Run Section 1 to install required packages.
3. Provide your Groq API key when prompted via `getpass` in Section 3 (do not hardcode keys).
4. Point the loader to `phantoms-workspace-knowledge-base (1).json` and run all cells.
