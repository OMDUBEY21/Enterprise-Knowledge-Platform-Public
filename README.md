# 🧠 Enterprise Knowledge Platform (RAG)

**An enterprise-grade, hybrid Retrieval-Augmented Generation (RAG) application** that turns scattered organizational documents into a searchable knowledge base and answers natural-language questions with evidence-backed, chunk-level citations.

The platform combines structure-aware document ingestion, BGE-M3 embeddings, Qdrant dense retrieval, BM25 lexical search, weighted Reciprocal Rank Fusion (RRF), Cross-Encoder reranking, confidence-aware answer generation, and a company-scoped web-search fallback.

> **Repository note:** This public repository contains the project overview, screenshots, and the source project as a Git submodule. The implementation is maintained in the linked [Enterprise-Knowledge-Platform source repository](https://github.com/OMDUBEY21/Enterprise-Knowledge-Platform). Clone with `--recurse-submodules` to retrieve the source code when you have access to it.

---

## ⭐ Highlights

- **Multi-format ingestion:** PDF, DOCX, TXT, Markdown, and HTML document parsing.
- **Structure-aware chunking:** Adaptive token-budget chunking with parent-child relationships, heading context, and optional semantic merging.
- **Document quality controls:** Chunk-quality scoring, quarantine of borderline chunks, content-hash deduplication, and document versioning.
- **Hybrid retrieval:** Qdrant dense vector search combined with in-process BM25 lexical search.
- **Weighted rank fusion:** Dense and sparse candidate rankings are fused with configurable weighted Reciprocal Rank Fusion.
- **Cross-Encoder reranking:** Candidate relevance is refined with `BAAI/bge-reranker-base`.
- **Metadata-aware retrieval:** Company, department, document type, country, and version metadata guide retrieval.
- **Query understanding:** Rule-based and LLM-assisted intent/entity understanding, scope inference, and query variants.
- **Confidence-aware answering:** Retrieval confidence controls whether the system generates an answer, retries with relaxed inferred filters, or returns a caveat.
- **Grounded citations:** Generated answers reference retrieved source passages and preserve source metadata.
- **Company-scoped web fallback:** When internal evidence is insufficient and a company is known, a bounded search workflow can use Tavily to find and filter external evidence.
- **Evaluation workspace:** Retrieval, generation, and ingestion evaluation with persisted runs, metrics, latency information, and debugging traces.
- **Conversation support:** Multi-turn conversations and follow-up questions persisted in SQLite.

---

## 🏗️ Architecture

### 1. Document ingestion

```text
Enterprise documents
(PDF / DOCX / TXT / Markdown / HTML)
             |
             v
      Document parsing
             |
             v
   Structure-aware cleaning
(headers / footers / watermarks)
             |
             v
    Metadata extraction
(company / department / type /
 country / author / version)
             |
             v
    Metadata normalization
             |
             v
 Adaptive token-budget chunking
   + parent / child hierarchy
             |
             v
      Chunk quality gate
    (index / quarantine / drop)
             |
             v
     BGE-M3 embeddings
             |
             v
       Qdrant index
             |
             +----------------------+
                                    |
      SQLite stores document       |
      records, conversations,      |
      and evaluation runs          |
```

### 2. Query, retrieval, and answer generation

```text
Natural-language question
          |
          v
  Query understanding
(intent / entities / scope /
 query variants when enabled)
          |
          v
   Hybrid candidate retrieval
      /               \
     v                 v
Qdrant dense        BM25 lexical
   search              search
     \                 /
      v               v
   Weighted Reciprocal
     Rank Fusion
          |
          v
 Cross-Encoder reranking
          |
          v
 Confidence evaluation
          |
     +----+----------------+
     |                     |
     v                     v
 Sufficient            Insufficient
 evidence               confidence
     |                     |
     v                     v
Parent/context       Relax inferred filters
 expansion                  |
     |                  Retry retrieval
     |                     |
     |              Still insufficient?
     |                     |
     |             Company known + key?
     |                     |
     |                     v
     |             Company-scoped Tavily
     |                web fallback
     |                     |
     +----------+----------+
                |
                v
      Grounded answer generation
       (Groq LLM, when configured)
                |
                v
       Answer with source citations
```

**Important retrieval behavior:** Explicit user-provided scope is treated differently from inferred scope. Inferred filters can be relaxed during retry; the system avoids allowing an uncertain model inference to become an irreversible hard constraint.

---

## 🔎 Retrieval pipeline

| Stage | Implementation |
|---|---|
| Query understanding | Rule-based and LLM-assisted intent/entity/scope analysis |
| Dense retrieval | Qdrant similarity search over BGE-M3 embeddings |
| Sparse retrieval | BM25 using `rank-bm25` |
| Candidate fusion | Configurable weighted Reciprocal Rank Fusion |
| Reranking | `BAAI/bge-reranker-base` Cross-Encoder |
| Context selection | Parent/child dereferencing, context expansion, and evidence selection |
| Confidence | Composite retrieval signals and configurable thresholds |
| Retry | Relaxation of inferred/optional filters, followed by retrieval retry |
| Answer generation | Groq-backed LLM generation grounded in retrieved passages |
| External fallback | Company-scoped Tavily search when internal evidence remains insufficient |

The application exposes both a retrieval endpoint (`/search`) and an answer endpoint (`/ask`). They share the same retrieval engine; the answer workflow adds query understanding, confidence-aware generation, conversation context, and the optional web fallback.

---

## 📊 Evaluation results

The committed retrieval evaluation report compares the legacy retrieval path with the current v2 pipeline using **26 questions** from `data/eval/questions.jsonl`.

| Metric | Legacy | **Hybrid + reranking v2** |
|---|---:|---:|
| Recall@5 | 98.08% | **100%** |
| Recall@10 | 98.08% | **100%** |
| Recall@20 | 100% | 100% |
| MRR | 0.8859 | **0.8859** |
| nDCG@10* | 1.00 | **1.00** |
| Precision@5 | 0.2462 | **0.2538** |

**Interpretation:** On this 26-question evaluation set, v2 increases Recall@5 and Recall@10 from 0.9808 to 1.0000. MRR is unchanged at 0.8859, while Precision@5 increases from 0.2462 to 0.2538.

`*nDCG@10` is included because it appears in the committed evaluation report. The source project's technical README notes that the current chunk-labelled evaluation path can report 1.0 for any hit within the top 10; therefore, this value should **not** be interpreted as proof of perfect ranking quality.

**Evaluation scope:** These results reflect the checked-in 26-question dataset and the documented evaluation implementation. They should not be generalized to larger or unseen enterprise corpora without further testing.

The application also contains evaluation workflows for:
- Retrieval: Recall@K, MRR, nDCG, Precision@K, hit rate, oracle recall, strategy comparisons, and latency.
- Generation: LLM-as-judge evaluation for faithfulness, answer relevance, and citation quality.
- Ingestion: structural quality checks such as heading coverage, page provenance, neighbour links, and duplicate detection.

---

## 🧰 Technology stack

| Layer | Technologies |
|---|---|
| Language | Python |
| API / backend | FastAPI, Uvicorn, Pydantic |
| Embeddings | BAAI/BGE-M3, FlagEmbedding, sentence-transformers |
| Vector database | Qdrant |
| Lexical retrieval | BM25, rank-bm25 |
| Rank fusion | Weighted Reciprocal Rank Fusion |
| Reranking | BAAI/bge-reranker-base, Sentence Transformers |
| LLM provider | Groq API (model configured in application settings) |
| External search | Tavily REST API, HTTPX |
| Relational persistence | SQLite, SQLAlchemy, Alembic |
| Document processing | PyMuPDF, python-docx, Unstructured, Markdown / HTML parsing |
| Evaluation | Custom retrieval, ingestion, and generation evaluators; LLM-as-judge |
| Frontend | HTML, CSS, vanilla JavaScript, Chart.js |
| Testing | pytest |

**Stack clarification:** The current source implementation uses Groq for LLM calls, Tavily for the optional web-search fallback, SQLite for relational persistence, and Qdrant for vector storage. OpenAI API, Redis, and LangChain are not active runtime components in the checked-in source implementation; retrieval orchestration is implemented in the project's own Python modules.

---

## 🧩 Chunking configuration

The current configuration uses adaptive BGE-M3-token-aware chunking. Defaults are configurable and should be treated as starting points rather than universal optima.

| Parameter | Configured default |
|---|---:|
| Minimum chunk size | 120 tokens |
| Target chunk size | 512 tokens |
| Maximum chunk size | 800 tokens |
| Chunk overlap | 80 tokens |
| Parent maximum | 1,200 tokens |
| Legacy fixed-size setting | 700 tokens |
| Semantic merge threshold | 0.82 (feature disabled by default) |

Child chunks support precise matching; parent context helps preserve the surrounding section during answer generation.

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

## 🧪 Run evaluation

In the source project, the retrieval evaluation CLI supports legacy-versus-v2 comparisons and failure analysis.

```bash
python scripts/retrieval_eval.py --ab
python scripts/retrieval_eval.py --failures
```

The evaluation dataset is loaded from `data/eval/questions.jsonl`. See the source project's `docs/retrieval_eval_report.md` for the committed comparison report and the evaluation implementation for metric definitions.

---

## 🚀 Run locally

### Prerequisites

- Python 3.12
- Git
- Sufficient RAM for local embedding and reranking models
- API keys for optional Groq generation and Tavily web fallback

### 1. Clone the public repository with its submodule

```bash
git clone --recurse-submodules https://github.com/OMDUBEY21/Enterprise-Knowledge-Platform-Public.git
cd Enterprise-Knowledge-Platform-Public/Enterprise-Knowledge-Platform
```

The source repository is currently private. You must have permission to access it for the submodule checkout to succeed. If you only need the public overview and screenshots, a normal clone of this repository is sufficient.

### 2. Create an environment and install dependencies

```bash
python -m venv .venv

# Windows
.venv\\Scripts\\activate

# macOS / Linux
source .venv/bin/activate

pip install -r requirements.txt
```

### 3. Configure environment variables

Copy `.env.example` to `.env` and configure the keys you need:

```env
GROQ_API_KEY=your_groq_api_key
TAVILY_API_KEY=your_tavily_api_key

QDRANT_LOCAL_PATH=data/qdrant_storage
QDRANT_URL=
QDRANT_API_KEY=
```

Groq enables LLM-powered query understanding and answer generation. Tavily enables the optional company-scoped web-search fallback. Qdrant uses embedded local storage when `QDRANT_URL` is empty.

### 4. Start the API and web application

```bash
uvicorn app.main:app --reload --port 8000
```

Open:
- Application: [http://localhost:8000](http://localhost:8000)
- API documentation: [http://localhost:8000/docs](http://localhost:8000/docs)

### 5. Run tests

```bash
pytest -q
```

---

## 📁 Source project structure

The source code is maintained in the linked submodule repository.

```text
app/
├── api/          FastAPI routes for documents, search, ask, conversations, and evaluation
├── core/         Configuration, LLM client, Qdrant client, web search, logging
├── database/     SQLAlchemy models, persistence, and evaluation CRUD
├── evaluation/   Retrieval, generation, and ingestion evaluators
├── generation/   Answer generation, ask pipeline, web-search workflow
├── ingestion/    Parsing, cleaning, metadata, chunking, quality, dedup, embeddings
├── models/       Application and ingestion schemas
└── retrieval/    Query understanding, BM25, hybrid retrieval, reranking, tracing

frontend/         HTML, CSS, and vanilla JavaScript application
tests/            Automated tests
scripts/          Evaluation and ingestion utilities
alembic/          Database migrations
docs/             Evaluation reports and technical documentation
```

---

## 💡 Engineering principles

- **Retrieval is a separate engineering problem from generation.** The system retrieves and ranks evidence before asking the LLM to formulate an answer.
- **The source of a filter matters.** Explicit user-provided constraints and inferred hints have different trust levels.
- **Chunk boundaries preserve structure.** Parsing, headings, token budgets, and parent-child links are considered before embedding.
- **Low-confidence evidence should not produce an overconfident answer.** Confidence checks and bounded retries help control unsupported generation.
- **Evaluation should be reproducible.** Metrics are tied to a versioned dataset and evaluation code rather than presented as unqualified claims.

---

## 📌 Project links

- **Public overview and screenshots:** [Enterprise Knowledge Platform — Public](https://github.com/OMDUBEY21/Enterprise-Knowledge-Platform-Public)
- **Source repository:** [Enterprise Knowledge Platform](https://github.com/OMDUBEY21/Enterprise-Knowledge-Platform)
- **Developer profile:** [OMDUBEY21](https://github.com/OMDUBEY21)

## 📄 License

The source project includes an MIT license. See the [LICENSE file](https://github.com/OMDUBEY21/Enterprise-Knowledge-Platform/blob/main/LICENSE) in the source repository.
