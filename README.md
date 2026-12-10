# Enterprise AI Knowledge Assistant

A production-oriented internal knowledge assistant that lets employees chat with company documents while enforcing **permission-based retrieval**, **inline citations**, and a **thumbs-up/down feedback loop**.

**Tech stack**

| Layer | Technology |
|-------|------------|
| Backend | FastAPI, SQLAlchemy, LangChain |
| Vector + relational store | PostgreSQL + pgvector |
| Auth / RBAC | JWT + role-based document ACLs |
| Frontend | React (Vite) + React Markdown |
| Embeddings / LLM | OpenAI (configurable) |

---

## Key Features

1. **Permission-aware RAG**  
   Retrieval is filtered *inside* the SQL/vector query by the user’s roles. Unauthorized chunks never reach the LLM.

2. **Inline citations**  
   Every answer includes numbered source references (document title, page, snippet, relevance score). Users can expand citations.

3. **Feedback mechanism**  
   Thumbs up / thumbs down on every assistant message. Feedback is stored with the message and the chunk IDs used, enabling later re-ranking or fine-tuning.

4. **Document ingestion**  
   Upload PDF, DOCX, or plain text. Chunks are embedded and linked to allowed roles.

5. **RBAC**  
   Users have one or more roles (`hr`, `engineering`, `finance`, `exec`, `all_staff`, …). Documents are visible only to matching roles (or `all_staff`).

---

## Architecture (high level)

```
User (React) 
    │  JWT
    ▼
FastAPI
    ├── Auth / RBAC
    ├── Document ingestion → chunk + embed → PostgreSQL (pgvector)
    └── Chat
          ├── Permission-filtered vector search (roles ∩ document ACLs)
          ├── Context assembly + citations
          ├── LLM generation (LangChain)
          └── Feedback storage
```

**Security note:** Permissions are enforced at retrieval time (pre-filter), not after the fact. This is the recommended pattern for enterprise RAG.

---

## Quick Start

### 1. Start PostgreSQL with pgvector

```bash
docker compose up -d
```

### 2. Backend

```bash
cd backend
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt

cp .env.example .env
# Edit .env and set OPENAI_API_KEY

# Seed roles + demo users
python ../scripts/seed.py

# Run API
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

API docs: http://localhost:8000/docs

### 3. Frontend

```bash
cd frontend
npm install
npm run dev
```

Open http://localhost:5173

### 4. Ingest sample documents

Use the Swagger UI (`/docs`) or `curl`:

```bash
# Login first
TOKEN=$(curl -s -X POST http://localhost:8000/api/auth/login \
  -d "username=admin@company.com&password=admin123" | jq -r .access_token)

# Upload employee handbook (visible to all_staff)
curl -X POST http://localhost:8000/api/documents/upload \
  -H "Authorization: Bearer $TOKEN" \
  -F "file=@../sample_docs/employee_handbook.txt" \
  -F "title=Employee Handbook 2025" \
  -F "allowed_roles=all_staff" \
  -F "sensitivity=internal"

# Engineering guide (engineering only)
curl -X POST http://localhost:8000/api/documents/upload \
  -H "Authorization: Bearer $TOKEN" \
  -F "file=@../sample_docs/engineering_onboarding.txt" \
  -F "title=Engineering Onboarding Guide" \
  -F "allowed_roles=engineering" \
  -F "sensitivity=internal"

# Finance policy (finance + exec)
curl -X POST http://localhost:8000/api/documents/upload \
  -H "Authorization: Bearer $TOKEN" \
  -F "file=@../sample_docs/finance_expense_policy.txt" \
  -F "title=Expense & Travel Policy" \
  -F "allowed_roles=finance,exec" \
  -F "sensitivity=confidential"
```

---

## Demo Accounts

| Email | Password | Roles |
|-------|----------|-------|
| alice@company.com | password123 | all_staff, engineering |
| bob@company.com | password123 | all_staff, hr |
| carol@company.com | password123 | all_staff, finance, exec |
| admin@company.com | admin123 | all roles + admin |

**Try this:**

- Log in as **Alice** (engineering) → she can see the Employee Handbook + Engineering Onboarding, but **not** the Finance Expense Policy.
- Log in as **Carol** (finance) → she can see the Handbook + Expense Policy, but **not** Engineering Onboarding.
- Ask “What is the per diem for international travel?” as Alice → she should receive a “no authorized documents” style response.
- Ask the same question as Carol → she gets a grounded answer with citations.

---

## API Overview

| Method | Path | Description |
|--------|------|-------------|
| POST | `/api/auth/login` | OAuth2 password login → JWT |
| POST | `/api/auth/register` | Register user + assign roles |
| GET | `/api/auth/me` | Current user profile |
| POST | `/api/documents/upload` | Upload + ingest document with ACL |
| GET | `/api/documents` | List documents visible to current user |
| POST | `/api/chat` | Ask a question (permission-aware RAG) |
| POST | `/api/feedback` | Thumbs up/down on an answer |
| GET | `/api/chat/sessions` | List conversation history |

---

## How Permission Filtering Works

```sql
SELECT c.*, 1 - (c.embedding <=> :query_embedding) AS score
FROM document_chunks c
JOIN documents d ON d.id = c.document_id
WHERE d.is_active = true
  AND EXISTS (
    SELECT 1
    FROM document_roles dr
    JOIN roles r ON r.id = dr.role_id
    WHERE dr.document_id = d.id
      AND r.name = ANY(:user_roles)   -- includes "all_staff"
  )
ORDER BY c.embedding <=> :query_embedding
LIMIT :k;
```

The user’s roles are injected into the query. Chunks from documents the user is not allowed to see are never returned and therefore never appear in the prompt.

---

## Feedback Loop

When a user clicks 👍 or 👎:

- A `Feedback` row is stored linked to the `ChatMessage`.
- The chunk IDs that were used for that answer are recorded.
- Downstream you can:
  - Weight highly-rated chunks higher in ranking.
  - Use negative feedback as hard negatives for re-ranker training.
  - Surface low-rated questions as knowledge gaps to content owners.

---

## Extending the System

- **Hybrid search** – add a `tsvector` column and Reciprocal Rank Fusion.
- **Row-Level Security (RLS)** – push the permission filter into PostgreSQL RLS policies for defense-in-depth.
- **Pinecone / other vector DBs** – swap the retrieval layer while keeping the same ACL metadata pattern.
- **SSO** – replace the simple JWT login with OIDC (Entra ID, Okta, etc.) and map groups → roles.
- **Celery workers** – move ingestion and re-embedding to background tasks.
- **Audit log** – log every retrieval (user, query, document IDs returned) for compliance.

---

## Project Structure

```
enterprise-knowledge-assistant/
├── backend/
│   ├── app/
│   │   ├── main.py          # FastAPI routes
│   │   ├── models.py        # SQLAlchemy models (User, Role, Document, Chunk, Feedback…)
│   │   ├── schemas.py       # Pydantic models
│   │   ├── auth.py          # JWT + password helpers
│   │   ├── rag.py           # Permission-aware retrieval + generation
│   │   ├── ingestion.py     # PDF/DOCX/TXT → chunks → embeddings
│   │   └── database.py
│   ├── requirements.txt
│   └── .env.example
├── frontend/                # React + Vite chat UI
├── sample_docs/             # Ready-to-ingest example documents
├── scripts/seed.py          # Bootstrap roles & demo users
├── docker-compose.yml       # PostgreSQL + pgvector
└── README.md
```

---

## License

MIT – use freely inside your organization.