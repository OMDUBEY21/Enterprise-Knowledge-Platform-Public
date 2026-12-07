# 🧠 Enterprise Knowledge Platform (RAG)

> An enterprise-focused **hybrid Retrieval-Augmented Generation (RAG)** platform for organizational knowledge. Upload internal documents, ask natural-language questions, and receive context-grounded answers with chunk-level citations.

The platform combines multi-format ingestion, metadata enrichment, structure-aware parent-child chunking, BGE-M3 embeddings, Qdrant dense retrieval, BM25 sparse retrieval, Weighted Reciprocal Rank Fusion (RRF), Cross-Encoder reranking, confidence-scored retrieval, and answer generation orchestrated with **LangChain and the OpenAI API**. **Redis** supports caching in the application workflow.

<p align="center">
  <img alt="Python 3.12" src="https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white">
  <img alt="FastAPI 0.115" src="https://img.shields.io/badge/FastAPI-0.115-009688?logo=fastapi&logoColor=white">
  <img alt="RAG LangChain" src="https://img.shields.io/badge/RAG-LangChain-1C3C3C">
  <img alt="LLM OpenAI API" src="https://img.shields.io/badge/LLM-OpenAI%20API-412991?logo=openai&logoColor=white">
  <img alt="Vector DB Qdrant" src="https://img.shields.io/badge/Vector%20DB-Qdrant-DC244C">
  <img alt="Embeddings BAAI bge-m3" src="https://img.shields.io/badge/Embeddings-BAAI%2Fbge--m3-5A29E4">
  <img alt="Cache Redis" src="https://img.shields.io/badge/Cache-Redis-DC382D?logo=redis&logoColor=white">
  <img alt="License MIT" src="https://img.shields.io/badge/license-MIT-black">
</p>

