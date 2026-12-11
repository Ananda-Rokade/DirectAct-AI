# DirectAct-AI Project Learning Roadmap

## Learning tracker

- **Purpose:** understand the existing project from beginner foundations through interview-level implementation detail. This is a learning plan, not a development plan.
- **Project source changed:** No.
- **Learning status:** No phase taught yet.
- **Topics completed:** Initial source and structure inspection; project overview and phase plan prepared.
- **Topics remaining:** Phases 1–15 below.
- **Concepts learned:** None yet; teaching begins only when the learner says `START PHASE 1`.
- **Questions struggled with:** None recorded yet.
- **Next learning topic:** Phase 1 — what DirectAct-AI does and the problem it solves.
- **Progress rule:** During teaching, record completed topics, concepts, questions needing another explanation, and the next topic here. Wait for `NEXT` before moving to the next major topic.

## Project overview (from the checked-in implementation)

DirectAct-AI is a local web application that accepts a natural-language request, decides whether to answer it as a question or work in a web browser, and, for browser tasks, inspects and operates a real Chrome session. The browser agent plans typed actions through an LLM, checks those actions against deterministic policy, executes them through Playwright, inspects the result, and may ask the user to resolve uncertainty or approve a consequential action. The application also has accounts, conversations, task history/memory, document extraction, Chrome profile management, and live task updates.

The main stack is React 19, JavaScript/JSX, Vite, Tailwind CSS 4, Zustand, Axios, and React Router on the client; Python 3.11+, FastAPI, Pydantic 2, SQLAlchemy async, and SQLite on the server; Playwright controlling Chrome over CDP; and Gemini/OpenAI provider adapters. Browser speech APIs are used in the client for voice input/output. There is no separate frontend server in the normal built deployment: FastAPI can serve `frontend/dist`. `start.ps1` is the Windows launcher. The actual configured dependencies are in `backend/requirements.txt` and `frontend/package.json`.

### Architecture at a glance

```text
Person
  │ browser UI: React pages/components + Zustand stores
  ├── REST (Axios) ───────────────► FastAPI /api/v1 (accounts, sessions, Chrome, history)
  └── WebSocket /ws/{session_id} ► authenticated live conversation/task events
                                       │
                       route message → task_router → orchestrator
                          ├── query answer: LLM service stream
                          └── browser task: lifecycle + HITL + BrowserAgent
                                inspect → LLM typed plan → policy → execute → verify
                                      │                         │
                                persistent session       DNS-aware egress proxy
                                      └──────────► real Chrome (Playwright/CDP pipe)
                                       │
                       SQLAlchemy/SQLite: accounts, conversations, messages,
                       browser tasks, task events, memory records, artifacts
```

This is a conceptual map, not a promise that every arrow is used for every feature. The live chat/task path is principally WebSocket; REST handles account, conversation setup/history, Chrome controls, and memory/artifact operations. The detailed feature trace belongs in Phase 12.

### Data and boundaries

- `backend/app/main.py` creates the FastAPI app, startup/shutdown lifespan, middleware, routers, and optional SPA mount.
- `backend/app/api/routes/` contains HTTP/WebSocket entry points. `/api/v1` is the REST prefix; the WebSocket path is `/ws/{session_id}`.
- `backend/app/core/database.py` creates async SQLAlchemy sessions and initializes/migrates SQLite structures. `models.py` defines users, auth sessions, conversations, messages, action logs; `models/memory.py` defines browser tasks, events, memories and artifact references.
- `backend/app/services/` contains task routing/orchestration, LLM integration, browser sessions/profiles, memory, human interventions, and browser policy/execution.
- `frontend/src/` contains the React app, page/features, REST/WebSocket clients, and Zustand stores.
- External services/devices actually evident in the code: Gemini and OpenAI (optional, configured by keys), local Chrome, browser speech recognition/synthesis where supported. SQLite is the default data store. No separate production cloud/deployment manifests were found in the listed project files; deployment study should explain the supplied local Windows launcher and built SPA arrangement, not invent cloud infrastructure.
- The README and `.directact/` contain useful design/security history, but are supporting material. When they describe behavior, the relevant implementation will be checked during the matching phase.

### REST surface (actual router declarations)

All REST routes are under `/api/v1` unless noted. The main routes are:

