---
layout: docs.njk
title: Orchestrator
description: Event-driven conversation processing pipeline (RabbitMQ + three layers)
section: technical
navGroup: Contributing
navOrder: 1
---

# Orchestrator Contributor Guide

The orchestrator turns an incoming customer message into a bot reply. It is **event-driven**: messages are enqueued to RabbitMQ and consumed by a worker that runs a single pipeline — Perception → Retrieval → Execution — with tool calling, human handoff, and confidence guardrails along the way.

This guide covers how the pieces fit together and where to make changes. For code-organization rules (repository vs. entity vs. service responsibilities), read [`server/orchestrator/ARCHITECTURE.md`](https://github.com/hay-chat/hay-core/blob/master/server/orchestrator/ARCHITECTURE.md) — that document defines the layering conventions; this one describes the runtime flow.

> **Note:** Older docs described an 8-phase polling architecture with cooldowns, runtime agent routing, and "plan/ender" modules. That design is gone. Agents are assigned at conversation creation, cooldowns no longer gate processing (`Conversation.addMessage()` still writes `cooldown_until`, and it still feeds the `orchestrator-stale-message-check` safety net (`stale-message-detector.service.ts`'s `COOLDOWN_STUCK` check) and gets cleared by `message-recovery.service.ts` — but the disabled legacy polling path and the unused `findReadyForProcessing()` method are the only places that treat it as a processing gate), and processing is triggered by queue messages, not polling.

## File Map

| Path                                                                        | What lives there                                                                    |
| --------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| `server/orchestrator/run.ts`                                                | `runConversation()` — the main pipeline and the execution loop                      |
| `server/orchestrator/index.ts`                                              | `Orchestrator` class: `processConversation()`, `checkInactivity()`, legacy `loop()` |
| `server/orchestrator/perception.layer.ts`                                   | `PerceptionLayer` — intent / sentiment / language analysis                          |
| `server/orchestrator/retrieval.layer.ts`                                    | `RetrievalLayer` — playbook selection and vector document search                    |
| `server/orchestrator/execution.layer.ts`                                    | `ExecutionLayer` — planner LLM call, guardrails, prompt assembly                    |
| `server/orchestrator/playbook-gate.ts`                                      | `shouldReselectPlaybook()` — pure predicate gating the per-turn playbook selector   |
| `server/orchestrator/conversation-utils.ts`                                 | Closure validation, title generation, handoff summary, inactivity helpers           |
| `server/orchestrator/types.ts`                                              | `ConversationContext`, `ProcessingPhase`, guardrail log types                       |
| `server/workers/orchestrator.worker.ts`                                     | `OrchestratorWorker` — RabbitMQ consumer, retry policy                              |
| `server/services/orchestrator-queue.service.ts`                             | Queue names, `enqueue()`/`enqueueRetry()`/`enqueueDead()`, message shape            |
| `server/services/rabbitmq.service.ts`                                       | amqplib wrapper: reconnect, publish, consume                                        |
| `server/services/scheduled-jobs.registry.ts`                                | Sweep, inactivity check, stale-message recovery jobs                                |
| `server/services/core/tool-execution.service.ts`                            | Executes planner tool calls                                                         |
| `server/services/core/action-claim-guardrail.service.ts`                    | Stage 1 guardrail: action-claim vs. tool-call consistency                           |
| `server/services/core/company-interest-guardrail.service.ts`                | Stage 2 guardrail: company interest                                                 |
| `server/services/core/confidence-guardrail.service.ts`                      | Stage 3 guardrail: fact grounding                                                   |
| `server/prompts/en/{perception,retrieval,execution,conversation,playbook,knowledge,insights,simulation}/` | All LLM prompt templates (also `pt/`, `es/`)                                        |

## End-to-End Flow

```
customer message ──> Conversation.addMessage()
                       │  sets needs_processing = true
                       ▼
     orchestratorQueueService.enqueue(id, orgId, trigger)
                       │  publishes JSON to RabbitMQ
                       ▼
              orchestrator.process queue
                       │
                       ▼
  OrchestratorWorker.startConsuming()  (prefetch: ORCHESTRATOR_CONCURRENCY, default 8)
                       │
                       ▼
  Orchestrator.processConversation() ──> runConversation()
                       │
        lock ─> perception ─> retrieval ─> execution loop
                       │
                       ▼
     bot message(s) via conversation.addMessage()
     (delivered to channels via message hooks / WebSocket)
```

### Enqueue triggers

`OrchestratorTrigger` (`server/services/orchestrator-queue.service.ts`) enumerates every reason a conversation gets processed:

| Trigger            | Fired from                                                                                            |
| ------------------ | ----------------------------------------------------------------------------------------------------- |
| `customer_message` | `Conversation.addMessage()` for customer messages (`server/database/entities/conversation.entity.ts`) |
| `creation`         | `server/services/conversation.service.ts` when a conversation is created                              |
| `ai_return`        | Conversation entity, when a human hands the conversation back to the AI                               |
| `recovery`         | `server/services/message-recovery.service.ts` (stale-message recovery)                                |
| `inactivity`       | `Orchestrator.checkInactivity()` after sending an inactivity warning                                  |
| `approval_decided` | Action-approval flow, when a pending action is approved or declined                                   |
| `simulation`       | Offline simulation runs (test/replay without a live customer)                                         |
| `form_submission`  | In-conversation form submitted by the customer                                                        |
| `sweep`            | The `orchestrator-sweep` scheduled job (safety net, see below)                                        |

The queue message is an `OrchestratorMessage`: `{ messageId, conversationId, organizationId, trigger, timestamp, attempt }`.

## Queue Topology and Retries

Three durable queues, declared in `OrchestratorQueueService.declareQueues()`:

- **`orchestrator.process`** — main queue. Unhandled consumer nacks dead-letter to `orchestrator.process.dead`.
- **`orchestrator.process.retry`** — holds failed messages with a `messageTtl` of 10 s; expired messages dead-letter _back_ to `orchestrator.process`. Retries are explicit: on failure the worker republishes with `attempt + 1`, up to `MAX_RETRY_ATTEMPTS = 3`.
- **`orchestrator.process.dead`** — terminal. Messages land here after max retries (with `failedAt` and `error` attached) or via nack fallback.

Two error messages are treated as **non-retryable** and acked immediately (`isNonRetryableError()` in the worker): `"Conversation does not need processing"` and `"Last customer message not found"`. If you add a new benign early-exit to `runConversation()`, add its message there too — otherwise it will burn three retries per occurrence.

`RabbitMQService` reconnects forever with exponential backoff (delay capped at 30 s), re-declares queues and re-attaches consumers on reconnect, and publishes with `persistent: true`.

### Safety nets

Registered in `server/services/scheduled-jobs.registry.ts`:

- **`orchestrator-sweep`** (every 30 s) — re-enqueues conversations that have had `needs_processing = true` for more than 30 s, with trigger `"sweep"`. This is why `enqueue()` can safely no-op when RabbitMQ is down: the sweep catches up once it reconnects.
- **`orchestrator-inactivity-check`** (every 5 min) — runs `Orchestrator.checkInactivity()`.
- **`orchestrator-stale-message-check`** (every 60 s) — detects and recovers stale/lost messages via `message-recovery.service.ts`.
- **`orchestrator-worker-tick`** — the **legacy 1-second polling loop**. It still exists (`Orchestrator.loop()` / `orchestratorWorker.tick()`) but is registered with `enabled: false`; the RabbitMQ consumer replaced it. Don't build on it.

## `runConversation()` Step by Step

The pipeline in `server/orchestrator/run.ts` is numbered `00`–`04` in code comments:

1. **Skip check** — conversations with `status === "human-took-over"` or an `assigned_user_id` are skipped entirely. Human takeover works by setting those fields; `"ai_return"` re-enqueues when handed back.
2. **Lock (00)** — `conversation.lock()` returns a `lockerId` or bails (lock contention is not an error, just "someone else is on it"). The lock lasts 15 seconds (`LOCK_DURATION_MS`) and a heartbeat refreshes it every 5 s (`LOCK_HEARTBEAT_INTERVAL_MS`) so long LLM/tool calls don't look abandoned. The `finally` block does an ownership-checked unlock.
3. **Bootstrap** — seeds initial system, agent-instruction, and bot messages if absent. Throws the two non-retryable errors if `needs_processing` is false or there is no customer message.
4. **Perception (01)** — intent/sentiment/language on the last customer message, saved via `message.savePerception()`. If the intent is `close_satisfied`/`close_unsatisfied` (or `greet` plus a gratitude regex), `validateConversationClosure()` re-checks against the full transcript; a confirmed closure generates a title, sets the conversation to `resolved` (for `close_satisfied`) or `unresolved` (for `close_unsatisfied`), purges Redis secrets (`conversationSecretService`), sends an LLM-generated closing message, and exits early.
5. **Retrieval (02)** — the active-playbook fetch and vector search run in parallel (`Promise.all`). Playbook **selection** is gated by `shouldReselectPlaybook()` (`playbook-gate.ts`): the selector LLM runs only when no playbook is set yet or the planner's last verdict was that the current one no longer fits (`conversation.metadata.playbookFits !== true`) — otherwise the previous selection stands. Selected playbooks are stored with `conversation.updatePlaybook()`, which populates `enabled_tools`. Matched documents are attached via `conversation.addDocument()`.
6. **Context init (03)** — `orchestration_status` is initialized (`{ version: "v1", lastTurn: 0, toolLog: [] }`) if missing.
7. **Execution loop (04)** — `handleExecutionLoop()`, see below.
8. **On success** — error counters reset, title generated asynchronously once there are ≥ 2 customer messages, `markProcessed(lastCustomerMessage.id)` (a compare-and-set that only clears `needs_processing` if no newer customer message arrived). **On failure** — `processing_error_count` increments; at ≥ 3 the conversation is flagged `is_stuck` with `stuck_reason: "repeated_processing_failures"`.

Throughout the run, the processing phase (`ProcessingPhase` in `types.ts`: `perceiving → retrieving → executing → idle`) is persisted in `orchestration_status.processingState` and broadcast as a `conversation_status_changed` WebSocket event — via Redis pub/sub channel `websocket:events` when Redis is up, direct `websocketService` otherwise (`publishStatusChange()` in `run.ts`). The dashboard's "typing" indicators are driven by these events.

## The Three Layers

All LLM calls go through `LLMService` (`server/services/core/llm.service.ts`). Instead of hardcoding models, callers pass a **task-complexity tier** (`"easy" | "medium" | "hard"`, default `"hard"`) which resolves to a concrete model through the organization's provider config (`server/services/llm/model-catalog.ts`, `tier-maps.ts`). Env overrides: `LLM_TIER_HARD`, `LLM_TIER_MEDIUM`, `LLM_TIER_EASY`. Never document or assume a single model name.

Prompts are file-based markdown templates resolved by `PromptService.getPrompt()` from `server/prompts/{lang}/` — to change what a layer says to the LLM, edit the prompt file, not the layer code.

### Jev: the fast path for classification steps

Steps that only classify can ask Jev (TypeSafe System One, a typed classifier, ~0.2 s per request) before they call the LLM. It is off unless `JEV_ENABLED=true` and `JEV_API_KEY` are set (see [Self-Hosting Configuration](/docs/technical/self-hosting/)).

- `server/services/jev/jev.service.ts` — `askJev({ caller, organizationId, state, questions })` sends one request with typed questions (`choice`, `noul` = yes/no probability). It **never throws**: it returns `null` when Jev is off, the organization is not eligible, the request fails or times out (`JEV_TIMEOUT_MS`, default 1500), an answer is malformed, or the breaker is open (3 failures in a row → skipped for 60 s). `null` always means "run the LLM path".
- Eligibility is `llmProviderFactory.usesManagedDefault(organizationId)`: EU-only organizations and organizations with their own provider never reach Jev.
- `server/orchestrator/jev-steps.ts` — perception and playbook selection.
- `server/services/jev/jev-checks.ts` — guardrail pass-gates, closure validation and the spam classifier.
- Every call emits a usage event with provider `typesafe`, and logs `"Jev completed"` at debug under the module `jev`.

| Step | Jev decides when | Otherwise |
| --- | --- | --- |
| Perception | intent and language confidence ≥ 0.5 | LLM, tier `medium` |
| Playbook selection | confidence ≥ 0.6 (one `choice` option per playbook plus `none`; at most 254 playbooks) | LLM, tier `medium` |
| Action-claim guardrail | the reply claims no action (probability ≤ 0.1) → pass | full LLM check |
| Company-interest guardrail | `none` with confidence ≥ 0.9 → pass | full LLM check |
| Grounding guardrail | grounded or claim-free (probability ≥ 0.9) → that score | full LLM check |
| Closure validation | probability ≥ 0.85 or ≤ 0.15 | LLM, tier `medium` |
| Spam classifier | probability ≥ 0.85 or ≤ 0.15 | LLM, tier `easy` |

On the guardrails Jev is a **pass-gate only**: it can clear a reply and never blocks one, so every block, re-plan and escalation still carries the LLM's reasoning. The certainty check is not sent to Jev. The thresholds are constants next to each function; they were tuned against `jev-1.14.0` on labelled cases, so re-run those cases before changing the model or a threshold.

When adding a step, keep the same contract: a function that returns `null` for "LLM decides", called at the top of the existing LLM path.

### Perception (`perception.layer.ts`)

- `perceive(message, conversationId, organizationId)` — asks Jev first when enabled (see above), else one structured-output LLM call (tier `"medium"`, prompt `perception/intent-analysis`) returning `{ intent: {label, score}, sentiment: {label, score}, language }`. Intent/sentiment labels are schema-enum-constrained to `MessageIntent` / `MessageSentiment`; language is an ISO 639-1 code enforced by the JSON-schema pattern `^[a-z]{2}(-[A-Za-z]{2,4})?$` (supports subtags like `pt-PT`, `zh-Hant`).
- Agent selection happens at **conversation creation** with a fallback to the organization default — there is no runtime agent-routing step in the perception layer.

### Retrieval (`retrieval.layer.ts`)

- `getPlaybookCandidate(messages, playbooks, orgId)` — asks Jev first when enabled (see above); else an LLM (tier `"medium"`) scores active playbooks against the conversation (prompt `retrieval/playbook-selection`); accepted only if score > 0.7, otherwise `null`. Because of the playbook gate, this ideally runs once per conversation rather than every turn.
- `getRelevantDocuments(messages, orgId)` — builds the query from the **last 3 customer messages**, runs `vectorStoreService.search(orgId, query, 5)` (top-5 chunks, pgvector), and keeps results with similarity >= 0.25 (`MIN_DOCUMENT_SIMILARITY`). Errors return `[]` — retrieval failure never fails the run.

### Execution (`execution.layer.ts`)

`execute(conversation, customerLanguage, options)` assembles a single planner prompt from:

- the base planner prompt (`execution/planner`), including the combined tool name list (playbook `enabled_tools` + the core tools `coreToolRegistry.listFor(conversation)` offers in this conversation, from `server/services/core/core-tools`);
- a language-enforcement block (only while the conversation has ≤ 3 customer messages);
- a user-context block (`buildContextPrompt()`) — merged customer `external_metadata` + conversation `context` (secrets are not exposed to the model; core fills them into tool properties at execution time via `x-hay-secret`);
- a knowledge block (`buildKnowledgePrompt()`) — the last 5 attached documents, each truncated to 8,000 chars;
- optionally, corrective `plannerFeedback` from a guardrail-triggered retry (appended last).

`options` (`ExecuteOptions`) also carries per-turn state owned by the run loop and shared by reference across re-plans: `toolsCalledThisTurn` (the tool ledger) and `turnGuardrailState` (retry budgets).

One structured LLM call against `buildPlannerSchema(allToolNames)` returns `{ step, userMessage, toolName, toolArgs, handoffReason, closeReason, rationale, playbookFits }` with `step ∈ ASK | RESPOND | CALL_TOOL | HANDOFF | CLOSE | ASK_TEAM | ASK_FORM`. `playbookFits` is the planner's verdict on whether the active playbook still matches the conversation (`null` when none is active) — it feeds the playbook gate. When tools exist, `toolName` is **enum-constrained in the schema** to the allowed set, so the model can't emit a malformed name. The layer then auto-corrects common LLM mistakes: missing step with a tool → `CALL_TOOL`; `RESPOND` with a tool but no message → `CALL_TOOL`; `CALL_TOOL` with a `userMessage` → the message is stripped; invalid tool name or `ASK`/`RESPOND` without a `userMessage` → return `null`, which makes the loop retry the planner.

## The Execution Loop (`run.ts::handleExecutionLoop`)

Caps: `MAX_ITERATIONS = 15`, `MAX_EMPTY_RETRIES = 3` (after which a canned fallback message is sent), `TOOL_CALL_BUDGET = 8` (excess tool calls convert to `HANDOFF`). Repeated read-only tool calls (same name + args in one turn) are blocked. The loop owns the per-turn tool ledger (`toolsCalledThisTurn`) and the guardrail retry budgets (`turnGuardrailState`). Each iteration calls `executionLayer.execute()` and dispatches:

- **`playbookFits === false`** — the planner says the customer moved on (e.g. order status → refund): the verdict is persisted to `conversation.metadata.playbookFits`, the selector re-runs, and the plan is discarded and re-made without spending an iteration. Bounded to **one re-selection per turn** so the planner can't ping-pong between playbooks.
- **`CALL_TOOL`** — a `TOOL`-type message is written with `toolStatus: "RUNNING"`, then `ToolExecutionService.handleToolExecution()` runs the tool and updates the message in place; the outcome is recorded in the tool ledger and the loop continues so the planner can read the result. A guard in `run.ts` blocks non-core tools not present in `enabled_tools` — the blocked call is fed back to the model as a `TOOL` error message and does **not** count against the iteration cap. After a successful `recommend_products` call, `maybeEmitProductRecommendation()` emits a separate `PRODUCT_RECOMMENDATION` message carrying the product payload for the webchat/dashboard cards.
- **`HANDOFF`** — status becomes `pending-human` (broadcast via WebSocket) and `generateHandoffSummary()` is fired asynchronously (prompt `conversation/handoff-summary`, last 15 public messages, saved to `conversation.summary` for the human agent). Availability is determined by the business-hours model (`getAvailability()` from `business-hours.service.ts`, returning `open | open_nobody_online | closed`). When `open`, the agent's `human_handoff_available_instructions` are injected and the loop continues, or a default/LLM-generated transfer message is sent; when `open_nobody_online` or `closed`, `human_handoff_unavailable_instructions` or a default apology. A `handoffProcessed` flag deduplicates repeated HANDOFF steps.
- **`CLOSE`** — optional final message, Redis secrets deleted, loop ends. (The conversation status itself is resolved by the closure path in perception or by inactivity — CLOSE only ends the turn.)
- **`ASK_TEAM`** — delegates a focused factual question to the human team via `teamQuestionService` (quick-check, D19). The AI keeps the conversation open and replies once a team member answers; unlike `HANDOFF`, the customer stays with the bot.
- **`ASK_FORM`** — emits a `FORM`-type message carrying the form schema and pauses the loop. The conversation resumes on `form_submission` trigger when the customer submits.
- **`RESPOND` / `ASK`** — the bot message is sent with guardrail metadata attached. If the result also carries an unexecuted tool, the message is flagged `potentialHallucination` in metadata and an error is logged.

## Guardrails (Three-Stage)

Applied by `ExecutionLayer.applyConfidenceGuardrails()` **only to `RESPOND` steps**:

The stages decide in the order below, but their LLM calls overlap: unless the reply is exempt (greeting or goodbye without factual specifics), the Stage 2 company-interest check and the Stage 3 grounding check start together with Stage 1, and Stage 3's grounding and certainty calls run in parallel. If an earlier stage stops the reply, the early results are dropped; if the link check rewrites it, Stages 2 and 3 run again on the text that is sent.

1. **Action-claim consistency** (`action-claim-guardrail.service.ts`, prompt `execution/action-claim-check`) — runs first, _before_ the intent exemption, so a false "I've cancelled it, glad I could help!" on a closing turn is still caught. An LLM extracts state-changing action claims from the drafted response and checks them against the turn's tool ledger (failed calls don't back a claim). On violation the planner gets one corrective re-plan with explicit feedback (`maxRetries: 1` per turn); if the retry still can't back its claim, the result becomes a `HANDOFF` (or the fallback message when `escalateOnFailure` is off). Defaults in `DEFAULT_ACTION_CLAIM_GUARDRAIL_CONFIG` (`server/types/organization-settings.types.ts`): `{ enabled: true, maxRetries: 1, escalateOnFailure: true }`, org-overridable via `settings.actionClaimGuardrail`.

Between Stage 1 and Stages 2–3, two lightweight guardrails run:

- **Link guardrail** (`link-guardrail.service.ts`) — validates URLs in the drafted response; rewrites or removes broken links. If the text changes, Stages 2–3 re-run on the rewritten version.
- **Date guardrail** (`date-guardrail.service.ts`) — checks date references in the response against known facts; flags or corrects implausible dates.

Stages 2–3 are skipped for `GREET` / `CLOSE_SATISFIED` / `CLOSE_UNSATISFIED` intents (but only when the reply has no factual specifics — numbers, amounts, or links trigger the stages even on exempt intents):

2. **Company interest** (`company-interest-guardrail.service.ts`) — an LLM assesses the drafted response and returns `{ violationType, severity, requiresFactCheck }`. Critical severity blocks the response — but first the planner gets one corrective re-plan carrying the reviewer's reasoning (`maxRetries: 1` per turn, same philosophy as Stage 1); only if that fails does it become a `HANDOFF` with a fallback message, the original text preserved in metadata.
3. **Fact grounding** (`confidence-guardrail.service.ts`) — runs on every non-exempt reply. When Stage 2 sets `requiresFactCheck`, the full weighted assessment runs (grounding 0.6 + retrieval 0.3 + certainty 0.1). When not flagged, a grounding-only check runs; a score above `mediumThreshold` passes the reply, while a score below it triggers the full assessment and the same recheck/escalate/fallback path. Default tiers: `high ≥ 0.8`, `medium ≥ 0.5`, `low < 0.5` (org-overridable via organization settings, merged by `mergeConfig`). Recent successful tool results (last 3 non-error `TOOL` messages) **and the active playbook's rendered instructions** count as authoritative synthetic documents (similarity 0.95) — without the latter, playbook-driven policy statements would be flagged as ungrounded. Medium tier triggers one `performRecheck()` with relaxed retrieval (threshold 0.3, up to 10 docs), kept only if the score improves. Low tier converts to `HANDOFF` (if `enableEscalation`) or a fallback message.

Fallback messages are no longer only canned: `composeContextualFallbackMessage()` asks an LLM (prompt `execution/contextual-fallback`, tier `"medium"`) to acknowledge the customer's actual request from the last few customer-visible messages — deliberately _without_ seeing the blocked response, so unverified claims can't leak through — and falls back to the static configured message on error.

All Stage 2/3 outcomes are appended to `orchestration_status.guardrailLog` (plus a legacy `confidenceLog`) by `saveConfidenceLog()` in `run.ts`; Stage 1 results ride on message metadata (`actionClaim`, `actionClaimRetryAttempted`). The full guardrail design is documented in [`docs/technical/guardrails.md`](/docs/technical/guardrails/).

## Inactivity Lifecycle

`Orchestrator.checkInactivity()` (`server/orchestrator/index.ts`), helpers in `conversation-utils.ts`. Inactivity timing is **channel-specific** (`server/lib/inactivity-timing.ts`):

- **Webchat** uses fixed thresholds: warning at **15 min**, close at **30 min** (`WEB_INACTIVITY`).
- **Other channels** declare their timing in the plugin manifest's `inactivity` field.
- **Fallback** for channels with no declared timing: `CONVERSATION_INACTIVITY_INTERVAL` env (default 1800000 ms = 30 min), with fractions ½×, 1×, 2×.

Lifecycle:

- **Warning** — LLM-generated warning message (marked `metadata.isInactivityWarning`). After the warning, **no re-enqueue happens** — a customer reply triggers the next run itself.
- **Close with message** — at the close threshold.
- **Silent close** — at 2× the threshold; empty conversations older than 2× are deleted outright.

Inactivity closures provisionally set `status: "resolved"` (with `resolved: false`); the close classifier reclassifies to `"unresolved"` if the AI had not answered. Perception closures set the final status directly: `"resolved"` for `close_satisfied`, `"unresolved"` for `close_unsatisfied`. All closures fire the `conversation.resolved` hook and trigger title generation (prompt `conversation/title-generation`, first 10 public messages, 255-char cap).

## Extending the Orchestrator

- **Change LLM behavior** — edit the prompt file under `server/prompts/en/…` (and translations under `pt/`, `es/`); keep the JSON schema in the layer in sync if the output shape changes.
- **New planner step type** — extend the `step` enum in `buildPlannerSchema()` and `ExecutionResult` (`execution.layer.ts`), then add a branch in `handleExecutionLoop()` (`run.ts`).
- **New processing trigger** — add it to `OrchestratorTrigger` and call `orchestratorQueueService.enqueue()` from wherever the event originates. Never call `runConversation()` directly from request handlers; go through the queue so locking, retries, and the sweep apply.
- **New always-available tool** — register it in the core tool registry (`server/services/core/core-tools`); it will be merged into the planner's tool list and exempted from the `enabled_tools` gate automatically. A tool that only works in some conversations sets `isAvailable(conversation)`, and the planner is offered it only there: `add_to_cart` and `go_to_checkout` (`core-tools/store-cart.ts`) are offered only while the shopper's widget is connected from the store's own site, and run in the shopper's browser.
- **New early-exit condition** — if it should not be retried, add its error message to `isNonRetryableError()` in `orchestrator.worker.ts`.
- **New guardrail stage** — follow the Stage 0 pattern: a service with `getDefaultConfig()`/`mergeConfig()`, a per-turn retry budget in `turnGuardrailState`, and corrective `plannerFeedback` before escalating.

Follow the layering rules in [`server/orchestrator/ARCHITECTURE.md`](https://github.com/hay-chat/hay-core/blob/master/server/orchestrator/ARCHITECTURE.md): DB access through repositories, entity state changes through entity methods, business logic in the layers.

## Testing and Debugging

- Orchestrator tests live in `server/tests/orchestrator/` (Jest): `cd server && npm test`. Good entry points: `playbook-gating.test.ts`, `execution-action-claim.test.ts`, `execution-company-interest-retry.test.ts`, `execution-confidence-context.test.ts`, `execution-knowledge.test.ts`.
- Set `LOG_LEVEL=debug` and filter with `DEBUG_MODULES="perception,retrieval,execution"` — the layers log under those module names; the pipeline logs under `orchestrator-run`, the consumer under `orchestrator-worker`, the queue under `orchestrator-queue`, Stage 0 under `action-claim-guardrail`.
- Every log line is a child logger carrying `organizationId` and `conversationId`, so you can trace a single conversation across layers.
- Stuck conversations are visible in the DB: `is_stuck`, `stuck_reason`, `processing_error_count`, `last_processing_error`. Terminally failed queue messages sit in `orchestrator.process.dead` with the error attached.
