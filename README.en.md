# Legal Intake FastAPI Lab

<!-- PROJECT_EVOLUTION:START -->
## 적용 개발 원칙과 프로젝트 발전 순서

**기존 10가지 AI Technical PM 운영 원칙으로 개발한 1·2·3 프로젝트를 기반으로, 진화한 designed + grilled + feedbacked Loop + Graph 방법론을 적용해 Legal AI 2차 상업화 개발을 진행할 계획입니다.** 기존 개발 결과물과 새로운 방법론·후속 개발안을 아래 순서로 연결합니다.

| 순서 | 원칙·저장소 | 핵심 개발 내용과 발전 방향 |
|---|---|---|
| **0. 적용 개발 원칙** | [**AI Technical PM Operating Principles**](https://github.com/ai-agent-orchestrator/ai-technical-pm-checklist#ai-technical-pm-operating-principles) | 기술 PM·시장 중심 포지셔닝, AI 시대 개발 방식, 초반 유연·후반 확정, 개발·운영·검증의 균형을 적용합니다. 전체·중간·세부 구조를 이해하고, 이벤트를 코드에 연결하며, 모듈별 완료 검증·오류 시 중단·최종 산출물 구축까지 이어지는 **10가지 운영 원칙**입니다. |
| **1차 개발 묶음 · 1~3** | **기존 10가지 운영 원칙 적용** | 아래 세 공개 프로젝트는 0번 운영 원칙을 적용해 개발한 결과물입니다. 서비스 기반 구축 → Python 기능 확장·검증 → 재사용 RAG·리서치 모듈로 이어집니다. |
| **1. 법률 AI 서비스 기반** | [**legal-ai-intake-system**](https://github.com/ai-agent-orchestrator/legal-ai-intake-system#readme) | **Spring Boot 기반 법률 접수·상담 준비 프로토타입.** 선택형 접수·사건 분류·준비 자료·공개 정보 검색, 변호사 배정·상태·내부 메모를 연결했습니다. 인증·역할/문의 접근 권한, 입력·세션·출력 보안, 개인정보 마스킹·비용 통제, 운영·마케팅 집계와 위험 이력·Incident·지표 관측을 함께 정리했습니다. [최종 보고서 PDF](https://github.com/ai-agent-orchestrator/legal-ai-intake-system/blob/main/docs/presentation-pdfs/LEGAL_AI_INTAKE_TEAM_PROJECT_REPORT_FINAL_2026-10-26.pdf). |
| **2. Python 기능 확장·검증** | [**legal-intake-fastapi-lab**](https://github.com/ai-agent-orchestrator/legal-intake-fastapi-lab#readme) | **FastAPI 단독에서 접수·비동기 안내·법률 마케팅을 검증.** 보안 action 9개(문맥·세션 위험·입력 정책·마스킹·실행 용량·예산·출력 정책·마케팅 검토·위험 기록), 용량 확보→예산 예약→호출→정산→반환을 연결했습니다. 게시글·후기·M01 요약·M02 답변 초안까지 **11개 API**로 제한하며, 검사한 초안만 제공하고 자동 외부 게시하지 않습니다. 검색·RAG는 3번 저장소로 분리합니다. |
| **3. 재사용 RAG·리서치 설계** | [**langchain-rag-research-agent**](https://github.com/ai-agent-orchestrator/langchain-rag-research-agent#readme) | **구 `python-memvid-guardrail`에서 확장한 검색·브리프·리서치 모듈.** memvid는 테스트 환경에서 쓰기가 불안정해 **Chroma 기반 RAG를 개발 기본값**으로 확정했습니다. 키워드+벡터 하이브리드 검색·리랭킹, 보호 구간·토큰 예산·근거 없으면 생성 중단을 설계했습니다. **LangGraph State·엣지**가 분기·재시도·중단·비용을 통제하고, 리서치는 계획→찬성·반대·한계 검색→추출·비교→누락 재검색→작성·검증으로 분업합니다. 도메인 필터와 보안 어댑터를 분리하고, **골든룰 엣지·유사도·놀람도 세 신호**는 공개 구조만 제공합니다. 보정 가중치·게이트와 후속 엔진 개발은 비공개이며, 합성·규칙 기반 시험과 실제 모델 품질 검증은 구분합니다. |
| **방법론 진화 · 2차 개발에 적용** | [**designed + grilled + feedbacked Loop + Graph**](https://github.com/ai-agent-orchestrator/ai-agent-orchestrator/blob/main/README.md) | 1~3의 개발 경험을 바탕으로 설계→질문·검증→계획→피드백→전체 구조 재검토→구현을 반복합니다. `/draft → /grillme → /plan → /feedback → /zoomout → /nightcoding` 루프와 모듈·의존 관계·검증 경로를 연결한 Graph로 모듈 검증과 전체 통합·리팩토링을 함께 수행할 계획입니다. [방법론 소개·시각 자료](https://github.com/ai-agent-orchestrator/ai-agent-orchestrator/blob/main/README.md) · [Loop + Graph 가이드](https://github.com/ai-agent-orchestrator/ai-agent-orchestrator/blob/main/docs/loop-graph-dark.pdf). |
| **2차 개발안 · Legal AI 상업화** | **Spring + FastAPI 통합 → [legal-ai-intake-final](https://github.com/ai-agent-orchestrator/legal-ai-intake-final) (비공개 · 상업화)** | **Spring + FastAPI 통합·비공개 상용화 단계는 Legal AI 2차 개발안에 해당하며, 실제 개발 저장소는 [legal-ai-intake-final](https://github.com/ai-agent-orchestrator/legal-ai-intake-final) (비공개 · 상업화)입니다.** 위의 진화한 **Loop + Graph 방법론을 적용해 개발할 계획**이며, 1~3에서 검증한 보안·검색 모듈을 재사용해 Spring 인증·인가·업무 경계와 FastAPI AI 처리를 연결합니다(`spring-fastapi-async-refactor` 후속 방향). 도메인 온톨로지·자체 DB·다층 보안을 갖춘 Legal AI로 발전시키는 후속 개발·출시 계획입니다. [Legal AI의 위치와 공통 개발 기반](https://github.com/ai-agent-orchestrator/ai-agent-orchestrator/blob/main/README.md). |

### 방법론의 진화와 Legal AI 2차 개발안

[![경험을 기반으로 Loop + Graph를 갱신하며 다음 개발·상업화에 적용하는 발전 흐름](assets/methodology/loop-graph-evolution.png)](assets/methodology/loop-graph-evolution.png)

[![designed + grilled + feedbacked Loop + Graph를 공통 기반으로 하는 Multi-Agent Core·Legal AI·Medical AI](assets/methodology/three-domains-loop-graph.png)](assets/methodology/three-domains-loop-graph.png)

**이 문서의 2차 개발안은 두 번째 그림의 Legal AI 영역입니다.** 기존 1~3의 결과물을 재사용하고, 진화한 방법론을 적용해 Spring + FastAPI 통합과 별도 비공개 Legal AI 상업화 개발로 이어갈 계획입니다. [방법론 원문](https://github.com/ai-agent-orchestrator/ai-agent-orchestrator/blob/main/README.md)

<!-- PROJECT_EVOLUTION:END -->

A public FastAPI project for consultation preparation and legal marketing drafts. The required scope of this repository is **the existing intake/guidance Python actions, nine security actions, and legal-marketing hardening**. The app is capped at **11 HTTP operations**, including the existing MVP.

LangChain, LangGraph, LangSmith, RAG, embeddings, vector search and memvid are **not required here**; they are completed separately in the research multi-agent search-tool repository. (See [7. RAG and search separation](#7-rag-and-search-separation).)

[한국어](README.md) | [English](README.en.md)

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

The following are **collected and completed separately in the research multi-agent search-tool repository**. Do not add them here.

- LangChain, LangGraph, LangSmith
- RAG, embeddings (E5), vector search, memvid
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