| Area | Endpoints |
|---|---|
| Health | `GET /health`, `GET /health/detailed` |
| Auth | `POST /auth/register`, `POST /auth/login`, `GET /auth/session`, `GET /auth/me`, `POST /auth/logout`, `POST /auth/logout-all` |
| Conversations | `GET/POST /sessions`, `GET/DELETE /sessions/{session_id}` |
| Message history | `GET /chat/{session_id}/messages` |
| Action history/approvals | `GET /actions/{session_id}`, `GET /actions/pending/{session_id}` |
| Chrome/browser | `GET /chrome/profiles`, `POST/DELETE /chrome/profiles/{profile_id}/authorize`, `POST /chrome/profiles/{profile_id}/activate`, `GET /browser/status`, `POST /browser/connect`, `POST /browser/close`, `GET/PUT /browser/network-allowlist` |
| Task memory/artifacts | `GET /memory/tasks`, `GET/DELETE /memory/tasks/{task_id}`, `GET /memory/search`, `DELETE /memory/records/{record_id}`, `DELETE /memory?confirm=...`, `POST /memory/retention`, `GET /memory/artifacts`, `GET /memory/artifacts/{artifact_id}`, `GET /memory/artifacts/{artifact_id}/file` |
| Live channel | WebSocket `/ws/{session_id}` (not a REST endpoint): chat, reply, cancel, browser connect/close, and server events |

Authentication/ownership requirements and request/response details will be verified from each route in Phase 8 rather than inferred from this list.

## Learning phases

The estimated complexity is about understanding and explaining the material, not implementing it. Every phase uses actual code and small check questions. Phase 1 begins only on the learner's command.

### Phase 1 — Product purpose and real user journey

- **Learn:** what DirectAct does, what a user gives it, what results appear, and where a human remains in control; distinguish implemented browser-only operation from removed desktop/OS automation.
- **Why:** a clear product explanation is the foundation for every technical answer.
- **Study:** `README.md` (then verify claims against code), `frontend/src/features/workspace/Workspace.jsx`, `Composer.jsx`, `backend/app/api/routes/websocket.py`, `backend/app/services/browser/agent.py`.
- **Key code:** `Workspace.onSend`, `Composer.submit`, `_handle_chat_message`, `BrowserAgent` run loop.
- **Concepts:** client/server, task vs conversation, browser automation, human-in-the-loop (the user can answer/approve), verified vs unverified result.
- **Connections:** previews the UI, live channel, task pipeline, safety, and memory phases.
- **Afterward explain:** the app's purpose and a simple example from instruction to displayed outcome.
- **Check questions:** What does the user provide? What can the agent control? When does it pause for the user? What does it explicitly not automate?
- **Complexity:** Easy.

### Phase 2 — Repository map and architecture vocabulary

- **Learn:** how the root, `backend`, `frontend`, `.directact`, tests and build artifacts relate; trace module boundaries without relying on names alone.
- **Why:** interviews often start with “walk me through the architecture.”
- **Study:** root `README.md`, `start.ps1`, `backend/app/`, `backend/tests/`, `backend/requirements.txt`, `frontend/src/`, `frontend/package.json`, `.directact/` design/security references.
- **Key code:** package entry points, `main.py`, `App.jsx`, `api/router.py`, Vite config.
- **Concepts:** module, dependency, route, service, model, schema, build output, source of truth.
- **Connections:** prepares for startup and stack explanations.
- **Afterward explain:** where to find UI, APIs, core logic, persistence, configuration, tests, and project notes.
- **Check questions:** Which folders run in the browser? Which run on the server? Where are routes registered? What is documentation versus executable code?
- **Complexity:** Easy.

### Phase 3 — Technology stack and responsibilities

- **Learn:** actual Python and JS dependencies, what each is used for, and where the project uses it; separate required libraries from optional LLM/keyring integrations.
- **Why:** explain choices through responsibilities rather than memorized package names.
- **Study:** `backend/requirements.txt`, `frontend/package.json`, `frontend/vite.config.js`, representative imports in `main.py`, `database.py`, `frontend/src/main.jsx`, `frontend/src/lib/api.js`.
- **Key code:** FastAPI app, SQLAlchemy `Base`, React root, Zustand `create`, Axios client.
- **Concepts:** framework, library, package manager, async I/O, ORM, component, state store, bundler, provider abstraction.
- **Connections:** technologies map to startup, UI, persistence and AI phases.
- **Afterward explain:** which tool does what and what evidence in source shows it.
- **Check questions:** Why does FastAPI appear in `main.py`? What work does SQLAlchemy do? What does Vite do? Is TypeScript used?
- **Complexity:** Medium.

