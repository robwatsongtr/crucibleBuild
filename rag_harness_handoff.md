# Agentic RAG Harness — Design Handoff

Project slug/name: **TBD** — pick one when the new repo is created, then replace this placeholder.

This document is meant to be dropped into the new repo (root level) so a fresh Claude Code session can pick up helping with this project correctly from message one, without re-deriving any of this from scratch.

---

## Project Overview

A Python port of the *harness mechanics* behind CrucibleBuild (`~/Code/cruciblebuild`) — the stateless-API turn loop, the tool-use loop, the static/dynamic system-prompt split, and the provider-abstraction pattern — applied to a new, different problem: an **agentic RAG chat tool over scattered markdown dev docs** (architecture docs, build docs, etc.) spread across multiple personal repos.

This is **not** a port of CrucibleBuild's mentor/curriculum product (the mentor persona, constraint rules, phase FSM, curriculum bundle). That layer is deliberately dropped — only the underlying harness patterns are being reused.

**This is a hand-port, done for learning.** The collaboration model carries over from CrucibleBuild's own "inverted AI workflow" philosophy: the AI (any Claude Code session working on this repo) acts as a mentor — explains concepts, points at patterns, answers questions, checks syntax — but does **not** write the implementation. The person building this writes every line of code themselves. If asked to write code, decline and redirect to the relevant concept, the same way CrucibleBuild's own mentor profile would.

---

## Decisions Locked In

