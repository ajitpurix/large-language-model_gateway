# LLM Gateway

A self-hosted FastAPI gateway that sits between your application and multiple LLM providers (Gemini, Groq/Llama 3, Anthropic) to reduce cost, latency, and downtime through two-layer semantic caching, rule-based complexity routing, and per-provider circuit breakers.

![CI](https://github.com/TEJASTATODE/llm-gateway/actions/workflows/ci.yml/badge.svg)
![Tests](https://img.shields.io/badge/tests-51%20passing-brightgreen)
![Python](https://img.shields.io/badge/python-3.13-blue)

**[Architecture](#architecture)** &nbsp;·&nbsp; **[Quick Start](#running-locally)** &nbsp;·&nbsp; **[API Reference](#api-reference)** &nbsp;·&nbsp; **[Interview Guide](INTERVIEW_GUIDE.md)**

---

## Why this exists

Applications calling LLM APIs directly hit three recurring issues:

1. **Duplicate cost** — repeated or paraphrased questions get billed in full every time.
2. **Overpaying for simple prompts** — greetings and basic lookups go to the same expensive model as complex coding or architecture prompts.
3. **Single-provider fragility** — when one provider degrades or fails, requests fail with it.

Point your client at this gateway instead of calling providers directly to get caching, routing, failover, and persistent analytics in one layer.

---

## Architecture

```mermaid
flowchart TB
    Client["Client / React Dashboard"]

    subgraph Gateway["LLM Gateway — FastAPI"]
        direction TB
        CacheLookup["Two-Layer Semantic Cache"]
        Router["Cost Router<br/>complexity score 1–10"]
        CB["Circuit Breaker Registry<br/>per-provider state machine"]
        Logger["Async Request Logger"]
    end

    subgraph CacheLayer["Cache Stores"]
        direction LR
        Redis[("Redis 7<br/>exact-match hash")]
        Qdrant[("Qdrant<br/>384-d cosine vector search")]
    end

    subgraph Providers["LLM Providers (BaseProvider)"]
        direction LR
        Gemini["Gemini"]
        Groq["Groq (OpenAI-compatible)"]
        Anthropic["Anthropic"]
    end

    Postgres[("PostgreSQL 15<br/>analytics logs")]

    Client -->|"POST /v1/chat/completions"| CacheLookup
    CacheLookup -->|"Layer 1: SHA-256 hash"| Redis
    CacheLookup -->|"Layer 2: MiniLM embed"| Qdrant
    CacheLookup -->|"hit"| Client
    CacheLookup -->|"miss"| Router
    Router --> CB
    CB -->|"primary / fallback"| Gemini
    CB -->|"fallback"| Groq
    CB -->|"fallback"| Anthropic
    Gemini --> Logger
    Groq --> Logger
    Anthropic --> Logger
    Logger -->|"fire-and-forget"| Postgres
    Logger --> Client
    Postgres -->|"GET /analytics"| Client
    Redis -.->|"store (TTL by domain)"| Logger
    Qdrant -.->|"upsert embedding"| Logger
```

### Request lifecycle

```mermaid
sequenceDiagram
    participant App as Client App
    participant GW as Gateway
    participant Redis
    participant Qdrant
    participant Router as Cost Router
    participant CB as Circuit Breaker
    participant LLM as Provider
    participant PG as PostgreSQL

    App->>GW: POST /v1/chat/completions
    GW->>GW: Build context key (last 3 messages)
    GW->>GW: Detect domain (code / factual / conceptual / conversational)
    GW->>Redis: Exact hash lookup
    alt Redis hit
        Redis-->>GW: Cached response
        GW-->>App: Return (0 tokens, ~19ms avg)
    else Redis miss
        GW->>Qdrant: Embed key & cosine search
        alt similarity >= domain threshold
            Qdrant-->>GW: Cached response
            GW-->>App: Return (0 tokens)
        else miss
            GW->>Router: Score complexity (1–10)
            Router-->>GW: tier (cheap / mid / powerful)
            GW->>CB: Get healthy provider order
            CB-->>GW: Next closed/half-open provider
            GW->>LLM: Forward request
            LLM-->>GW: Response + token usage
            GW-->>App: Return response
            GW--)Redis: Store async (TTL by domain)
            GW--)Qdrant: Upsert embedding async
            GW--)PG: Insert 18-field log async
        end
    end
```

---

## Key design choices

### 1. Context-aware cache keys

Embedding only the latest message causes cross-context cache collisions:

```
Conversation A: "I am a Python developer" → "tell me about Python"
Conversation B: "I love reptiles"         → "tell me about Python"
```

[`ContextBuilder`](gateway/cache/context_builder.py) joins the last 3 messages (truncating individual messages over 200 characters with `...`) before hashing or embedding:

```python
recent = messages[-self.context_window:]
parts = []
for msg in recent:
    content = msg.content
    if len(content) > 200:
        content = content[:200] + "..."
    parts.append(f"{msg.role}: {content}")
return " | ".join(parts)
```

### 2. Domain-adaptive similarity thresholds

A single global similarity threshold breaks down across query types: `"sort array ascending"` vs `"sort array descending"` scores **0.93**, while `"what is machine learning"` vs `"explain machine learning"` scores **0.78**.

[`DomainDetector`](gateway/cache/domain_detector.py) classifies the latest user message via keyword rules and applies a domain-specific threshold:

| Domain | Threshold | Redis TTL | Rationale |
|---|---:|---:|---|
| `code` | `0.96` | 7 days | Precision-critical — near-identical phrasing can mean opposite behavior |
| `conceptual` | `0.78` | 1 day | Explanations tolerate moderate rephrasing |
| `factual` | `0.75` | 1 day | Facts are stable across phrasings |
| `conversational` | `0.70` | 30 min | Casual exchanges can match loosely |

Validated at **6/6 (100%)** accuracy in [`tests/test_hit_rate.py`](tests/test_hit_rate.py).

### 3. Provider adapter pattern

All providers (`gemini`, `openai`/Groq, `anthropic`) implement [`BaseProvider`](gateway/providers/base.py) (`complete()`, `stream()`, `is_available()`) and are managed through [`ProviderRegistry`](gateway/providers/registry.py). Adding a provider means adding one adapter class and registering it.

### 4. Per-provider circuit breakers

Each provider gets its own three-state machine (`closed` → `open` → `half_open`) in [`CircuitBreaker`](gateway/routing/circuit_breaker.py) with a leaky failure counter (decrements by 1 on success in `closed`, trips at `CB_FAILURE_THRESHOLD`, default `5`, and probes recovery after `CB_RECOVERY_TIMEOUT`, default `30s`).

```mermaid
stateDiagram-v2
    [*] --> Closed
    Closed --> Open: failure_count >= 5
    Open --> HalfOpen: 30s timeout elapsed
    HalfOpen --> Closed: probe succeeds
    HalfOpen --> Open: probe fails
    Closed --> Closed: success (failure_count - 1)
```

### 5. Two-stage cost router

[`CostRouter`](gateway/routing/cost_router.py) routes requests across `cheap`, `mid`, and `powerful` tiers:

- **Stage 1 (obvious filter):** single-word replies and greetings → `cheap` (score 1); code blocks and architecture patterns → `powerful` (score 9).
- **Stage 2A (keyword scoring):** scores 1–10 using word count, complex/simple keywords (complex keywords enforce a floor of 5), domain, conversation depth, and multi-part phrasing.
- **Stage 2B (placeholder):** hook ready for an LLM classifier on the ambiguous 4–6 range.

> **Note:** On Groq (`openai` provider), tiers switch between `llama-3.1-8b-instant` (`cheap`) and `llama-3.3-70b-versatile` (`mid`/`powerful`). On Gemini, `MODEL_MAP` currently lacks tier keys (`cheap`/`mid`/`powerful`), so routed calls fall back to `gemini-2.5-flash`.

### 6. Async PostgreSQL analytics & React dashboard

- [`RequestLogger`](gateway/logger.py) writes 18 fields per request via `asyncio.create_task()` so logging does not block responses.
- `GET /analytics` returns overall stats, per-provider/tier/model breakdowns, p50/p95/p99 latencies, cache layers, 24-hour trends, and the 20 most recent requests.
- The React dashboard in [`frontend/`](frontend/src/App.jsx) provides a split-panel chat UI with inline routing/cost/cache metadata plus **Live** (2s polling) and **Historical** analytics tabs.

---

## Measured results

Numbers captured from local test runs and logged data:

| Metric | Value | Source |
|---|---|---|
| Cache hit rate | 66% | Session test via `/cache/stats` |
| Avg cache latency | 19 ms | PostgreSQL `avg_cache_latency_ms` |
| Avg provider latency | 8,875 ms | PostgreSQL `avg_provider_latency_ms` |
| Semantic threshold accuracy | 100% (6/6) | `tests/test_hit_rate.py` |
| Unit & validation tests | 51 tests | `pytest` (`.github/workflows/ci.yml`) |

```
Semantic similarity validation (tests/test_hit_rate.py):

  Q1                              Domain          Sim     Threshold  Hit    Result
  -------------------------------------------------------------------------------
  what is machine learning        factual         0.7841     0.75   True    OK
  what is recursion               factual         0.9679     0.75   True    OK
  how are you                     conversational  0.7487     0.70   True    OK
  sort ascending                  code            0.9323     0.96   False   OK
  what is ML vs cook pasta        factual         0.0000     0.75   False   OK
  explain TCP vs UDP              conceptual      0.5972     0.78   False   OK
```

---

## Tech stack

| Layer | Technology |
|---|---|
| API server | FastAPI + uvicorn |
| Exact cache | Redis 7 (`allkeys-lru`, 256 MB cap) |
| Vector store | Qdrant (cosine similarity, 384-d) |
| Embeddings | `sentence-transformers` (`all-MiniLM-L6-v2`, local CPU) |
| Analytics store | PostgreSQL 15 + `asyncpg` |
| LLM providers | Gemini (`google-genai`), Groq (`openai`), Anthropic (`anthropic`) |
| Frontend | React 19 + Vite 8 + Tailwind CSS v4 |
| Infrastructure | Docker Compose (Redis, PostgreSQL, Qdrant) |
| CI | GitHub Actions (Python 3.13) |

---

## Project structure

```text
llm-gateway/
├── gateway/
│   ├── cache/
│   │   ├── context_builder.py          # last-3-message cache key builder
│   │   ├── domain_detector.py          # keyword domain classifier & thresholds
│   │   ├── embedder.py                 # local all-MiniLM-L6-v2 wrapper & SHA-256 hash
│   │   └── semantic_cache.py           # two-layer Redis + Qdrant cache
│   ├── middleware/
│   │   └── latency.py                  # per-stage request latency tracker
│   ├── providers/
│   │   ├── base.py                     # BaseProvider ABC & dataclasses
│   │   ├── gemini.py                   # Google Gemini adapter
│   │   ├── openai_provider.py          # Groq / OpenAI-compatible adapter
│   │   ├── anthropic_provider.py       # Anthropic Claude adapter
│   │   └── registry.py                 # provider lookup & availability
│   ├── routing/
│   │   ├── circuit_breaker.py          # closed / open / half-open state machine
│   │   ├── circuit_breaker_registry.py # fallback order & breaker stats
│   │   └── cost_router.py              # hybrid complexity router & pricing table
│   ├── config.py                       # Pydantic Settings (.env loader)
│   ├── logger.py                       # async PostgreSQL logger & analytics queries
│   ├── main.py                         # FastAPI app & routes
│   └── requirements.txt
├── frontend/
│   ├── src/
│   │   ├── App.jsx                     # chat + live/historical dashboard
│   │   ├── index.css                   # Tailwind v4 entry
│   │   ├── main.jsx
│   │   └── markdown.css
│   ├── index.html
│   ├── package.json
│   └── vite.config.js
├── tests/
│   ├── test_cache.py                   # 21 tests
│   ├── test_router.py                  # 17 tests
│   ├── test_circuit_breaker.py         # 10 tests
│   └── test_hit_rate.py                # 3 tests
├── .github/workflows/ci.yml
├── .env.example
├── docker-compose.yml
├── pytest.ini
├── INTERVIEW_GUIDE.md
└── README.md
```

---

## Running locally

### Prerequisites

- Python 3.13+, Node.js 18+, Docker Desktop
- API keys: [Gemini](https://aistudio.google.com), [Groq](https://console.groq.com) (and optionally Anthropic)

### Setup

```bash
git clone https://github.com/TEJASTATODE/llm-gateway.git
cd llm-gateway

# 1. Configure environment (defaults match docker-compose.yml, incl. Postgres on port 5433)
cp .env.example .env
# Add your GEMINI_API_KEY and OPENAI_API_KEY (Groq key)

# 2. Start Redis, PostgreSQL, and Qdrant
docker compose up -d

# 3. Install & run the backend from the REPO ROOT
pip install -r gateway/requirements.txt
uvicorn gateway.main:app --reload --port 8000

# 4. Run the frontend (new terminal)
cd frontend
npm install
npm run dev
```

- Dashboard: `http://localhost:5173`
- Interactive API docs: `http://localhost:8000/docs`

> Running uvicorn from inside `gateway/` will fail because modules import via `gateway.*`. Always start it from the repository root.

### Running tests

```bash
pytest                               # all 51 tests (uses pytest.ini)
pytest tests/test_hit_rate.py -v -s  # prints similarity score table
```

---

## API reference

| Endpoint | Method | Description |
|---|---|---|
| `/v1/chat/completions` | POST | Main chat endpoint (OpenAI path, custom gateway JSON schema) |
| `/health` | GET | Status, available providers, circuit breakers, cache stats |
| `/cache/stats` | GET | Session cache hit/miss breakdown |
| `/analytics` | GET | Historical PostgreSQL analytics |
| `/providers/health` | GET | Per-provider circuit breaker states |
| `/router/stats` | GET | Router classifier flag, model pricing, provider tier map |
| `/docs` | GET | Swagger UI |

Development/testing endpoints: `POST /test/simulate-failure/{provider}`, `POST /test/break-provider/{provider}`, `POST /test/reset-provider/{provider}`, `POST /test/{provider}`.

**Example request:**

```bash
curl -X POST http://localhost:8000/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "messages": [{"role": "user", "content": "what is recursion"}],
    "preferred_provider": "gemini"
  }'
```

**Example response:**

```json
{
  "provider_used": "gemini",
  "model": "gemini-2.5-flash",
  "content": "Recursion is a programming technique...",
  "cache_hit": false,
  "cache_layer": "",
  "routing": {
    "complexity_score": 2,
    "tier": "cheap",
    "classified_by": "keyword",
    "reasoning": "simple: ['what is'] | code domain"
  },
  "cost": { "estimated_usd": 0.000357, "savings_vs_gpt4o_usd": 0.001078 },
  "tokens": { "prompt": 6, "completion": 142 },
  "latency": {
    "total_ms": 842,
    "cache_lookup_ms": 18,
    "provider_ms": 824,
    "cache_hit": false,
    "cache_layer": ""
  }
}
```

---

## Roadmap

- [ ] Wire Groq LLM classifier into Stage 2B of the cost router
- [ ] Token-level streaming via Server-Sent Events
- [ ] Enforce `GATEWAY_API_KEY` auth and per-key rate limiting
- [ ] Add `cheap`/`mid`/`powerful` tier mappings to `GeminiProvider`
- [ ] Share circuit breaker state in Redis for multi-worker deployments
- [ ] Remove/guard `/test/*` endpoints in production and configure frontend API URL via env var