### Phase 4 — Startup, configuration, and shutdown

- **Learn:** launcher behavior, frontend build/dev flow, backend startup, settings loading, database initialization, LLM warm-up, shutdown flush and browser detach.
- **Why:** execution-flow questions are common and expose whether you understand the real program lifecycle.
- **Study:** `start.ps1`, `backend/app/main.py`, `backend/app/core/config.py`, `backend/app/core/database.py`, `backend/app/core/spa.py`, `frontend/package.json`, `frontend/vite.config.js`.
- **Key code:** FastAPI `lifespan`, `Settings`, `init_db`, `mount_spa`.
- **Concepts:** process, environment setting, lifespan, middleware, router registration, static SPA fallback, graceful shutdown.
- **Connections:** startup supplies settings/database/services used by every subsequent phase.
- **Afterward explain:** what happens from launching `start.ps1` until a page is served, and what cleanup runs on shutdown.
- **Check questions:** Which port is the default? When does the DB initialize? How does production serve React? What survives a backend shutdown according to the session manager implementation?
- **Complexity:** Medium.

### Phase 5 — Frontend structure, routes, and UI state

- **Learn:** React entry/routing/layout, pages and feature composition, how Zustand stores UI/session/browser state, and what persists in local storage.
- **Why:** this explains what the user sees and how components coordinate without direct server calls everywhere.
- **Study:** `frontend/src/main.jsx`, `App.jsx`, `layouts/AppShell.jsx`, `pages/`, `features/`, `components/`, `store/app.js`, `store/auth.js`, `store/browser.js`.
- **Key code:** `Workspace`, `Landing`, `AuthPage`, `BrowserPage`, `HistoryPage`, `DocumentsPage`, `SettingsPage`; `useApp`, `useAuth`, `useBrowser` actions.
- **Concepts:** component tree, props, hooks, route, state, effect, derived state, local storage.
- **Connections:** state is fed by REST in Phase 7 and socket events in Phase 9; feature flows are traced in Phase 12.
- **Afterward explain:** how the signed-in UI is composed and where conversation, browser, and login state live.
- **Check questions:** What is a React component? Which state goes to local storage? Which state is only live in memory? Which component owns send behavior?
- **Complexity:** Medium.

### Phase 6 — Backend foundation and persistence model

- **Learn:** FastAPI layering, async database sessions, SQLAlchemy models, relationships, IDs/enums, initialization/migrations, and the difference between conversation records and task memory.
- **Why:** database and backend foundations make API and memory behavior understandable.
- **Study:** `backend/app/core/database.py`, `backend/app/models/models.py`, `backend/app/models/memory.py`, `backend/app/schemas/`, `backend/app/api/router.py`.
- **Key code:** `Base`, `get_db`, `init_db`, `User`, `AuthSession`, `Session`, `Message`, `ActionLog`, `BrowserTask`, `TaskEvent`, `MemoryRecord`, `ArtifactReference`.
- **Concepts:** table, row, primary/foreign key, relationship, enum, ORM, transaction, schema vs model, full-text search.
- **Connections:** routes use DB dependencies; memory service writes task-history tables; auth uses `AuthSession`.
- **Afterward explain:** what information is represented in each major table and how async DB access is supplied to routes/services.
- **Check questions:** What is a foreign key? Which model represents a chat and which a browser task? What makes a DB transaction? Is the default DB SQLite?
- **Complexity:** Medium.

### Phase 7 — REST API and frontend request path

- **Learn:** router prefixing, dependency injection, validation/response schemas, ownership checks, HTTP status behavior, and how Axios wrappers map UI calls to endpoints.
- **Why:** most settings/history/account operations travel through this interface.
- **Study:** `backend/app/api/router.py`, `backend/app/api/routes/{health,auth,sessions,chat,actions,chrome,memory}.py`, `frontend/src/lib/api.js`, corresponding settings/history/browser pages.
- **Key code:** route handlers; `_get_owned_session`; Axios `http` setup/interceptors; `authApi`, `sessionsApi`, `browserApi`, `memoryApi`.
- **Concepts:** HTTP method, URL, request body, response, status code, dependency, validation, CSRF, API client.
- **Connections:** REST creates sessions and retrieves history while WebSocket carries live chat. Auth details are expanded in Phase 10.
- **Afterward explain:** one REST request from button click through handler and returned UI data; enumerate actual route groups.
- **Check questions:** Why POST versus GET? What does `/api/v1` mean? How does a route ensure session ownership? Which calls are not REST?
- **Complexity:** Medium.

