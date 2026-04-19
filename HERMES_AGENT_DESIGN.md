# Hermes Agent — Design Document

**Status:** Draft v0.1
**Owner:** TBD
**Last updated:** 2026-04-18
**Scope:** Design-only. No code changes in this repo yet. `ai-doctor-agent-main/` is not modified.

---

## 1. Purpose & Goals

Build a dedicated **Hermes Agent** — a standalone microservice powered by a self-hosted **Nous Hermes** LLM (e.g. Hermes-3 / Hermes-4) — that provides AI services for **personal health** to the existing doctor-agent backend (`ai-doctor-agent-main/backend`). The Hermes agent reasons over a user's:

- Personal **medical history** (health records, diagnoses, medications, PDFs)
- **Wearable device** data (vitals, HRV, steps, sleep, glucose, BP)
- **Diet** (nutrition analysis, food logs)
- **Exercise** (exercise plans, rehabilitation records)

It is deployed as a **Docker Compose service on the same host** as the doctor-agent and is consumed by doctor-agent's backend over REST. The Hermes agent is the AI engine; doctor-agent remains the system-of-record and UX layer.

### 1.1 Goals

1. Provide a **single orchestration service** that unifies multi-source personal-health reasoning (instead of scattering LLM calls through many services).
2. Use **Nous Hermes** as the base model for privacy-sensitive self-hosted inference.
3. Integrate with doctor-agent **without modifying its service contracts** — plug in as an additional AI provider and a new high-level agent API.
4. Support both **fine-grained tasks** (health-record analysis, symptom triage, drug-interaction check) and **long-running personal-health reasoning** (digital-twin updates, risk monitoring, intervention planning, rehab coaching).
5. Be **stateless at the request boundary** (the agent does not own the canonical DB); all persistent state stays in the doctor-agent's repositories.

### 1.2 Non-goals

- Replacing doctor-agent's repositories, routes, or models.
- Medical-device-grade certification (design is assistive, not diagnostic).
- Training or fine-tuning from scratch in v1 (optional adapter/LoRA later).
- Real-time (<200ms) streaming voice. Streaming chat tokens are in scope; voice is not.

---

## 2. Terminology

| Term | Meaning |
|------|---------|
| **doctor-agent** | Existing Node.js app at `ai-doctor-agent-main/backend`; already uses an adapter pattern (`aiServiceFactory` → `geminiService` / `openaiService` / `ernieService` / `qwenService`). |
| **Hermes LLM** | Self-hosted Nous Hermes open-weights model served via vLLM / Ollama / TGI with an OpenAI-compatible HTTP interface. |
| **Hermes Agent** | New microservice (this design) that wraps the Hermes LLM with personal-health orchestration, tool use, prompt templates, guardrails, and a REST API consumed by doctor-agent. |
| **PHP** | Personal Health Payload — a normalized JSON snapshot of a user's relevant health context, assembled from doctor-agent's `contextBuilderService` + wearable/diet/exercise extensions. |

---

## 3. Current-state Analysis (doctor-agent)

Relevant observations driving the design:

- **Adapter pattern already exists.** `ai-doctor-agent-main/backend/src/services/aiServiceFactory.js` dispatches to per-provider adapters implementing a uniform interface (see `services/adapters/README.md`): `analyzeHealthRecords`, `healthChat`, `analyzePDFDocument`, `extractTextFromImage`, `analyzeImageWithAI`, `analyzeDiet`, `analyzeSymptoms`, `checkDrugInteractions`.
- **Context building is centralized.** `contextBuilderService.js` assembles an `AIContextPayload` (user basic info, meds, recent vitals, recent chat) validated by `models/aiContextPayload.js`.
- **Domain services that call AI:** `digitalTwinService`, `healthAnalysisService`, `interventionEngineService`, `rehabilitationAssistantService`, `riskMonitoringService`, `conversationService`, `pdfCaseExtractionService`.
- **Data sources available via repositories:** `healthRecordRepo`, `medicationRepo`, `userBasicInfoRepo`, `userWearablesRepo`, `wearableStreamDataRepo`, `vitalsDailyRepo`, `exercisePlanRepo`, `nutritionAnalysisRepo`, `rehabilitationRecordRepo`, `riskAlertRepo`, `digitalTwinRepo`, `chatSessionRepo`, etc.
- **Routes already expose each capability** under `/api/*` (e.g. `/api/digital-twin`, `/api/risk-monitoring`, `/api/intervention`, `/api/rehabilitation`, `/api/health-analysis`).