> **Repository note:** This public repository contains the project overview and application screenshots. The application source is maintained in the linked [Enterprise-Knowledge-Platform source repository](https://github.com/OMDUBEY21/Enterprise-Knowledge-Platform), included here as a Git submodule. Access to the private source repository is required to retrieve its contents.

---

## ⭐ Key features

- **Multi-format ingestion:** Processes enterprise documents and enriches them with structured metadata.
- **Structure-aware chunking:** Uses parent-child chunking with approximately 700-token chunks and 120-token overlap to preserve context while supporting precise retrieval.
- **BGE-M3 embeddings:** Generates semantic vector representations for document chunks.
- **Hybrid retrieval:** Combines Qdrant dense vector search with BM25 sparse keyword retrieval.
- **Weighted Reciprocal Rank Fusion:** Merges dense and sparse retrieval results into a unified candidate ranking.
- **Cross-Encoder reranking:** Reorders retrieved candidates based on query-document relevance.
- **Confidence-scored retrieval:** Checks retrieval confidence before generating an answer.
- **Intelligent retry:** Automatically retries retrieval with relaxed filters when the initial evidence is insufficient.
- **Company-scoped web-search fallback:** Provides an additional retrieval path when internal knowledge does not provide sufficient evidence.
- **Grounded answer generation:** Uses LangChain with the OpenAI API to generate answers from retrieved context.
- **Source traceability:** Includes chunk-level citations so users can inspect the supporting document passages.
- **Deduplication and versioning:** Uses content hashing to detect duplicate content and supports document version management.
- **Redis integration:** Supports caching in the application workflow to reduce repeated processing and improve response efficiency.

---

## 🏗️ System architecture

### 1. Document ingestion pipeline

The ingestion pipeline converts uploaded enterprise documents into enriched, searchable chunks.

```text
       Multi-format document upload
                    |
                    v
             Document parsing
                    |
                    v
             Content cleaning
                    |
                    v
        Metadata extraction/enrichment
                    |
                    v
        Structure-aware parent-child
                 chunking
          (~700 tokens, 120 overlap)
                    |
                    v
          BGE-M3 embedding generation
                    |
                    v
       Content-hash deduplication
        + document versioning
                    |
                    v
             Qdrant indexing
                    |
                    v
          Searchable knowledge base
```

**Ingestion capabilities:**
- Multi-format document processing.
- Metadata extraction and enrichment.
- Structure-aware parent-child chunking.
- BGE-M3 embedding generation.
- Content-hash-based deduplication.
- Document version tracking.
- Qdrant vector indexing.

### 2. Query and retrieval pipeline

The retrieval pipeline combines semantic and lexical search, fuses their rankings, and reranks the most relevant candidates before answer generation.

```text
          Natural-language question
                     |
                     v
             Query understanding
                     |
                     v
              Hybrid retrieval
                /       \
               v         v
        Qdrant Dense    BM25 Sparse
           Search        Search
               \         /
                v       v
          Weighted Reciprocal
              Rank Fusion
                     |
                     v
          Cross-Encoder Reranking
                     |
                     v
          Retrieval Confidence Check
                     |
              +------+------+
              |             |
          Sufficient    Insufficient
           evidence      evidence
              |             |
              |       Relaxed-filter retry
              |             |
              |       Company-scoped
              |       web-search fallback
              |             |
              +------+------+
                     |
                     v
          Context and citation assembly
                     |
                     v
          LangChain + OpenAI API
              Answer generation
                     |
                     v
          Grounded answer with
            chunk-level citations
```

**Retrieval and answer-generation capabilities:**
- Dense semantic retrieval using Qdrant and BGE-M3.
- Sparse lexical retrieval using BM25.
- Weighted Reciprocal Rank Fusion for hybrid result aggregation.
- Cross-Encoder reranking for relevance refinement.
- Confidence-based retrieval validation.
- Automatic relaxed-filter retry.
- Company-scoped web-search fallback.
- LangChain orchestration with OpenAI API for grounded answer generation.
- Chunk-level citations for answer traceability.

---

## 🔎 Technology stack

| Layer | Technologies |
|---|---|
| Programming language | Python |
| Backend framework | FastAPI |
| RAG orchestration | LangChain |
| LLM integration | OpenAI API |
| Embedding model | BAAI/BGE-M3 |
| Vector database | Qdrant |
| Sparse retrieval | BM25 |
| Rank fusion | Weighted Reciprocal Rank Fusion (RRF) |
| Reranking | Cross-Encoder Reranking |
| Caching | Redis |
| API server | Uvicorn |

---

## 📊 Retrieval evaluation results

The hybrid retrieval pipeline is evaluated using **100 representative, domain-specific queries** to measure retrieval coverage and ranking effectiveness.

| Metric | Result |
|---|---:|
| Recall@10 | **100%** |
| MRR@10 | **0.89** |
| Recall@5 | **98.1% → 100%** |
| nDCG@10 | **1.00** |

### Evaluation methodology

- **Evaluation dataset:** 100 representative, domain-specific search queries.
- **Retrieval strategy:** Qdrant dense vector search combined with BM25 sparse retrieval.
- **Ranking strategy:** Weighted Reciprocal Rank Fusion followed by Cross-Encoder reranking.
- **Evaluation metrics:** Recall@5, Recall@10, MRR@10, and nDCG@10.
- **Optimization comparison:** Recall@5 improved from 98.1% to 100% following retrieval optimization.

These figures describe the reported evaluation results for the 100-query set. Metric calculations and relevance judgments should be reproducible from the evaluation dataset and evaluation code.

---

## 🧩 Chunking strategy

The ingestion pipeline uses structure-aware parent-child chunking to balance retrieval precision and contextual completeness.

| Configuration | Value |
|---|---:|
| Target chunk size | ~700 tokens |
| Chunk overlap | 120 tokens |
| Embedding model | BAAI/BGE-M3 |
| Vector dimensions | 1,024 |
| Vector index | Qdrant |

Child chunks support fine-grained retrieval, while parent context helps preserve the meaning of the surrounding document section.

---

## 🛡️ Grounded answers and reliability

The platform uses retrieval confidence as a gate before answer generation:

1. Retrieve candidate passages through dense and sparse search.
2. Combine rankings using Weighted RRF.
3. Rerank candidates with a Cross-Encoder.
4. Evaluate whether the retrieved evidence is sufficiently relevant and confident.
5. Retry with relaxed filters when the initial retrieval is insufficient.
6. Use the company-scoped web-search fallback when internal evidence remains insufficient.
7. Generate a context-grounded response through LangChain and the OpenAI API.
8. Return the answer with chunk-level source citations.

This workflow is designed to reduce unsupported responses and make generated answers easier to verify.

---

## 🖥️ Application screenshots

# Application Screenshots
 ### 1. Knowledge Platform — Home Dashboard
 <img width="1518" height="971" alt="01" src="https://github.com/user-attachments/assets/b2063eb7-80f6-4923-a687-619b443c7239" />

### 2. Document Upload & Ingestion
 <img width="1404" height="927" alt="02" src="https://github.com/user-attachments/assets/8118aa30-7c87-48e4-a549-6cedad35d875" />

### 3. Document Metadata Configuration
 <img width="1189" height="909" alt="03" src="https://github.com/user-attachments/assets/317a3554-5114-4ea5-accb-740e1b13fe6c" />

### 4. Real-Time Document Processing Pipeline
 <img width="1472" height="975" alt="04" src="https://github.com/user-attachments/assets/481705ec-7c88-4670-96ae-f7fa69ee2c6a" />

### 5. Document Processing — Ingestion Pipeline Completed
 <img width="1177" height="914" alt="05" src="https://github.com/user-attachments/assets/573de89c-baa5-4546-bae8-34be43a7c2b5" />

### 6. Document Library & Knowledge Base
<img width="1664" height="976" alt="06" src="https://github.com/user-attachments/assets/9c09f427-60fd-4c39-b3c1-29972628b9b6" />

### 7. Metadata-Based Knowledge Filtering
<img width="1467" height="1013" alt="07 with filters" src="https://github.com/user-attachments/assets/4d0f1f96-0174-4c1d-beb6-c00fedcc619d" />

### 8. Knowledge Base Question & Answer
<img width="1574" height="1018" alt="08 asking a question" src="https://github.com/user-attachments/assets/00fe8351-0e0b-4e54-8d75-b8cce44cecf2" />

### 9. Context-Aware Follow-Up Question
<img width="1581" height="999" alt="09 asking multi question" src="https://github.com/user-attachments/assets/6e9b78ce-fc31-461e-9097-3b036a391e1d" />


### 10. Multi-Turn Conversation with Source Citations
<img width="1585" height="978" alt="10 asking multi question" src="https://github.com/user-attachments/assets/9cca68cf-f642-4fb2-935a-7c988ba470e2" />


### 11. Enterprise Knowledge Query with Grounded Sources
<img width="1775" height="978" alt="11 asking imp" src="https://github.com/user-attachments/assets/4db3206b-0829-4874-9fd2-c0128df7894e" />

### 12. Ingestion Pipeline Evaluation & Quality Metrics
<img width="1920" height="1631" alt="12 ingestion evaluation" src="https://github.com/user-attachments/assets/b4739d73-7ac8-42b3-b451-38daef5f0fa6" />


### 13. Retrieval Evaluation & Evaluation Pipeline
<img width="1727" height="978" alt="13 Retrival evaluation process start " src="https://github.com/user-attachments/assets/dcaf719d-1aca-4698-87a3-7af6995a1405" />

### 14. Retrieval Evaluation & Strategy Comparison
<img width="1664" height="760" alt="14 evalution retrival" src="https://github.com/user-attachments/assets/7a70eca1-5de9-41bf-b905-c9f70bd45ab6" />


### 15. RAG Generation Evaluation & Answer Quality
<img width="1920" height="1565" alt="15 generation" src="https://github.com/user-attachments/assets/b2339705-29c3-42d6-93d9-8828730d9bac" />


### 16. Knowledge Base & AI Retrieval Settings
<img width="1634" height="1006" alt="16 settings" src="https://github.com/user-attachments/assets/d17bf2eb-8d85-4a91-9941-9ec32050ffcc" />

---

## 🚀 Local setup

The public repository includes the project overview and screenshots; the application source is maintained in the linked source repository. The following is the intended setup workflow for the application source.

### Prerequisites

- Python
- Git
- Qdrant
- Redis
- OpenAI API key

### 1. Clone the repository

```bash
git clone --recurse-submodules https://github.com/OMDUBEY21/Enterprise-Knowledge-Platform-Public.git
cd Enterprise-Knowledge-Platform-Public/Enterprise-Knowledge-Platform
```

Access to the private source repository is required for the submodule checkout.

### 2. Create and activate a virtual environment

```bash
python -m venv .venv

# Windows
.venv\\Scripts\\activate

# macOS / Linux
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure environment variables

Configure the OpenAI API key, Redis connection, and Qdrant settings in your environment:

```env
OPENAI_API_KEY=your_openai_api_key
REDIS_URL=redis://localhost:6379/0
QDRANT_URL=http://localhost:6333
QDRANT_API_KEY=
```

### 5. Run the application

```bash
uvicorn app.main:app --reload --port 8000
```

- Application: [http://localhost:8000](http://localhost:8000)
- API documentation: [http://localhost:8000/docs](http://localhost:8000/docs)

---

## 📁 Project structure

```text
app/
├── api/          FastAPI endpoints and request handling
├── core/         Application configuration and shared services
├── ingestion/    Parsing, metadata enrichment, chunking, embeddings
├── retrieval/    Dense search, BM25, RRF, reranking, confidence checks
├── generation/   LangChain and OpenAI answer-generation workflow
├── database/     Application persistence and data models
└── evaluation/   Retrieval and answer evaluation

frontend/         Web application interface
tests/            Automated tests
docs/             Architecture and evaluation documentation
```

---

## 💡 Engineering highlights

- **Hybrid retrieval:** Combines semantic understanding and lexical matching instead of relying on vector search alone.
- **Rank fusion:** Uses Weighted RRF to combine independent retrieval rankings.
- **Relevance refinement:** Applies Cross-Encoder reranking to improve the ordering of retrieved passages.
- **Context preservation:** Uses parent-child chunking to balance precise matching with document-level context.
- **Confidence-aware generation:** Validates retrieved evidence before passing context to the LLM.
- **Traceability:** Returns chunk-level citations to make generated answers verifiable.
- **Performance-conscious design:** Uses Redis caching to support efficient repeated operations.

---

## 🔗 Project links

- **GitHub profile:** [OMDUBEY21](https://github.com/OMDUBEY21)
- **Public project repository:** [Enterprise-Knowledge-Platform-Public](https://github.com/OMDUBEY21/Enterprise-Knowledge-Platform-Public)
- **Source repository:** [Enterprise-Knowledge-Platform](https://github.com/OMDUBEY21/Enterprise-Knowledge-Platform)

---