### Phase 8 — Live WebSocket channel and event-driven UI

- **Learn:** connection lifecycle, authentication/ownership checks, message types, event delivery, reconnect/backoff, outbox queue, heartbeat, and how events update Zustand.
- **Why:** the central conversation and live progress path is not ordinary REST polling.
- **Study:** `backend/app/api/routes/websocket.py`, `backend/app/core/websocket_manager.py`, `backend/app/schemas/events.py`, `frontend/src/lib/socket.js`, `frontend/src/store/app.js`, `Workspace.jsx`.
- **Key code:** `websocket_endpoint`, `_start_chat_job`, `_handle_chat_message`, `SessionSocket.open/connect/send`, `handleEvent`, store actions `appendChunk`, `applyStep`, `addIntervention`.
- **Concepts:** WebSocket, event, JSON frame, async task, reconnect, heartbeat, streaming, queue, event-driven state.
- **Connections:** moves messages into the task pipeline, returns task progress/HITL/screenshot events, and uses auth from Phase 10.
- **Afterward explain:** how a message is sent live and how a server event becomes a visible UI update.
- **Check questions:** Why does chat use a socket? What happens if it disconnects? How are messages queued while reconnecting? How is an event type handled?
- **Complexity:** Hard.

### Phase 9 — Conversation/task pipeline and LLM integrations

- **Learn:** rule/LLM routing, query response versus browser task, orchestration boundaries, provider abstraction, streaming, retries/key rotation, and stub behavior when keys are absent.
- **Why:** this is the decision-making hub connecting user language to either an answer or browser work.
- **Study:** `backend/app/services/task_router.py`, `orchestrator.py`, `llm_service.py`, `task_lifecycle.py`, `backend/app/api/routes/websocket.py`.
- **Key code:** `HybridTaskRouter` methods; `ExecutionOrchestrator`; `LLMService.stream_response`, `classify_intent`, `complete_json`; Gemini/OpenAI/Stub providers; task start/resume/cancel path.
- **Concepts:** routing, orchestration, provider interface, stream, JSON output validation, retry, circuit breaker, fallback, task state machine.
- **Connections:** the browser branch enters Phase 11; answer and stream output returns through Phase 8; lifecycle/HITL is Phase 12.
- **Afterward explain:** how the app chooses a path and how an LLM response reaches the user.
- **Check questions:** What does the router decide? What changes when no API key is configured? Why is provider abstraction useful? Does an LLM directly click Chrome?
- **Complexity:** Hard.

### Phase 10 — Authentication, authorization, and security controls

- **Learn:** account creation/sign-in, password policy/hash, server-side opaque sessions, cookie and CSRF handling, WebSocket auth, ownership, rate limits, security headers, audit log, and the distinction between deterministic blocks and approvals.
- **Why:** security is a defining property and a likely interview cross-question area.
- **Study:** `backend/app/core/{auth_utils,password_policy,rate_limit,security_headers}.py`, `backend/app/api/routes/auth.py`, `websocket.py`, `services/security_guard.py`, `services/audit_log.py`, browser policy files, `.directact/security/` as supporting threat-model context.
- **Key code:** `get_current_user`, `create_session`, `resolve_session`, `LoginBackoff`, `password_problem`, `MalwareGuard.validate`, `AuditLogger.append/verify_chain`.
- **Concepts:** authentication vs authorization, cookie, HttpOnly, CSRF, origin, rate limiting, hashing, allow/block/confirm, hash chain, least privilege.
- **Connections:** protects REST/socket, authorizes browser operations, and logs security decisions.
- **Afterward explain:** how identity is established, how ownership is checked, and how sensitive actions are gated/logged.
- **Check questions:** Why does JS not read the session cookie? What is CSRF? What is the difference between block and ask approval? What does hash chaining detect?
- **Complexity:** Hard.

### Phase 11 — Chrome profiles, browser session, actions, and network boundary