- **Language/runtime**: Python ≥3.10, ported from CrucibleBuild's TypeScript/Node harness.
- **Target application**: agentic RAG chat over scattered markdown dev docs across multiple repos — not a mentor/curriculum product.
- **Retrieval architecture**: **agentic RAG**, not naive RAG. Retrieval is exposed as a `search_docs` tool the model calls at its own discretion (possibly multiple times per turn, for multi-hop questions) — not pre-fetched into the system prompt unconditionally every turn. This means the agent loop needs the full tool-dispatch cycle (call model → check tool calls → execute → append result → loop until text), ported close to unchanged from CrucibleBuild's `agent-loop.ts`.
- **Embeddings**: local, via `sentence-transformers` (e.g. `BAAI/bge-small-en-v1.5` or `all-MiniLM-L6-v2`). No API key, no cost, fine at this corpus size. Chosen deliberately over hosted embedding APIs (Voyage, Gemini) because running local inference is the one genuinely new mechanic in this project that a hosted-API call wouldn't teach.
- **Vector store**: **hand-rolled**, not `chromadb`/FAISS/etc. Vectors + metadata persisted (format TBD, see Open/Undecided), ranked via brute-force cosine similarity in plain Python/`numpy`. Chosen because at this corpus size (a handful of repos' worth of markdown), hand-rolling is the only conceptually new part of "vector search" — reaching for a library would hide the one thing worth learning here. Can be swapped for `chromadb` later behind the same interface once the mechanics are understood.
- **Chunking strategy**: markdown docs are split on `##` headers only — not `###`; `###` subsections stay grouped under their parent `##` section unless a size ceiling forces a further split (by paragraph boundary). Each chunk gets a header breadcrumb prepended to its text before embedding (e.g. `lexing.md > Multi-character tokens — the lookahead problem`), both to improve retrieval quality and to support citing sources across the multi-repo corpus. Fenced code blocks are treated as atomic — a split never falls inside a ` ``` ` block.
- **Indexing**: manual, via a separate CLI command — not live/automatic. No file watcher wired into the chat path for v1. Re-running the indexer after doc changes is a deliberate manual step, kept simple on purpose.

---

## What Carries Over From CrucibleBuild (same pattern, mechanical translation)

- **Schemas** — zod → `pydantic.BaseModel`. New schemas needed: a `Chunk` model (`id`, `repo`, `file_path`, `header_breadcrumb`, `text`, `embedding`) and tool I/O schemas for `search_docs`.
- **Config/paths/constants** — direct port, no design change.
- **Logging** — stderr-only logger; no stdout pollution from anything but the REPL.
- **The `InferenceClient` abstraction** — keep this from day one even with only one provider (Anthropic) wired up. It's what makes adding a second provider later free, the same way it did in CrucibleBuild.
- **Streaming** — `client.stream(request, onDelta)` → the Anthropic Python SDK's streaming context manager, same shape.
- **CLI structure** — `commander` → `typer` or `click`. Two commands minimum: `index` (manual re-indexer) and `chat` (the REPL).
- **The REPL loop** — `readline` → plain `while True: input()`. Simpler than the original, since there's no file-watcher thread to coordinate with.
- **The turn-cycle/history model** — push user message, call model, push assistant response (or tool-call turn + tool-result turn), resend full history every call. Same mechanic regardless of language.

## What's Adapted (same idea, different job)

- **Static/dynamic system-prompt split** — reused, but the dynamic block's job changes: it no longer carries pre-fetched retrieval results (that's the agentic-RAG decision above); it just needs to tell the model the `search_docs` tool exists and when to reach for it. The caching mechanics (`cache_control: ephemeral` on the static block only) are unchanged.
- **"No write tools" sandboxing principle** — carries forward as: chat-time code never writes to the vector store; only the `index` command does. Same spirit as CrucibleBuild's read-only tool set, different enforcement point.
- **The file watcher** — not part of v1's chat path. A plausible v2 feature wired to the *indexer* instead (watch configured repo paths, trigger re-chunk+re-embed on save) rather than feeding a live dynamic context the way CrucibleBuild's watcher does.

## What's New (the actual learning in this project)

- **The markdown chunker** — header-split on `##`, breadcrumb prefix, code-block atomicity, paragraph fallback for oversized sections. No CrucibleBuild analog.
- **The embedding wrapper** — thin module around `sentence-transformers`; text in, vector out. New dependency, new mental model (running a small local model yourself, not calling a hosted chat API).
- **The hand-rolled vector store** — persistence + brute-force cosine similarity ranking in `numpy`. The one piece of genuinely new algorithmic work in the project.
- **The indexer command** — crawls configured repo paths, runs the chunker, runs the embedder, persists the result.
- **The `search_docs` tool + its handler** — embeds the incoming query, ranks against stored chunks, returns top-k with citations. Exposed to the model as a tool, not called unconditionally.

## What's Deliberately Dropped

- The mentor persona, constraint rules, escalation ladder.
- The phase FSM and `advance_phase` tool.
- The curriculum bundle directory convention (`<project>_curriculum/`).

---

## Open / Undecided

- **Index persistence format** — SQLite table vs. a flat JSON/pickle file holding a list of chunk records. Not yet decided; either is fine at this scale.
- **Chunk size ceiling** — what counts as an "oversized" `##` section that needs further splitting. Deliberately deferred until the chunker exists and real section sizes (from e.g. `architecture_docs/`, `luthor_curriculum/` in the CrucibleBuild repo) can be measured and used to calibrate a real number.
- **Dev tooling** (lint/format/test runner) — not discussed/locked yet. Suggested defaults below, treat as a starting point, not a decision.

---

## Suggested Porting/Build Order

1. **Schemas** — `Chunk`, `IndexConfig`, `search_docs` tool I/O models.
2. **Chunker** — header-split function, taking markdown text in, `Chunk` list out (minus embeddings).
3. **Embedding wrapper** — `sentence-transformers` call, text in, vector out.
4. **Vector store** — persistence + cosine-similarity ranking function.
5. **Indexer CLI command** — wires 2–4 together: crawl paths → chunk → embed → persist.
6. **`InferenceClient` interface + Anthropic adapter** — streaming, tool-use normalization, `cache_control` on the static block.
7. **`search_docs` tool definition + handler** — wraps the vector store's ranking function.
8. **Agent loop** — the tool-dispatch `while True` cycle; build this last since everything above is a dependency of it.
9. **REPL + `chat` CLI command** — thin wrapper tying the agent loop to `input()`.

---

## Dependencies

**Core (required):**
- `anthropic` — Anthropic Python SDK; streaming + tool use
- `pydantic` — schemas, the zod equivalent
- `sentence-transformers` — local embedding model (pulls in `torch` as a transitive dependency — expect a sizeable first install and a first-run model download)
- `numpy` — cosine similarity computation
- `typer` or `click` — CLI framework, the `commander` equivalent
- `python-dotenv` — API key loading from `.env`, same convention as CrucibleBuild's `ANTHROPIC_API_KEY`

**Stdlib (no install needed):**
- `sqlite3` — if SQLite is chosen for chunk persistence (see Open/Undecided)
- `json` or `pickle` — if a flat file is chosen instead

**Suggested dev tooling (not yet locked — mirrors CrucibleBuild's `CODING_STANDARDS.md`/`PRE_COMMIT_SETUP.md` conventions):**
- `mypy` — static type checking; the `tsc --noEmit` equivalent. Run with `--strict` from the start if the goal is to keep the same type discipline as the TS original.
- `pytest` — test runner; the `vitest` equivalent.
- `ruff` + `black` — lint/format; the ESLint+Prettier equivalent.

---

## Suggested Repository Layout

```
<project>/
  schemas/
    chunk.py
    tool_io.py
  services/
    chunker.py          # markdown header-split logic
    embedder.py          # sentence-transformers wrapper
    vector_store.py      # persistence + cosine similarity ranking
  agent/
    inference_client.py  # abstract interface (Protocol/ABC)
    anthropic_client.py  # streaming adapter, cache_control
    tool_registry.py     # search_docs tool declaration
    tool_handlers.py     # search_docs handler, wraps vector_store
    agent_loop.py         # tool-dispatch turn loop
  cli/
    index_cmd.py          # `index` command
    chat_cmd.py            # `chat` command
    main.py                # entry point, wires commands
  config/
    constants.py
    paths.py
  logging/
    logger.py
  tests/                   # mirrors the layout above
```

---

## Background Reading

The harness concepts this project reuses are documented in CrucibleBuild's `architecture_docs/` (`HISTORY_AND_TURN_CYCLE.md`, `LLM_CONTEXT_MODEL.md`, `EXECUTION_FLOW.md`, `ASYNC_EVENT_LOOP_CLOSURE.md`, `LLM_IDENTITY_ARCHITECTURE.md`) and `src/agent/ADAPTERS.md`. If a question comes up about *why* the original pattern works a certain way, those docs are the source of truth — this handoff only records what was decided for this project, not the full reasoning.
