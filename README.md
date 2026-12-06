# Legal Intake FastAPI Lab

<!-- BACKEND_SERIES:START -->
## Spring Boot Development Series

Related public projects from Java/JDBC foundations through Spring Boot APIs, observability, and applied AI backends, including the Python companion and async-refactor design. **The bold row is this repository.** Every project link opens `main`.

| Focus | Project | What it covers |
| --- | --- | --- |
| Java 21 foundation | [Cafe Order: JDBC/MySQL and Virtual Threads](https://github.com/ai-agent-orchestrator/java21-cafe-order-virtual-thread/tree/main) | Order persistence, JDBC CRUD, foreign keys, and virtual-thread execution traces. |
| JSON request/response | [Spring Boot JSON RequestBody Practice](https://github.com/ai-agent-orchestrator/spring-boot-json-requestbody-practice/tree/main) | JSON-to-record DTO mapping, validation, controller/service separation, and virtual-thread request handling. |
| Error contracts | [Spring Boot API Error Contract Practice](https://github.com/ai-agent-orchestrator/spring-boot-api-error-contract-practice/tree/main) | Predictable JSON errors for validation, business rules, and external API failures, with error codes and trace IDs. |
| Monitoring foundations | [Spring Boot REST API Monitoring Practice](https://github.com/ai-agent-orchestrator/spring-boot-rest-api-monitoring-practice/tree/main) | Actuator and Micrometer metrics, Prometheus collection, and the Grafana/alerting workflow. |
| JPA N+1 experiment | [Spring Boot JPA N+1 Observability Practice](https://github.com/ai-agent-orchestrator/spring-boot-api-observability-practice/tree/main) | Compare lazy loading with fetch join through Postman, SQL logs, and Prometheus SQL-count metrics. |
| Integrated security observability | [AI Agent Security Observability Lab](https://github.com/ai-agent-orchestrator/ai-agent-security-observability-lab/tree/main) | Develop the N+1 cost-signal baseline into agent behavior metrics, combined risk patterns, and a guardrail-ready policy checker. |
| Spring Boot + React integration | [Legal Procedure Viewer Assignment](https://github.com/ai-agent-orchestrator/legal-procedure-viewer-assignment/tree/main) | Legal reference APIs, a React viewer, JWT access rules, and Postman contracts. |
| Applied AI backend | [Legal AI Intake System](https://github.com/ai-agent-orchestrator/legal-ai-intake-system/tree/main) | Legal intake workflows with layered security, staged cost accounting, failure handling, and an operator dashboard. |
| **Python companion · current project** | **[Legal Intake FastAPI Lab](https://github.com/ai-agent-orchestrator/legal-intake-fastapi-lab/tree/main)** | FastAPI intake, security actions, and legal marketing workflows alongside the Spring-based projects. |
| Async refactor design | [Spring Boot Virtual Threads + FastAPI asyncio](https://github.com/ai-agent-orchestrator/spring-fastapi-async-refactor/tree/main) | Design, study notes, and phase specifications for virtual threads, asyncio, timeouts, and concurrency limits. Implementation is separate from this design repository. |

<!-- BACKEND_SERIES:END -->

**English** | [한국어](README.ko.md)

<!-- PROJECT_EVOLUTION:START -->
## Development Principles and Project Evolution

**Projects 1, 2 and 3 were built with the original 10 AI Technical PM operating principles. Building on them, the plan is to apply the evolved designed + grilled + feedbacked Loop + Graph methodology to the second-stage commercial development of Legal AI.** The table below connects the existing work, the new methodology and the follow-up plan in order.

| Step | Principle / repository | Key work and direction |
|---|---|---|
| **0. Applied development principles** | [**AI Technical PM Operating Principles**](https://github.com/ai-agent-orchestrator/ai-technical-pm-checklist#ai-technical-pm-operating-principles) | Technical-PM and market-driven positioning, development practices for the AI era, flexibility early and commitment late, and a balance of development, operations and verification. These **10 operating principles** cover understanding the top, middle and detailed structure, connecting events to code, verifying each module's completion, stopping on errors and building the final deliverable. |
| **First development set · 1–3** | **Built with the original 10 operating principles** | The three public projects below apply the principles from step 0. They progress from a service foundation, to Python feature extension and verification, to a reusable RAG and research module. |
| **1. Legal AI service foundation** | [**legal-ai-intake-system**](https://github.com/ai-agent-orchestrator/legal-ai-intake-system#readme) | **A Spring Boot prototype for legal intake and consultation preparation.** It connects guided intake, case classification, preparation materials, public-information search, lawyer assignment, status and internal notes. It also covers authentication, role and inquiry access control, input/session/output security, personal-data masking, cost control, operations and marketing summaries, and observability for risk history, incidents and metrics. [Final report PDF (Korean)](https://github.com/ai-agent-orchestrator/legal-ai-intake-system/blob/main/docs/presentation-pdfs/LEGAL_AI_INTAKE_TEAM_PROJECT_REPORT_FINAL_2026-10-26.pdf). |
| **2. Python extension and verification** | [**legal-intake-fastapi-lab**](https://github.com/ai-agent-orchestrator/legal-intake-fastapi-lab#readme) | **Verifies intake, asynchronous guidance and legal marketing on FastAPI alone.** It connects nine security actions (context, session risk, input policy, masking, execution capacity, budget, output policy, marketing review, risk record) with the flow acquire capacity → reserve budget → call → settle → release. The scope is capped at **11 APIs**, including posts, reviews, the M01 summary and the M02 reply draft. Only checked drafts are returned, with no automatic external publishing. Search and RAG live in repository 3. |
| **3. Reusable RAG and research design** | [**langchain-rag-research-agent**](https://github.com/ai-agent-orchestrator/langchain-rag-research-agent#readme) | **Search, briefing and research modules extended from the former `python-memvid-guardrail`.** Because memvid writes were unstable in the test environment, **Chroma-based RAG is the development default**. The design includes keyword + vector hybrid search and reranking, protected spans, token budgets and stopping generation when there is no evidence. **LangGraph State and edges** control branching, retries, stops and cost. Research is divided into plan → search for supporting, opposing and limiting evidence → extract and compare → search again for gaps → write and verify. Domain filters are separated from security adapters. For the **three signals (golden-rule edge, similarity, surprisal)** only the public structure is provided. Calibrated weights, gates and later engine work are private, and synthetic or rule-based tests are kept distinct from real-model quality verification. |
| **Evolved methodology · applied to stage 2** | [**designed + grilled + feedbacked Loop + Graph**](https://github.com/ai-agent-orchestrator/ai-agent-orchestrator/blob/main/README.md) | Based on the experience from 1–3, it repeats design → questioning and verification → planning → feedback → whole-structure review → implementation. The plan is to combine the `/draft → /grillme → /plan → /feedback → /zoomout → /nightcoding` loop with a Graph of modules, dependencies and verification paths, so that module verification and whole-system integration and refactoring proceed together. [Methodology and visuals](https://github.com/ai-agent-orchestrator/ai-agent-orchestrator/blob/main/README.md) · [Loop + Graph guide](https://github.com/ai-agent-orchestrator/ai-agent-orchestrator/blob/main/docs/loop-graph-dark.pdf). |
| **Stage 2 plan · Legal AI commercialization** | **Spring + FastAPI integration → [legal-ai-intake-final](https://github.com/ai-agent-orchestrator/legal-ai-intake-final) (private · commercial)** | **The Spring + FastAPI integration and private commercialization step is the second-stage Legal AI plan, and its development repository is [legal-ai-intake-final](https://github.com/ai-agent-orchestrator/legal-ai-intake-final) (private · commercial).** It is **planned to be developed with the evolved Loop + Graph methodology** above, reusing the security and search modules verified in 1–3 and connecting Spring authentication, authorization and business boundaries with FastAPI AI processing (the follow-up direction of `spring-fastapi-async-refactor`). This is a follow-up development and release plan to grow it into a Legal AI with a domain ontology, its own database and layered security. [Where Legal AI fits and the shared development foundation](https://github.com/ai-agent-orchestrator/ai-agent-orchestrator/blob/main/README.md). |

### Methodology Evolution and the Stage 2 Legal AI Plan

[![Evolution flow: updating Loop + Graph from experience and applying it to the next development and commercialization](assets/methodology/loop-graph-evolution.png)](assets/methodology/loop-graph-evolution.png)

[![Multi-Agent Core, Legal AI and Medical AI on the shared designed + grilled + feedbacked Loop + Graph foundation](assets/methodology/three-domains-loop-graph.png)](assets/methodology/three-domains-loop-graph.png)

**The stage 2 plan in this document is the Legal AI area of the second diagram.** The plan is to reuse the results of 1–3, apply the evolved methodology, and continue into Spring + FastAPI integration and a separate private commercial Legal AI. [Methodology source](https://github.com/ai-agent-orchestrator/ai-agent-orchestrator/blob/main/README.md)

<!-- PROJECT_EVOLUTION:END -->

A public FastAPI project for consultation preparation and legal marketing drafts. The required scope of this repository is **the existing intake/guidance Python actions, nine security actions, and legal-marketing hardening**. The app is capped at **11 HTTP operations**, including the existing MVP.

LangChain, LangGraph, LangSmith, RAG, embeddings, vector search and memvid are **not required here**; they are **completed separately in [langchain-rag-research-agent](https://github.com/ai-agent-orchestrator/langchain-rag-research-agent)**. (See [7. RAG and search separation](#7-rag-and-search-separation).)

## 1. Scope

| Area | In scope | Out of scope (moved to the research repo) |
|---|---|---|
| Intake/guidance | Create/retrieve intake, async guidance from stored facts | Retrieval-grounded guidance generation |
| Security | All nine security actions plus capacity, budget and settlement handling | RAG document inspection and evidence gating |
| Marketing | Posts, reviews, M01 summary, M02 reply draft, `check_marketing_response` | Marketing drafts using retrieval results |
| Retrieval/generation | Existing OpenAI async adapter and fake client | LangChain, LangGraph, LangSmith, E5, memvid, Llama |

**Completion means actions are implemented, integrated and pass tests.** A plan document or a successful sample run is not completion.

## 2. Current status

| Area | Status |
|---|---|
| Root MVP | Three APIs: synchronous create/retrieve and asynchronous guidance; 23 original tests |
| Selected foundation `4fcc698` | Decision DTOs, immutable context, admission manager, budget ledger, risk store |
| L01 NeMo wrapper / L02 context and session risk | Security input-action foundation implemented; real NeMo tests are run separately ([record](docs/L01_L02_IMPLEMENTATION.md)) |
| Nine security actions | All nine implemented and integrated on `feat/marketing-actions`, including the standalone marketing core and thin adapter. [Status and limitations](docs/MARKETING_IMPLEMENTATION_2026-11-09.md) |
| Marketing board and M01/M02 | Connected to the 11-operation serving app. Only checked, masked drafts are returned/stored; no external publishing |
| RAG/search code | Still in the repository but out of scope here; to be moved to the research repo |

Defined phone, email and national-ID patterns are masked before storage. Guidance rechecks and masks stored input before provider transmission, then inspects the complete output, masks it and validates context before returning. Registration policy blocks return HTTP 200 with `blocked=true` without saving. Registration and guidance accept an optional `X-Session-ID` grouping key, which is not authentication. Normal response shapes and the existing three APIs remain unchanged.

Security/marketing regression passed **214 local cases on Python 3.14 and 285 cases including real NeMo on Python 3.12**, excluding RAG tests. Standalone policy cores use only the standard library and pass isolated file-import tests. Existing RAG failures were neither fixed nor rerun here; this is not a full-repository pass. Real NeMo with a fake provider is distinct from paid live generation. [Implementation, logs and masking measurements](docs/MARKETING_IMPLEMENTATION_2026-11-09.md).

Keep recovery branch `wip/codex-legal-snapshot` separate from `main`.

`create_app` preserves the three-operation MVP below. The serving target `app.main:app` uses `create_full_app` and exposes all eleven operations.

| MVP API | Execution | Contract |
|---|---|---|
| POST `/api/intakes` | `def` | 201, invalid input 422 |
| GET `/api/intakes/{intake_id}` | `def` | 200, missing intake 404 |
| POST `/api/intakes/{intake_id}/guidance` | `async def` | Stored-fact guidance, provider failure 502 |

In-memory records disappear on restart. Fake/mock tests and real provider verification are recorded separately.

## 3. All nine security actions are required

| Action | Responsibility |
|---|---|
| `validate_request_context` | Bind request, snapshot and response |
| `check_session_risk` | Inspect accumulated risk and existing session blocks |
| `check_input_policy` | Legal abuse, jailbreak, injection, secrets and privacy checks |
| `mask_personal_data` | Defined PII transformations before storage/transmission/publication |
| `check_generation_admission` | Bounded concurrency, waiting capacity and timeout |
| `check_request_budget` | Atomic budget check and reservation |
| `check_output_policy` | Inspect the complete output |
| `check_marketing_response` | Flag guarantee/exaggeration wording for human review |
| `record_risk_event` | Record confirmed policy blocks without duplication |

The service owns capacity acquisition, budget reservation, calling, settlement and release, including timeout/cancellation cleanup. All nine actions are integrated at their applicable boundaries. Marketing uses full-output policy checking, marketing review, final masking and context validation. Paid live-provider calls remain unverified.

### Marketing hardening: `check_marketing_response`

**M01 summaries and M02 reply drafts must pass `check_marketing_response` after full output inspection**, followed by final masking and context validation. Mark guarantee/exaggeration claims for review and return only a sanitized draft. Never publish externally automatically.

Test normal wording, guarantees, negated/quoted claims, PII and checker failures, including mixed-negation bypass cases. Running the sample does not establish completion of AI security integration.

Internal decisions are `ALLOW/BLOCK/TRANSFORM/REVIEW`; reasons are `reasonCode/detailCode`. Distinguish existing `COST_LIMIT_BLOCKED` and `DYNAMIC_SESSION_BLOCKED` from new proposals. Do not claim complete PII coverage or automated legal-advertising compliance.

## 4. At most 11 application APIs

The serving app `app.main:app` implements the following eleven operations. The legacy MVP factory remains separately tested without changing its existing three-path regression test.

| Group | Operations | Count |
|---|---|---|
| Existing intake | Create, retrieve, guidance | 3 |
| Health | GET `/health` | 1 |
| Posts | POST/GET `/api/posts`, GET `/api/posts/{postId}` | 3 |
| Reviews | POST/GET `/api/posts/{postId}/reviews` | 2 |
| Marketing AI | POST `/api/posts/{postId}/ai-summary`, POST `/api/reviews/{reviewId}/reply-draft` | 2 |
| Total | Method/path combinations | **11** |

The older 21-API design is a historical candidate list. Do not add independent chat/SSE, post edit/delete, standalone guardrail APIs or search APIs. Keep synchronous comparisons in a separate learning app.

## 5. Development order and learning baseline

Order: **finish the nine security actions → service boundaries (capacity, budget, settlement) → posts/reviews → M01/M02 with marketing checks → regression and integration tests.**

Keep the foundational review/reply example brief:

1. In an empty folder: `uv init`, `uv add "fastapi[standard]"`, package folders and `entrypoint = "app.main:app"`.
2. Entity → dictionary repository → DTO → exceptions/handlers → service → dependency functions → router → `main.py`.
3. `uv add pydantic-settings openai` → settings → LLM client → reply service → dependencies → async handler → lifespan. Existing config/client examples may be reused.

Acceptance: `uv run fastapi dev`, three APIs in Swagger/Postman, 201/422/404, a reply based on the saved review and `MainThread` in the real server log. The [separate review example](ohgi-review-server/README.md) is not the root intake app.

Extensions: rating-based tone (1–2 apology/empathy, 3 empathy/improvement, 4–5 thanks), storing inspected replies and returning them on review lookup, and a separate `def`/sync-client comparison. Main M02 remains async and all ratings pass marketing checks.

Never commit `.env`. For foundational learning, construct and explain the layers yourself; use AI for data structures, syntax and error interpretation. Consult existing HOWTO-chap01/02/03 notes as needed.

## 6. Run the current MVP

From the repository root; do not run `uv init` again:

```powershell
uv sync --python 3.14
$env:FAKE_LLM = "true"
$env:GUARDRAIL_BACKEND = "local"
uv run fastapi dev
```

Swagger: [http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs)

```powershell
uv run pytest -q -m "not nemo"
```

Verify real OpenAI credentials and model access separately. The [L01/L02 record](docs/L01_L02_IMPLEMENTATION.md) describes the dedicated security runtime and full test procedure.

## 7. RAG and search separation

The following are **collected and completed separately in [langchain-rag-research-agent](https://github.com/ai-agent-orchestrator/langchain-rag-research-agent)**. Do not add them here.

- LangChain, LangGraph, LangSmith
- RAG, embeddings (E5), Chroma vector search (memvid is excluded from the default development path because it was unstable in the test environment)
- Llama generation adapter and synthetic-document retrieval evaluation

Candidates to move (re-verify paths at move time):

| Area | Path |
|---|---|
| App code | `app/rag/` |
| Runtime | `rag-runtime/` |
| Scripts | E5/memvid/retrieval-evaluation files under `scripts/` |
| Data and tests | `fixtures/rag/`, `tests/rag/`, `tests/test_rag_b03_b05.py` |
| Docs | `docs/RAG_*.md`, `docs/CLAUDE_RAG_DESIGN_REVIEW.md`, `docs/EMBEDDING_RETRIEVAL_STUDY.md`, `docs/evidence/` |

Until the move is complete these files remain in the repository but **are not part of this repository's completion criteria.** Afterwards the research repo can reuse the security actions as a shared module if needed.

## References

- [Security migration target](docs/SECURITY_MIGRATION_PLAN.md) · [Marketing board contract](docs/LEGAL_MARKETING_BOARD.md)
- [Local L01/L02 scope and verification record](docs/L01_L02_IMPLEMENTATION.md)