- **Learn:** profile discovery/authorization, persistent managed profile, Playwright/CDP connection, page inspection, typed action parsing/execution, result verification, and egress/address policy.
- **Why:** this is the core capability that makes the application a browser agent.
- **Study:** `chrome_profiles.py`, `browser_session.py`, `services/browser/{inspector,actions,agent,action_policy,network_policy,egress_proxy}.py`, `api/routes/chrome.py`.
- **Key code:** `PersistentBrowserSessionManager`, `ChromeLauncher`, `BrowserActionExecutor`, `parse_action`, `classify_action`, `BrowserAgent`, `EgressProxy` decisions.
- **Concepts:** CDP, Playwright, DOM, accessible role/name, typed schema, executor, verification, DNS pinning, private/metadata IP, redirect preflight.
- **Connections:** LLM proposes typed actions (Phase 9); policy/HITL may gate them (Phases 10/12); results/events are recorded in memory (Phase 13).
- **Afterward explain:** how a user-authorized Chrome profile becomes a controlled page and how one planned action is inspected, checked, run, and verified.
- **Check questions:** What does CDP connect? Why use managed profile folders? Which layer validates an LLM action? How does the network proxy reduce destination risks?
- **Complexity:** Very Hard.

### Phase 12 — Human intervention and complete browser task lifecycle

- **Learn:** task states/checkpoints, intervention request/response/timeout, 120-second behavior, cancellation/resume, consequential action approval, and frontend task/intervention rendering.
- **Why:** it explains how the app handles uncertainty and keeps the user in control end to end.
- **Study:** `backend/app/services/{task_lifecycle,hitl_manager,orchestrator}.py`, `backend/app/services/browser/{agent,action_policy}.py`, `backend/app/api/routes/websocket.py`, `frontend/src/features/workspace/{TaskTracker,InterventionCard,LiveView,Workspace}.jsx`, `frontend/src/lib/countdown.js`, `frontend/src/lib/taskModel.js`.
- **Key code:** lifecycle transitions/checkpoint methods; HITL submit/timeout resolution; agent ask-user and confirmation paths; frontend countdown and `handleEvent`.
- **Concepts:** state machine, checkpoint, timeout, stale response, idempotency, human approval, cancellation, resumption.
- **Connections:** joins socket, LLM, browser, security policy and task persistence into one trace.
- **Afterward explain:** one browser request end-to-end, including a pause for user input and how it resumes or terminates.
- **Check questions:** Where is the timeout enforced? What stays after timeout? How does the server reject a late answer? Why does resumed work re-inspect the live page?
- **Complexity:** Very Hard.

### Phase 13 — Memory, history, documents, and artifacts

- **Learn:** what the app records and excludes, redaction, provenance labels, search, checkpoint/resume linkage, artifact references and document extraction/citations.
- **Why:** explains how previous tasks become useful without confusing observed content with verified facts or instructions.
- **Study:** `memory_service.py`, `memory_hooks.py`, `memory_context.py`, `memory_redaction.py`, `models/memory.py`, `api/routes/memory.py`, `browser/documents.py`, `frontend/src/features/{history,documents}/`.
- **Key code:** `MemoryService.start_task/add_event/save_checkpoint/finish_task/search`; extraction helpers; resume UI/API methods.
- **Concepts:** provenance, redaction, full-text search, artifact, PDF page extraction, user isolation, untrusted content.
- **Connections:** browser events feed persistence; history can start a resumed task; documents are read by browser actions and surfaced in UI.
- **Afterward explain:** what is stored per task, how searches are scoped, and how a document result is represented.
- **Check questions:** What does “verified” mean here? Why label provenance? Which sensitive values are redacted? Where do artifact bytes live versus their DB references?
- **Complexity:** Hard.

### Phase 14 — Errors, edge cases, tests, and operational/deployment reality

- **Learn:** error categories and fallbacks, test coverage map, real-Chrome vs mocked test boundaries, local launch/build arrangement, runtime configuration, and evidenced operational limits.
- **Why:** mastery includes explaining failures and stating what has or has not been verified.
- **Study:** `backend/tests/`, `backend/pytest.ini`, `frontend/src/lib/__tests__/`, `start.ps1`, config, logging, `README.md`, security reports (cross-check against executable code).
- **Key code:** browser/document errors, WebSocket error paths, LLM fallback, DB initialization, test fixtures and representative tests.
- **Concepts:** unit/integration test, fixture, mock, edge case, graceful shutdown, build vs dev server, local deployment.
- **Connections:** revisits every system boundary and distinguishes implementation from documentation claims.
- **Afterward explain:** how to start the actual app and what the tests exercise; identify unsupported deployment claims clearly.
- **Check questions:** Which tests require Chrome? Which tests are frontend-only? What does the launcher build? Is a cloud deployment definition present in the repository?
- **Complexity:** Hard.

