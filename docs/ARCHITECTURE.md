# Architecture

Daddy Agent has two halves:

- **App:** an Electron desktop app in TypeScript and React, with the agent teams, kanban board and code review.
- **Knowledge graph backend:** a Python sidecar on Neo4j, with a codebase graph and a session memory graph.

They live in one repo as a pnpm workspace plus a Python package.

## Tree

```
daddy-agent/
├── src/
│   ├── main/                 Electron main process: IPC handlers, services (teams, sessions, git), workers, HTTP
│   ├── preload/              Electron preload bridge between main and renderer
│   ├── renderer/             React UI: components, store (slices), hooks, features, styles
│   ├── shared/               Types, constants and utils used by both main and renderer
│   ├── features/
│   │   └── agent-graph/      Agent graph feature wiring
│   ├── types/                Global type declarations
│   └── daddy_agent/          Python package (Neo4j backend)
│       ├── codebase_graph/   Tree-sitter parsing into a codebase knowledge graph, plus queries
│       ├── codebase_mcp/     MCP server exposing the codebase graph to agents
│       ├── session_memory/   Session memory graph (entities, embeddings)
│       ├── viz/              Graph visualisation helpers
│       └── neo4j_client.py   Shared Neo4j connection
├── packages/
│   └── agent-graph/          Workspace package: agent graph rendering
├── agent-teams-controller/   Workspace package: team controller (built before the app)
├── mcp-server/               Workspace package: built-in MCP server (bundled into the app)
├── test/                     TypeScript tests (Vitest): main/, renderer/, shared/, fixtures/, mocks/
├── tests/                    Python tests (pytest) for src/daddy_agent
├── scripts/                  Database init, session ingestion, SRI hash helpers
├── resources/                App icons, pricing data, runtime files, demo video
├── build/, public/, bin/     Packaging entitlements, public assets, dev helper (kill-dev)
├── docs/                     This file, feature docs (codebase MCP, session memory, viz), plans/
├── photos/                   README screenshots
├── .design-handoff-v3/       Design prompt referenced by the hero mascot component
├── package.json              App scripts (dev, build, dist, test, lint); pnpm is the package manager
├── pnpm-workspace.yaml       Workspace packages
├── pyproject.toml            Python package and tool config
├── docker-compose.yml        Local Neo4j
├── Makefile                  Shortcuts for the Python side
└── .env.example              Copy to .env: Neo4j connection, database names, OpenAI key
```

## Run it again later

Full setup is in the README. In short:

```
pnpm install && pnpm dev                     # desktop app
cp .env.example .env                         # set NEO4J_PASSWORD
python3.12 -m venv .venv && source .venv/bin/activate && pip install -e ".[dev]"
docker compose up -d && make init-db         # Neo4j + databases
```

Docs: [codebase MCP](codebase-mcp.md), [session memory](session-memory.md), [viz](viz.md), [Neo4j plan](plans/neo4j-knowledge-graphs.md).
