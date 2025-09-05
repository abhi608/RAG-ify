# RAG-ify: AI Chatbot Powered by LLMs

RAG-ify is an AI chatbot that uses Retrieval-Augmented Generation (RAG) to deliver instant, reference-backed answers from a curated directory of PDFs. Designed for researchers, policy makers, and the public, it enables fast, accurate information retrieval from extensive documents.

---

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Supported Models](#supported-models)
- [Architecture](#architecture)
- [Getting Started](#getting-started)
   - [Standard Setup](#standard-setup)
   - [Docker Setup](#docker-setup)
- [PDF Ingestion](#pdf-ingestion)
- [Development](#development)
- [License](#license)

---

## Overview

RAG-ify combines state-of-the-art LLMs with vector search to answer natural language queries using information sourced directly from PDFs. Each response includes citations and links to the original document for verification.

---

## Features

- **Conversational Interface**: Query using natural language and receive context-rich answers.
- **Direct Citation**: Responses include links to the source PDF page for traceability.
- **Curated PDF Directory**: Includes key documents such as WHO recommendations on major health topics.
- **Multi-Model Support**: Choose from the latest OpenAI and Groq models for optimal performance.

---

## Supported Models

### OpenAI
- `gpt-5-mini-2025-08-07`
- `gpt-5-nano-2025-08-07`
- `gpt-4.1-2025-04-14`
- `gpt-4.1-mini-2025-04-14`
- `chatgpt-4o-latest`
- `gpt-4-turbo-2024-04-09`
- `gpt-4o-mini-2024-07-18`

### Groq
- `llama-3.1-8b-instant`
- `llama-3.3-70b-versatile`
- `deepseek-r1-distill-llama-70b`
- `qwen/qwen3-32b`

---

## Architecture

1. **Embeddings**: Queries are converted to vector embeddings using OpenAI.
2. **Vector Search**: Pinecone searches for relevant document sections.
3. **LLM Response**: Selected model generates an answer with citations.
4. **PDF Linking**: Each answer includes a direct link to the source PDF page.

---

## Getting Started

### Standard Setup

1. **Clone the repository**
    ```bash
    git clone https://github.com/abhi608/RAG-ify.git
    ```
2. **Install dependencies**
    ```bash
    pip install -r requirements.txt
    ```
3. **Configure environment variables**  
    Create a `.env` file (see `.env.example`) and set:
    - `PINECONE_INDEX_NAME`
    - `PINECONE_NAME_SPACE`
    - `OPENAI_API_KEY`
    - `PINECONE_API_KEY`
    - `GROQ_API_KEY`
4. **Create Pinecone index**  
    - Name: same as `PINECONE_INDEX_NAME`
    - Dimensions: `1536`
    - Metric: `cosine`
5. **Ingest PDFs**
    - Place PDFs in `pdf_data`
    - Run:
       ```bash
       python data_ingestion.py
       ```
6. **Start the application**
    ```bash
    chainlit run src/app.py
    ```

### Docker Setup

1. **Clone the repository**
2. **Create `.env` file** (see `.env.example`)
3. **Build and run**
    ```bash
    docker-compose up -d
    ```
4. **Access**: [http://localhost:8000](http://localhost:8000)
5. **Ingest PDFs**
    ```bash
    docker-compose exec ragify python data_ingestion.py
    ```
6. **Stop**
    ```bash
    docker-compose down
    ```

---

## PDF Ingestion

- Place all PDFs in the `pdf_data` directory.
- Run the ingestion script (locally or via Docker) to index documents for retrieval.

---

## Development

- **Build Docker image**
   ```bash
   docker-compose build
   ```
- **Run in development mode**
   ```bash
   docker-compose up
   ```
- **View logs**
   ```bash
   docker-compose logs -f
   ```
- **Run commands inside container**
   ```bash
   docker-compose exec ragify <command>
   ```

---

## License

See [LICENSE](LICENSE) for details.