### Phase 15 — Whole-project revision and interview practice

- **Learn:** assemble a 2-minute explanation, architecture and feature narratives, code-level answers, tradeoffs, limitations and scenario-based follow-ups.
- **Why:** converts detailed understanding into clear, defensible interview explanations.
- **Study:** roadmap notes from Phases 1–14 and the exact cited implementation files; revisit any recorded struggle questions.
- **Key code:** one representative path each for auth, REST, socket, task routing, browser action, intervention, and memory.
- **Concepts:** explain a decision with evidence, trace a request, distinguish guarantees from best effort, describe failure behavior.
- **Connections:** integrates the full stack and all feature flows.
- **Afterward explain:** project introduction, architecture, major features, and responses to technical cross-questioning without memorized claims.
- **Check questions:** Can you trace a request from UI to Chrome and back? Can you identify the safety checks? What happens when the LLM or socket fails? What tradeoffs would you defend?
- **Complexity:** Very Hard.

## Feature traces to build during teaching

These are the major journeys to trace in detail against actual code in the corresponding phases:

1. **Send a browser task:** `Composer` → `Workspace.onSend` → `sendChat` in `lib/socket.js` → `websocket_endpoint` / `_handle_chat_message` → task router/orchestrator → `BrowserAgent` → action policy/executor → browser session/Chrome → events in `handleEvent` → Zustand → `TaskTracker`/messages.
2. **Ask a question:** same chat entry, then router/orchestrator query branch → `LLMService` provider stream → WebSocket text chunks → `appendChunk`/`endStream` → rendered `Message`.
3. **Answer an intervention:** `InterventionCard` → `sendReply` → WebSocket `intervention_response` → `_handle_intervention_response`/HITL manager → agent resumes or task ends → resolution event updates store/UI.
4. **Sign in:** `AuthPage`/`useAuth` → `authApi` → `/auth/login` or `/auth/register` → password checks and `create_session` → HttpOnly cookie + CSRF token → later REST/WebSocket authentication.
5. **Review prior work:** History UI → `memoryApi` → `/memory` handlers → per-user memory service/SQLite and artifact references → rendered details/document file.

## Actual-code reference index

- App lifecycle and mount: `backend/app/main.py`; setup: `start.ps1`.
- REST registration: `backend/app/api/router.py`; live endpoint: `backend/app/api/routes/websocket.py`.
- Frontend route root: `frontend/src/main.jsx`, `frontend/src/App.jsx`; workspace: `frontend/src/features/workspace/Workspace.jsx`.
- HTTP/socket clients: `frontend/src/lib/api.js`, `frontend/src/lib/socket.js`.
- UI stores: `frontend/src/store/app.js`, `auth.js`, `browser.js`.
- Identity/security: `backend/app/core/auth_utils.py`, `password_policy.py`, `backend/app/api/routes/auth.py`.
- Persistence: `backend/app/core/database.py`, `backend/app/models/models.py`, `backend/app/models/memory.py`.
- Planning/execution: `backend/app/services/task_router.py`, `orchestrator.py`, `llm_service.py`, `browser/agent.py`, `browser/actions.py`.
- Browser controls: `backend/app/services/browser_session.py`, `chrome_profiles.py`, `browser/inspector.py`, `browser/action_policy.py`, `browser/egress_proxy.py`.
- Human intervention: `backend/app/services/task_lifecycle.py`, `hitl_manager.py`.
- Memory/documents/audit: `backend/app/services/memory_service.py`, `browser/documents.py`, `audit_log.py`.

## Verification notes and scope

The source tree, package manifests, app entry points, route declarations, core models, representative UI flows, WebSocket path, LLM service, memory service and browser/security modules were inspected to build this map. No tests were run because this is an understanding/roadmap task and the instruction says to stop after creating the roadmap. Several very large modules still need line-by-line teaching inspection in their designated phases; this document is a learning roadmap, not a claim that every line has already been taught or exhaustively audited. No source files were edited.
