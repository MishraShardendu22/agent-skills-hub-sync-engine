---
name: agent-observatory-workflow
scope: generic
description: >-
  Step-by-step instructions for building and extending Python AI agent services: adding LangChain/LiteLLM tools,
  Tool-Calling RAG workflows, enforcing Human-in-the-Loop approvals, multi-key model failover, and pgvector embeddings.
---

# Agent Observatory & Tool-Calling RAG Workflow Guide

This skill guides agents and engineers on how to build, extend, test, and enhance AI agent services utilizing Tool-Calling RAG, LangChain/LiteLLM architectures, and pgvector embeddings.

---

## 1. Local Branch-First Development

> [!IMPORTANT]
> **CREATE A LOCAL BRANCH FIRST**: Always start by creating a dedicated local branch from `main`:
> ```bash
> git switch -c <developer-or-agent>/main/<feature-name>
> ```
> Never develop or modify agent code directly on `main`.

---

## 2. Adding a New Agent Tool

1. Create or update a tool file under your agent tools directory (e.g. `agent/tools/` or `data/tools/`):
   ```python
   from typing import Annotated, Any
   from langchain_core.tools import tool

   @tool
   async def inspect_custom_metric(
       metric_name: Annotated[str, "The name of the metric to query"],
       days: Annotated[int, "Number of lookback days"] = 7,
   ) -> dict[str, Any]:
       """Query operational metrics from the database or external API."""
       # Perform database query or API call
       return {"metric": metric_name, "value": 42}
   ```
2. Export the tool in the tools package `__init__.py`.
3. Register the tool in your central agent runner's `TOOLS` list.
4. Log only the tool's name, duration and error type (`type(exc).__name__`, or `utils.error_log.error_summary` for a provider error; it decides with `from_provider`, not with `openrouter_status`, which also matches our own errors that carry a `status_code`). Questions, tool arguments, tool error text and a provider's error text are the user's content and never go to the log, at any level (`tests/test_log_privacy.py`).
5. A new route any signed-in account can call that calls OpenRouter or embeds for that account takes `llm_limits.request_slot(account_id)` (or `turn_slot` for a chat turn) before it queues for a shared slot, so one account cannot take them all. Owner-only embedding admin routes are exempt. A new query embedding goes through `hybrid_search` or takes `llm_limits.account_embedding_slot(account_id)` itself.

---

## 3. Tool-Calling RAG & Vector Knowledge Base

The AI service operates as a **Tool-Calling RAG Agent**:
1. **Pre-turn Retrieval**: Injects top relevance chunks into system context before iteration 1.
2. **Dynamic Tool Calling**: The agent calls `hybrid_search_knowledge_base` during reasoning loops for deep evidence gathering:
   ```python
   from agent.tools import hybrid_search_knowledge_base
   ```
   * Supported source filters: `['run_failure', 'backup_result', 'backup_fix', 'investigation']` (older chunks may also be `execution_log` or `chat_message`); search reads only the index (ADR 0008).
   * Combines Full-Text Search (tsvector), pgvector cosine similarity, and Reciprocal Rank Fusion (RRF).

---

## 4. Implementing Human-In-The-Loop (HITL) Actions

For sensitive or destructive actions (e.g., dispatching external emails, modifying records, triggering external deployments):
1. Keep pending confirmations in a shared store (a database table), not in process memory: the approval request can reach a different instance or worker than the stream that waits for it.
2. In the agent loop, before running the tool, store a pending row (id, owner, tool, arguments) and emit an event that also carries the model's tool call id, so the UI can pair it with the tool's start and end events:
   ```python
   if tool_name in CONFIRMATION_REQUIRED_TOOLS:
       confirm_id = str(uuid.uuid4())
       await confirmations.create(confirm_id, username=username, tool_name=tool_name, args=tool_args)
       yield json.dumps({
           "type": "confirm_required",
           "confirm_id": confirm_id,
           "name": tool_name,
           "args": tool_args,
           "tool_call_id": tool_call_id,
       })
       # Poll this confirmation's own row; on timeout or cancellation mark it expired.
       decision = await confirmations.wait_for_decision(confirm_id, timeout=120.0, poll_interval=0.5)
   ```
3. Let only the owner decide (a decision from another user looks like an unknown id), and refuse a second decision.
4. Treat a timeout as a rejection. Feed the approval or rejection back to the LLM context to continue safely.
5. Code paths that cannot ask (non-streaming chat, direct tool execution endpoints) must refuse these tools instead of running them.

---

## 5. Multi-Key API Failover

When interacting with external LLM APIs (e.g. OpenRouter, OpenAI, Anthropic):
- Resolve the keys for each request (the user's own key, or the server pool only where the operator allowed it for that account) and pass them explicitly; never keep a process-wide "current key" that concurrent requests change.
- Rotate to the next key only on HTTP `401`, `402` or `429`. Other errors, such as `400` for a bad request, are the caller's problem and must be returned, not retried on every key.
- A user's own key is never replaced by another user's key or, unless configured, by the server pool. In a bring-your-own-key product, never spend the operator's pool on other users: a user without a key gets a clear error that tells them how to add one.
- Give every call a timeout, disable hidden SDK retries, and put a deadline on the whole agent turn.
- Model choice on the user's key: list free models to everyone and paid ones marked as paid; refuse a paid model before the turn starts when the key has no credit, and when no model is chosen use the user's saved choice or a free default. Never fall back silently to a paid model; with no free model, refuse with a clear message. The deployment's embedding index is built only from a free embedding model (paid ones are refused for its generation), because every user's searches embed their query with it on their own key. A user who chooses another embedding model (a paid one included) gets a generation of their own (`embedding_generations.account_id`, migration 000053): it receives only their jobs (the queue filters on the account), is embedded only on their own stored key (`process_batch` raises `AccountKeyRequired` for the pool or another key; `account_drain_step` drains it, the ACTIVE one included so later data is embedded, and records `wait_reason`/`wait_until` when the key cannot pay), becomes ACTIVE for them alone only after its whole backfill (their investigations, queued again by `handle_backfill`, then their fixes, `backfill_completed_at` set by the last `backfill_account` page; logs and failures are never embedded) is queued and embedded, never on what the first scan queued alone (an account with no embedded-type job left but cancelled ones, or none at all, switches when the backfill ends: `complete_generation_if_done`); a dead backfill makes it FAILED with `wait_reason` `backfill_failed` and search stays on the previous index, and choosing the model again resumes that generation (new backfill, embedded items kept) instead of charging for them twice. Their searches use it only while the request runs on their own key (`search.search_generation`). A key's `limit_remaining` is its spending limit, not the account balance; say so wherever credit is shown.

---

## 6. Comprehensive Agent Test Suites

Use pytest with the network blocked, so a test that would call a real LLM, email server or backend fails instead:
```bash
# Unit tests (HTTP mocked with respx, LLMs replaced by fakes)
uv run pytest

# Integration tests against a disposable local database
TEST_DATABASE_URL=postgres://postgres:postgres@127.0.0.1:5432/postgres uv run pytest -m integration
```