**Implication:** We have two clean integration seams in doctor-agent, both of which we will use:

1. **Adapter seam** — add a thin `hermesService.js` adapter that speaks the OpenAI-compatible protocol of the Hermes LLM endpoint. This unlocks all existing per-capability flows (chat, symptoms, diet, drug interactions, etc.) to optionally route through Hermes when the user picks provider = `hermes`.
2. **Agent seam** — add a new `hermesAgentService.js` client that calls the higher-level Hermes Agent REST endpoints for multi-step personal-health reasoning (`/plan`, `/coach`, `/monitor`, `/twin`). This is called by domain services that want agentic behavior instead of a single LLM turn.

---

## 4. High-level Architecture

```
                 ┌─────────────────────────────────────────┐
                 │            doctor-agent (Node)          │
                 │  routes → services → repositories       │
                 │                                         │
                 │   aiServiceFactory  ──►  hermesService  │  (adapter seam)
                 │                           │             │
                 │   domain services   ──►  hermesAgent    │  (agent seam)
                 │                           │             │
                 └───────────────────────────┼─────────────┘
                                             │ REST (HTTP/JSON)
                                             ▼
            ┌──────────────────────────────────────────────────┐
            │              Hermes Agent (FastAPI)              │
            │  ┌──────────────┐  ┌────────────────────────┐    │
            │  │  API layer   │  │  Orchestrator (LangGraph│    │
            │  │  /v1/chat    │──│  or custom state machine)│   │
            │  │  /v1/analyze │  │                         │    │
            │  │  /v1/plan    │  │  • Prompt templates     │    │
            │  │  /v1/coach   │  │  • Tool calling         │    │
            │  │  /v1/monitor │  │  • Guardrails / PHI     │    │
            │  │  /v1/twin    │  │  • Caching / retry      │    │
            │  └──────┬───────┘  └───────────┬─────────────┘    │
            │         │                      │                  │
            │         ▼                      ▼                  │
            │  ┌──────────────┐     ┌────────────────────┐      │
            │  │  Tools       │     │  Hermes LLM client │      │
            │  │ (doctor-agent│     │  (OpenAI-compatible)│     │
            │  │  REST, RAG)  │     └─────────┬──────────┘      │
            │  └──────────────┘               │                 │
            └─────────────────────────────────┼─────────────────┘
                                              │ HTTP (localhost)
                                              ▼
                              ┌──────────────────────────────┐
                              │  LLM Runtime (vLLM / Ollama) │
                              │  Nous Hermes weights         │
                              │  GPU or CPU quantized        │
                              └──────────────────────────────┘
```

### 4.1 Compose topology (same host)

`docker-compose.yml` (new, at repo root) orchestrates three services; doctor-agent's existing compose file is not modified:

| Service | Image | Ports (host) | Notes |
|---------|-------|-------------:|-------|
| `hermes-llm` | `vllm/vllm-openai:latest` (or `ollama/ollama`) | `11434` (internal) | Serves Nous Hermes weights. GPU passthrough if available. |
| `hermes-agent` | Custom (`./hermes-agent/Dockerfile`) | `8100` | FastAPI app, calls `hermes-llm`. |
| `doctor-agent` (existing) | As-is | `8000` | Calls `http://hermes-agent:8100`. Config only — no code in this PR. |

All services share a private Docker network; only doctor-agent is exposed externally.

---

## 5. Hermes Agent — Service Design

### 5.1 Language & framework

**Python 3.11 + FastAPI.** Rationale:

- Best ecosystem for LLM orchestration (LangGraph, LlamaIndex, Instructor, Outlines).
- First-class async HTTP (httpx) for fan-out tool calls.
- Strong Pydantic typing aligns with doctor-agent's Joi-validated payloads.

Alternative considered: Node/TypeScript (same stack as doctor-agent). Rejected for v1 because Python LLM tooling is more mature; revisit if the team prefers a single-stack repo.

