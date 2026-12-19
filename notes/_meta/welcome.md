---
id: "_meta/welcome"
title: "Personal GitHub Context Layer Overview"
repo: "amilawjsr/knowledge-repo"
type: architecture
summary: "Canonical architecture of the personal GitHub Context Layer: automated atomic notes, Supabase Graph+Vector GraphRAG store, Cloudflare Workers Knowledge Server, and universal IDE plugins."
tags: ["context-layer", "graphrag", "architecture", "mcp", "cloudflare", "supabase"]
entities:
  - id: "authoring-agent"
    label: "Authoring Agent"
    type: service
  - id: "ingestion-agent"
    label: "Ingestion Agent"
    type: service
  - id: "knowledge-server"
    label: "Knowledge Server (MCP + REST)"
    type: service
  - id: "supabase-graph-vector"
    label: "Supabase pgvector + Knowledge Graph"
    type: technology
relations:
  - target: "entity:authoring-agent"
    relation: USES
  - target: "entity:ingestion-agent"
    relation: USES
  - target: "entity:knowledge-server"
    relation: IMPLEMENTS
  - target: "entity:supabase-graph-vector"
    relation: DEPENDS_ON
source_commits: []
source_prs: []
source_files: ["README.md"]
confidence: 1.0
updated_at: "2026-12-19T00:00:00Z"
---

# Personal GitHub Context Layer Overview

## Purpose
This repository stores concise, atomic Markdown knowledge notes (`<= 200` lines each) automatically synthesized from commits, pull requests, releases, and new repositories across the `amilawjsr` GitHub account.

## End-to-End Pipeline
1. **GitHub Webhooks (GitHub App)** deliver events (`push`, `pull_request`, `repository`, `release`) for all current and future repositories to Cloudflare Workers (`POST /webhooks/github`).
2. **Authoring Agent** asynchronously inspects diffs, PR context, and existing notes, then opens a Pull Request in `amilawjsr/knowledge-repo`.
3. **Ingestion Agent** parses YAML frontmatter and `[[wikilinks]]` upon merge, embeds heading-aware chunks with Gemini `gemini-embedding-001` (768-dim), and upserts nodes, edges, and vectors into Supabase Postgres.
4. **Nightly Reconciliation Agent** runs daily at `02:00 UTC` via Cloudflare Cron Triggers to heal any hash drift, orphan notes, or uncovered repositories.
5. **Knowledge Server** exposes hybrid Vector + Full-Text + Graph search (RRF) over both REST (`/api/*`) and Streamable HTTP MCP (`/mcp`) for Antigravity, VS Code Copilot (`@context`), Claude Code, Cursor, and Codex.
