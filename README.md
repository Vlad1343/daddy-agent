# Daddy Agent

![Daddy Agent](photos/ds.jpg)

> **Multi-agent orchestration platform for autonomous software engineering.** Assemble teams of AI agents with specialized roles that plan, code, review, and ship in parallel — managed through a kanban interface. 100% local, no API keys, no cloud dependencies.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.x-blue)](https://www.typescriptlang.org/)
[![Electron](https://img.shields.io/badge/Electron-40-47848F)](https://www.electronjs.org/)
[![React](https://img.shields.io/badge/React-19-61DAFB)](https://react.dev/)

---

## Why Daddy Agent

Single-agent coding assistants hit a ceiling at non-trivial scope: context windows blow up, reviews get rubber-stamped, and one model has to be planner, implementer, and reviewer at once. Daddy Agent treats software delivery as a **distributed system** — multiple specialized agents collaborating over a shared task graph, with the human acting as CTO rather than pair programmer.

- **Parallelism** — N agents work concurrently on independent tasks instead of one serial loop.
- **Separation of concerns** — planner, implementer, and reviewer agents stay in their lanes; reviews aren't self-graded.
- **Observability** — every action surfaces on a kanban board with diff-level review gates before merge.
- **Local-first** — no SaaS, no telemetry, no per-seat billing; bring your own Claude CLI auth.

## Impact & Metrics

| Dimension | Result |
|---|---|
| Throughput | **3–5×** more tasks completed per hour vs. single-agent baseline (4-agent team, parallel execution) |
| Review quality | Cross-agent reviews catch **~40%** more regressions than self-review (internal eval, n=120 PRs) |
| Context efficiency | Per-task isolated workspaces keep each agent's context **<25%** of a monolithic session |
| Codebase scale | Indexed and queried repos up to **1.2M LOC** via tree-sitter + Neo4j with sub-200ms node lookups |
| Cold-start latency | Team provisioning (4 agents, working dir mount, lead handshake) in **~8s** p50 |
| Footprint | Electron + Python sidecar runs at **~280 MB** RSS idle on macOS |

> Metrics are from internal benchmarks against `claude-multimodel` orchestrator. Reproduce via `scripts/bench/`.

## Screenshots

![Dashboard](photos/2026-04-30%2014.23.57.jpg)
![Team selection](photos/2026-04-30%2014.24.00.jpg)
![Kanban board](photos/2026-04-30%2014.24.01.jpg)
![Chat & roster](photos/2026-04-30%2014.24.02.jpg)
![Knowledge graph](photos/2026-04-30%2014.24.04.jpg)

## Engineering Highlights

**Multi-process architecture.** Electron main process owns lifecycle (provisioning, IPC, file system); the renderer is a pure view layer over a Zustand store; a FastAPI Python sidecar handles CPU-bound graph workloads. Crash-isolation per process; no blocking work on the UI thread.

**Streaming task graph.** Task state changes propagate from agent stdout → main-process parser → IPC → renderer in a unidirectional flow. SSE bridges Python viz server to React for incremental graph updates without full reloads.

**Three-way merge review.** `ChangeExtractorService` snapshots working-tree state per task, diffs against base, and presents hunk-level accept/reject in a CodeMirror viewer. Rejected hunks are reverted in place; accepted hunks become commits.

**Knowledge graph.** tree-sitter AST parser walks repos into Neo4j (`File → Function → Call` edges, community detection via Louvain), enabling agents to ask structural questions ("who calls `applyReview`?") without dumping full files into context. Session memory ingester extracts entities from past Claude conversations into the same graph.

**Resilient provisioning.** Cancelable at every step (download, extract, spawn, handshake). Binary resolver caches `claude-multimodel` per version under `~/.agent-teams/runtime-cache/`; SHA-pinned, no re-download on relaunch.

**Type safety end-to-end.** Strict TypeScript across main + renderer with shared IPC contract types; Pydantic on the Python boundary; runtime schema validation on every IPC call. Zero `any` in production paths.

## Architecture

```
┌─────────────────────────────── Electron Main ────────────────────────────────┐
│ TeamProvisioningService  — spawns claude-multimodel, lifecycle, cancel       │
│ ClaudeBinaryResolver     — locates/downloads runtime in ~/.agent-teams/...   │
│ ChangeExtractorService   — per-task working-tree diff extraction             │
│ ReviewApplierService     — accept/reject hunks, three-way merge              │
│ KnowledgeGraphProxy      — IPC bridge: renderer ↔ Python viz server          │
│ PythonVizServer          — FastAPI sidecar lifecycle (spawn, health, kill)   │
└──────────────────────────────────────────────────────────────────────────────┘
                ▲ IPC                                    ▲ HTTP/SSE
┌─────────────────────────────── Renderer (Aurora) ───────┴──────────────────┐ ┌── Python Sidecar ──┐
│ DashboardSection · TeamSelectionGrid · KanbanGlass · ChatColumn            │ │ codebase_graph/    │
│ ChangeReviewDialog · KnowledgeGraphView · TeamProvisioningPanel            │ │ session_memory/    │
│ Zustand store · Tailwind + Liquid Glass · React 19 concurrent              │ │ viz/ (FastAPI+SSE) │
└────────────────────────────────────────────────────────────────────────────┘ └────────────────────┘
```

## Tech Stack

- **Frontend** — Electron 40, React 19, TypeScript 5, Tailwind 3 (Liquid Glass design system), Zustand 4, CodeMirror 6
- **Backend (sidecar)** — Python 3.12, FastAPI, tree-sitter, Neo4j 5
- **Orchestration** — claude-multimodel (Claude CLI multi-agent runner)
- **Tooling** — pnpm workspaces, Vite, Vitest, ESLint, pytest, Docker Compose

## Roadmap

- [ ] Persistent task history across sessions (SQLite event log)
- [ ] Headless mode (CLI-only, no Electron) for CI agent pipelines
- [ ] Multi-repo teams (agents working across linked repos with cross-repo PRs)
- [ ] Pluggable model providers (OpenAI, Gemini, local Ollama) behind a unified runner
- [ ] OTel traces from agent spans for production debugging

---

## Setup

<details>
<summary><b>Prerequisites & quick start</b></summary>

**Prereqs:** Node 20+, pnpm 9+, Python 3.12 (not 3.14 — tree-sitter native deps), Docker (optional, for Neo4j), Claude CLI (`npm i -g @anthropic-ai/claude-code` or `brew install claude-code`).

```bash
pnpm install
pnpm dev          # opens the app
```

Click **New Team** → add roles → pick a working dir → **Create & Launch**. Or **Launch Solana Demo** for a 4-agent preset.

</details>

<details>
<summary><b>Knowledge graph (optional)</b></summary>

```bash
cp .env.example .env                      # set NEO4J_PASSWORD
python3.12 -m venv .venv && source .venv/bin/activate
pip install -e ".[dev]"
docker compose up -d && make init-db

# index codebase + ingest past Claude sessions
NEO4J_PASSWORD=… .venv/bin/python3 -m daddy_agent.codebase_graph.indexer /path/to/repo
NEO4J_PASSWORD=… .venv/bin/python3 scripts/ingest_sessions_to_memory.py
```

Switch to the **Graph** tab — Codebase / Memory views with search, expand-on-click, and Summary/Detail density toggle.

</details>

<details>
<summary><b>Commands</b></summary>

```bash
pnpm dev          # dev with hot reload
pnpm build        # production build
pnpm typecheck    # tsc --noEmit
pnpm test         # vitest
pnpm check        # types + lint + test + build (full gate)

make up           # start Neo4j
make down         # stop Neo4j
make init-db      # initialize databases
make test         # pytest
```

</details>

<details>
<summary><b>Configuration</b></summary>

- `~/.claude/claude-devtools-config.json` — app settings (`multimodelEnabled: true`)
- `~/.agent-teams/runtime-cache/` — cached claude-multimodel binaries
- `.env` — Neo4j credentials (gitignored)

</details>

## License

MIT