### 5.2 Directory layout (proposed)

```
hermes-agent/
├── Dockerfile
├── pyproject.toml
├── app/
│   ├── main.py                   # FastAPI app
│   ├── config.py                 # env, model names, endpoints
│   ├── api/
│   │   ├── v1_chat.py
│   │   ├── v1_analyze.py
│   │   ├── v1_plan.py            # intervention plans
│   │   ├── v1_coach.py           # rehab/coaching turns
│   │   ├── v1_monitor.py         # risk monitoring
│   │   └── v1_twin.py            # digital-twin updates
│   ├── orchestrator/
│   │   ├── graph.py              # LangGraph state machine
│   │   ├── personas.py           # system prompts per task
│   │   └── tools.py              # tool wrappers
│   ├── llm/
│   │   ├── client.py             # OpenAI-compatible client → hermes-llm
│   │   └── guards.py             # output parsing, retries, safety
│   ├── context/
│   │   ├── loader.py             # fetch PHP from doctor-agent
│   │   ├── schemas.py            # Pydantic: PersonalHealthPayload etc.
│   │   └── summarize.py          # token-budget compaction
│   ├── rag/
│   │   ├── store.py              # optional local vector store
│   │   └── ingest.py             # ingest user medical docs
│   └── observability/
│       ├── logging.py
│       └── metrics.py            # Prometheus counters
└── tests/
```

### 5.3 Domain capabilities (endpoints)

All endpoints accept `userId` (sanitized email, same convention as doctor-agent) and an optional `context` override. Authentication: mTLS or shared-secret header `X-Internal-Token` on the private network.

| Method | Path | Purpose | Consumer in doctor-agent |
|--------|------|---------|--------------------------|
| POST | `/v1/chat` | Turn-based health chat with streaming. | `conversationService`, `chat.js` route |
| POST | `/v1/analyze/records` | Structured analysis of uploaded records (PDF/image/text). | `healthAnalysisService` |
| POST | `/v1/analyze/diet` | Diet analysis with user-health constraints. | `healthAnalysisService`, nutrition flows |
| POST | `/v1/analyze/symptoms` | Symptom triage and next-step suggestion. | `chat.js`, `interventionEngineService` |
| POST | `/v1/analyze/drug-interactions` | Interaction/contraindication check. | `interventionEngineService` |
| POST | `/v1/plan/intervention` | Multi-day personalized intervention plan (meds + diet + exercise). | `interventionEngineService` |
| POST | `/v1/coach/rehab` | Rehab assistant turn (explain metrics, motivational guidance). | `rehabilitationAssistantService` |
| POST | `/v1/monitor/risk` | Stream-data anomaly detection and alert reasoning. | `riskMonitoringService` |
| POST | `/v1/twin/update` | Refresh digital-twin projection. | `digitalTwinService` |
| GET | `/v1/health` | Liveness probe. | compose healthcheck |
| GET | `/v1/ready` | Readiness (LLM reachable, context loader reachable). | compose healthcheck |

Each POST body shape (example for `/v1/chat`):

```jsonc
{
  "userId": "user_at_example_com",
  "message": "I felt dizzy this morning. Should I worry?",
  "language": "zh",            // 'zh' | 'en'
  "context": {                 // optional explicit context; else agent fetches
    "medications": true,
    "vitalsRecent": true,
    "chatRecent": true,
    "dietRecent": false,
    "exerciseRecent": false,
    "historyDepthDays": 30
  },
  "options": {
    "stream": true,
    "maxTokens": 1024,
    "temperature": 0.3,
    "model": "hermes-3-8b"     // optional override
  },
  "traceId": "<uuid>"
}
```

Response (non-streaming):

```jsonc
{
  "success": true,
  "response": "…",
  "citations": [ { "source": "healthRecord:abc", "snippet": "…" } ],
  "usedContext": { "medications": true, "vitalsRecent": true },
  "model": "hermes-3-8b",
  "processingTimeMs": 842,
  "traceId": "<uuid>"
}
```

Streaming uses Server-Sent Events (`text/event-stream`) with incremental `delta` chunks, terminated by a final event carrying `citations`, `usedContext`, and token usage.

