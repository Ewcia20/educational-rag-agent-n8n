# Autonomous Educational RAG Agent (Staal Method Support)

This repository contains a fully functional, production-ready Retrieval-Augmented Generation (RAG) system built inside **n8n**. The system automates the process of extracting, embedding, and querying structured educational materials using a vector database and an autonomous AI Agent.

## 🛠️ Architecture & Tech Stack

- **Orchestration & Workflows:** n8n
- **Vector Database:** Supabase (PostgreSQL with `pgvector`)
- **Embedding Model:** Cohere (`Embed-Multilingual-Light-v3.0` - 384 dimensions)
- **LLM Core Brain:** Groq (High-speed inference engine)

---

## 📂 Repository Contents

- `01_data_ingestion_pipeline.json` - Workflow responsible for downloading PDFs, parsing data with JavaScript, generating 384-dim embeddings, and saving them to Supabase.
- `02_agent_chat_api.json` - Workflow exposing the Webhook API. It uses an AI Agent node with memory and a custom database tool to answer user queries based on context.

---

## 🚀 Setup Instructions

### 1. Database Configuration (Supabase)
Run the following script inside the Supabase SQL Editor to enable vectors and create the required schema:

```sql
create extension if not exists vector;

create table if not exists documents (
    id bigserial primary key,
    content text,
    metadata jsonb,
    embedding vector(384)
);

create or replace function match_documents (
  query_embedding vector(384),
  match_count int DEFAULT null,
  filter jsonb DEFAULT '{}'
) returns table (
  id bigint,
  content text,
  metadata jsonb,
  embedding vector(384),
  similarity float
) language plpgsql as $$
#variable_conflict use_variable
begin
  return query
  select
    documents.id,
    documents.content,
    documents.metadata,
    documents.embedding,
    1 - (documents.embedding <=> query_embedding) as similarity
  from documents
  where documents.metadata @> filter
  order by documents.embedding <=> query_embedding
  limit match_count;
end;
$$;
