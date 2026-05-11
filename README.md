![Paperless Stack Banner](./paperless-banner.png)

# Paperless Stack

A self-hosted document management stack built around `paperless-ngx`, extended with local AI tools for OCR, metadata extraction, document classification, and model management.

This project combines document archiving with self-hosted LLM services so you can scan, ingest, organize, search, and enrich documents from one Docker Compose setup.

## What this stack includes

- `paperless-ngx` as the core document archive and search platform
- `paperless-gpt` for experimental OCR via vision LLMs
- `paperless-ai` for titles, tags, metadata, and document suggestions
- `ollama` for local LLM and vision model inference
- `open-webui` to manage and test Ollama models
- `postgres` as the database
- `redis` as the message/cache backend
- `gotenberg` for document conversion
- `tika` for metadata and text extraction
- `dozzle` for container log viewing

## Main goals

- Build a private, self-hosted document inbox
- Improve OCR quality with local AI models
- Automatically enrich documents with tags, titles, and metadata
- Keep everything searchable and organized
- Run the entire stack through Docker Compose

## Services and ports

- `paperless-ngx` -> `http://localhost:8000`
- `paperless-ai` -> `http://localhost:3000`
- `open-webui` -> `http://localhost:3001`
- `paperless-gpt` -> `http://localhost:3002`
- `dozzle` -> `http://localhost:8080`

## Requirements

- Docker
- Docker Compose
- Enough RAM for local AI models
- Optional: NVIDIA GPU support for faster Ollama inference

## Project structure

Each service has its own configuration directory and `.env` file.

Example layout:

- `compose.yaml`
- `paperless/.env`
- `paperless-ai/.env`
- `paperless-gpt/.env`
- `ollama/.env`
- `open-webui/.env`
- `postgres/.env`
- `redis/.env`
- `gotenberg/.env`
- `tika/.env`
- `dozzle/.env`

## Quick start

### 1. Configure environment files

Review and update all service-specific `.env` files before starting the stack.

At minimum, make sure these are correct:

- Paperless URL and credentials
- Paperless API token for AI integrations
- Ollama host and model settings
- OCR and vision model settings in `paperless-gpt/.env`

### 2. Start the stack

```bash
docker compose up -d