### 5.4 Personal Health Payload (PHP) schema

Normalized Pydantic schema built by `context/loader.py`. Superset of doctor-agent's `AIContextPayload`, extended to cover diet and exercise.

```python
class PersonalHealthPayload(BaseModel):
    userId: str
    language: Literal["zh", "en"]
    requestedAt: datetime

    basicInfo: str                              # same as doctor-agent
    medications: Optional[str] = None
    vitalsRecent: Optional[VitalsRecent] = None
    chatRecent: Optional[str] = None

    # Extensions specific to Hermes agent
    medicalHistory: Optional[MedicalHistorySummary] = None   # PDFs/reports distilled
    wearable: Optional[WearableSnapshot] = None              # HR/HRV/sleep/steps/glucose/BP trends
    diet: Optional[DietSnapshot] = None                      # recent nutrition analyses
    exercise: Optional[ExerciseSnapshot] = None              # plan adherence, rehab progress
    riskFlags: List[RiskFlag] = []                           # active alerts from riskMonitoring
```

Each sub-schema has explicit field-level units, time windows, and a `summary` string so it can be cheaply dropped into a prompt without exceeding token budgets.

### 5.5 Context acquisition (two modes)

1. **Push mode (preferred for per-turn latency):** doctor-agent services assemble the PHP using `contextBuilderService` (extended for diet/exercise) and pass it inline in the request. Hermes agent does no fetching.
2. **Pull mode (for long-running/agentic flows):** Hermes agent calls narrow, read-only doctor-agent endpoints (new, minimal set) to pull per-dimension data with caching:
   - `GET /internal/context/basic?userId=`
   - `GET /internal/context/medications?userId=`
   - `GET /internal/context/vitals?userId=&window=7d`
   - `GET /internal/context/diet?userId=&window=7d`
   - `GET /internal/context/exercise?userId=&window=30d`
   - `GET /internal/context/history?userId=&limit=10`

Internal endpoints live on a separate router, protected by `X-Internal-Token`, and never exposed to the public CORS allowlist. They are **additive** — they can be proposed in a follow-up PR but are *not* a prerequisite for v1 if push mode covers all needs.

### 5.6 Orchestrator

A LangGraph state machine with nodes per task family. Common skeleton:

```
load_context → plan → (tool_call*)? → generate → validate → respond
```

- **load_context**: builds or receives PHP; compacts with `summarize.py` to fit token budget.
- **plan**: for agentic endpoints (`/plan/intervention`, `/monitor/risk`, `/twin/update`), the LLM decides tool calls; simple endpoints skip this node.
- **tool_call**: invokes registered tools (RAG retrieval over user's docs, arithmetic helpers, unit converters, drug-DB lookup). Each tool has a strict JSON schema enforced by `Instructor`/`Outlines`.
- **generate**: final answer generation with the chosen persona prompt.
- **validate**: guardrails — JSON schema for structured outputs; safety filter for chat; citation check (must reference PHP fields used).

### 5.7 Personas / prompt templates

Stored in `orchestrator/personas.py`, versioned. Each template interpolates the PHP and the user message. Example families:

- `system.health_chat` — warm, cautious, always recommend seeing a professional for red flags.
- `system.records_analysis` — clinical, structured JSON output.
- `system.rehab_coach` — empathetic, goal-oriented, ties back to exercise plan.
- `system.intervention_planner` — strict structured plan (meds/diet/exercise sections) matching `interventionModels.js` schema so doctor-agent can persist without reshaping.
- `system.risk_monitor` — conservative, flags anomalies with confidence + rationale.

All templates embed a **disclaimer policy** (not a substitute for licensed medical advice) and a **language policy** (zh/en per PHP).

### 5.8 LLM client

`llm/client.py` uses the OpenAI Python SDK pointed at `http://hermes-llm:8000/v1` (vLLM default) or Ollama's `/api/chat`. Features:

- Retries with exponential backoff on 5xx/timeout.
- Streaming passthrough to FastAPI SSE.
- Token-usage accounting per request (Prometheus).
- Model allowlist from config; request-level overrides validated.

### 5.9 Guardrails

- **PHI handling:** logs never include raw PHP fields; only field names and counts. A redaction layer scrubs free-text before logging.
- **Output validation:** structured endpoints use JSON schema; on parse failure, one automatic repair attempt, then hard error.
- **Safety filter:** simple keyword + model-based check for self-harm, emergency cues → returns a structured `emergency=true` flag so doctor-agent can trigger its existing `emergencyService`.
- **Citation enforcement:** for `analyze_records` and `monitor_risk`, the response must reference at least one PHP field; otherwise downgraded to "insufficient data".

### 5.10 Caching

- **Context cache** (pull mode): per-user PHP dimensions cached in-process (TTL: vitals 60s, diet 5m, history 1h). Invalidated via optional webhook `POST /v1/invalidate` from doctor-agent when a user uploads a new record.
- **Response cache**: disabled by default for chat; enabled for deterministic structured analyses keyed by `(userId, endpoint, contentHash)` with short TTL.

---

## 6. doctor-agent Integration (future PR; design only here)

Two additive files, no changes to existing behavior:

### 6.1 `backend/src/services/adapters/hermesService.js`

Implements the standard adapter contract (`isServiceAvailable`, `getAvailableModels`, `analyzeHealthRecords`, `healthChat`, `analyzePDFDocument`, `extractTextFromImage`, `analyzeImageWithAI`, `analyzeDiet`, `analyzeSymptoms`, `checkDrugInteractions`). Internally it calls the Hermes Agent's `/v1/*` endpoints and shapes the response to `{ success, analysis|response|message, ... }`.

Registration in `aiServiceFactory.js` (one line):

```js
this.adapters = { gemini, openai, ernie, qwen, hermes: hermesService };
```

Availability gate: `isServiceAvailable()` returns true when `HERMES_AGENT_URL` is set and `/v1/health` returns 200 (cached 30s).

### 6.2 `backend/src/services/hermesAgentService.js`

Higher-level client for agentic endpoints (`/plan/intervention`, `/coach/rehab`, `/monitor/risk`, `/twin/update`). Called by `interventionEngineService`, `rehabilitationAssistantService`, `riskMonitoringService`, `digitalTwinService` **behind a feature flag** (`USE_HERMES_AGENT=true`) — if off, existing single-turn LLM paths are used unchanged.

### 6.3 Configuration

New env vars consumed by doctor-agent:

| Var | Default | Meaning |
|-----|---------|---------|
| `HERMES_AGENT_URL` | `http://hermes-agent:8100` | Base URL of Hermes agent. |
| `HERMES_AGENT_TOKEN` | — | Shared secret for `X-Internal-Token`. |
| `HERMES_DEFAULT_MODEL` | `hermes-3-8b` | Override per request allowed. |
| `USE_HERMES_AGENT` | `false` | Feature flag for agentic paths. |

No existing env vars or defaults change.

---

## 7. Model Selection

Primary candidate: **NousResearch Hermes 3 8B** (good reasoning, fits on a single 16 GB GPU with 4-bit quant; or Apple-Silicon / CPU via Ollama Q4_K_M for development). Upgrade path:

| Tier | Model | VRAM (Q4) | Use case |
|------|-------|-----------|----------|
| Dev/CPU | Hermes-3-8B (Ollama, Q4_K_M) | ~6 GB RAM | Local dev, latency tolerant |
| Prod (small) | Hermes-3-8B (vLLM, bf16) | 1× 24 GB GPU | Single-host prod, ≤50 RPS |
| Prod (large) | Hermes-3-70B or Hermes-4 | 2× 80 GB GPU | Multi-user, complex planning |

All runtimes expose an OpenAI-compatible `/v1/chat/completions`, so switching is a config change only.

Fallback policy: if Hermes returns an error or times out, doctor-agent's `aiServiceFactory` falls back to its existing default provider per `aiProviderConfig`.

---

## 8. Security & Privacy

- **Network isolation:** `hermes-llm` and `hermes-agent` listen only on the Docker private network. Only doctor-agent's existing port is exposed externally.
- **AuthN/Z (service-to-service):** shared-secret header on all `/v1/*` and internal pull endpoints. Rotate via env.
- **PHI minimization:** push mode preferred; only fields whose `context.*=true` flags were set are included. Pull mode cached in-memory only, never to disk.
- **Logging:** structured JSON, field-name/length only for PHP. A sample-based full-prompt log is available under a `DEBUG_PROMPTS=1` env for local development only.
- **At-rest:** no persistent DB in Hermes agent (except optional local RAG index under `/data` with user-scoped namespaces, encrypted volume).
- **Data boundary:** no outbound internet calls from `hermes-llm` or `hermes-agent` by default (Docker network policy); RAG retrieval hits local store only. Managed-endpoint fallback is explicitly disabled.
- **Disclaimers:** every user-facing response carries a medical-advice disclaimer appropriate to `language`.

---

## 9. Observability

- **Metrics (Prometheus):** per-endpoint request count, latency P50/P95, token usage in/out, cache hit-rate, LLM error rate, tool-call counts.
- **Tracing:** `traceId` forwarded from doctor-agent; OpenTelemetry exporter optional.
- **Health probes:** `/v1/health` (process alive), `/v1/ready` (LLM reachable, can compose PHP).
- **Dashboards:** Grafana JSON shipped with the repo (future PR).

---

## 10. Performance Targets (v1)

| Endpoint | P95 latency | Notes |
|----------|------------:|-------|
| `/v1/chat` (non-stream) | < 4 s at 8B | Tune `maxTokens`. |
| `/v1/chat` (stream, first token) | < 800 ms | vLLM. |
| `/v1/analyze/records` (single PDF, text) | < 8 s | Image parsing handled by doctor-agent before posting. |
| `/v1/plan/intervention` | < 15 s | Multi-step agentic. |
| `/v1/monitor/risk` (200 stream points) | < 5 s | Pre-summarize to fit budget. |

Throughput target: 10 concurrent users on a single 24 GB GPU with Hermes-3-8B.

---

## 11. Rollout Plan

**Milestone M0 — Design sign-off (this doc).**

**Milestone M1 — Skeleton Hermes Agent.**

- FastAPI app with `/v1/health`, `/v1/chat` (non-stream) wired to an Ollama sidecar running Hermes-3-8B Q4.
- Docker Compose file at repo root; private network.
- Shared-secret auth; basic logging.

**Milestone M2 — Adapter integration (doctor-agent side).**

- Add `hermesService.js` adapter; register in `aiServiceFactory`.
- No default-provider change; users can opt-in via existing user-settings UI (provider = `hermes`).
- E2E test: health chat through doctor-agent → Hermes.

**Milestone M3 — Personal-health context.**

- Extend `contextBuilderService` (doctor-agent) to produce diet/exercise snapshots.
- Implement `PersonalHealthPayload` in Hermes agent + push-mode acceptance.
- Add `/v1/analyze/{records,diet,symptoms,drug-interactions}`.

**Milestone M4 — Agentic endpoints.**

- `/v1/plan/intervention`, `/v1/coach/rehab`, `/v1/monitor/risk`, `/v1/twin/update`.
- Introduce `hermesAgentService.js` in doctor-agent behind `USE_HERMES_AGENT` flag.
- Migrate one domain service at a time (start with `rehabilitationAssistantService`).

**Milestone M5 — Pull mode + caching + RAG.**

- Add read-only `/internal/context/*` endpoints in doctor-agent.
- Optional local RAG over user's uploaded PDFs (ingest on upload webhook).

**Milestone M6 — Hardening.**

- Prometheus + Grafana dashboard.
- Fallback & circuit breaker in `aiServiceFactory`.
- Load test to performance targets.

---

## 12. Risks & Open Questions

| # | Risk / question | Mitigation / owner |
|---|-----------------|---------------------|
| R1 | Self-hosted 8B quality lags Gemini/GPT on Chinese medical content. | Benchmark a small eval set across providers in M2; keep fallback on. |
| R2 | GPU availability on the target host unknown. | Support CPU (Ollama Q4) in dev; document minimum hardware per tier. |
| R3 | Divergence between Hermes structured output and doctor-agent Joi schemas. | Validate at the adapter boundary; unit tests that feed Hermes responses into existing `validateInterventionCollection`, etc. |
| R4 | Extending `contextBuilderService` for diet/exercise touches doctor-agent. | Explicitly scoped as its own PR in M3; push-mode design keeps Hermes independent meanwhile. |
| R5 | Streaming SSE compatibility with doctor-agent's current chat route. | Verify in M2; fall back to non-stream for v1 if needed. |
| Q1 | Do we need multi-tenant isolation beyond `userId` in RAG? | TBD; default to per-user namespace. |
| Q2 | Should digital-twin state be persisted inside Hermes or stay in doctor-agent's `digitalTwinRepo`? | Proposal: stay in doctor-agent (single source of truth). |
| Q3 | Language routing — detect or always honor PHP `language`? | Honor PHP; detection is an optional pre-step. |
| Q4 | Do we expose Hermes tools (RAG/drug-DB) to other providers too? | Out of scope for v1. |

---

## 13. Appendix A — Mapping of Hermes endpoints to doctor-agent call sites

| doctor-agent caller | Current behavior | After Hermes integration |
|---------------------|------------------|--------------------------|
| `conversationService.healthChat` | `aiServiceFactory.healthChat` → per-provider | Optional `provider: 'hermes'` → `/v1/chat` |
| `healthAnalysisService.analyzeDocument` | `aiServiceFactory.analyzeHealthRecords` | `provider: 'hermes'` → `/v1/analyze/records` |
| `healthAnalysisService.analyzeDiet` | `aiServiceFactory.analyzeDiet` | `provider: 'hermes'` → `/v1/analyze/diet` |
| `interventionEngineService.*` | Multiple `aiServiceFactory` calls | Under `USE_HERMES_AGENT`, single call → `/v1/plan/intervention` |
| `rehabilitationAssistantService.*` | `aiServiceFactory.healthChat` with custom prompts | `/v1/coach/rehab` |
| `riskMonitoringService.*` | `aiServiceFactory` for anomaly narrative | `/v1/monitor/risk` |
| `digitalTwinService.*` | `aiServiceFactory` for projections | `/v1/twin/update` |

---

## 14. Appendix B — Example compose file (illustrative, not committed)

```yaml
# docker-compose.yml (repo root, illustrative)
services:
  hermes-llm:
    image: ollama/ollama:latest
    volumes: ["ollama:/root/.ollama"]
    networks: [hermes_net]
    # GPU passthrough optional:
    # deploy: { resources: { reservations: { devices: [{ capabilities: ["gpu"] }] } } }

  hermes-agent:
    build: ./hermes-agent
    environment:
      HERMES_LLM_BASE_URL: "http://hermes-llm:11434/v1"
      HERMES_MODEL: "nous-hermes2"
      INTERNAL_TOKEN: "${HERMES_INTERNAL_TOKEN}"
      DOCTOR_AGENT_BASE_URL: "http://doctor-agent:8000"
    depends_on: [hermes-llm]
    networks: [hermes_net, public_net]
    ports: ["127.0.0.1:8100:8100"]   # dev-only; prod removes host binding

  # doctor-agent (existing) is referenced only to show the network wiring;
  # we do NOT modify its compose file in this design.
  # doctor-agent:
  #   networks: [hermes_net, public_net]
  #   environment:
  #     HERMES_AGENT_URL: "http://hermes-agent:8100"
  #     HERMES_AGENT_TOKEN: "${HERMES_INTERNAL_TOKEN}"
  #     USE_HERMES_AGENT: "true"

networks:
  hermes_net: { internal: true }
  public_net: {}

volumes:
  ollama: {}
```

---

## 15. Acceptance Criteria for v1

1. `docker compose up` on a fresh host starts `hermes-llm` + `hermes-agent` and passes both health probes.
2. `POST /v1/chat` with a minimal PHP returns a zh/en answer within performance targets.
3. Setting `provider: 'hermes'` in doctor-agent's existing health-chat flow produces an answer end-to-end.
4. Feature flag `USE_HERMES_AGENT=true` routes `rehabilitationAssistantService.explainClinicalMetrics` through `/v1/coach/rehab` and returns a validated response.
5. No change in doctor-agent's default provider; disabling Hermes reverts behavior exactly.
6. Logs contain no raw PHI fields at default log level.
