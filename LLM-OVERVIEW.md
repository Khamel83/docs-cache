# LLM-OVERVIEW — docs-cache
> Current compressed briefing. Updated 2026-09-27. Agent behavior is defined in `AGENTS.md`. This derived file is not an independent authority.

## What this repo is
A centralized offline documentation cache and linking mechanism for AI agents across homelab repositories. It maintains curated, static documentation for third-party tools, libraries, SDKs, and infrastructure services to minimize external WebSearch quota consumption and enforce an explicit retrieval hierarchy: Cache → FreeSearch → Training Data → WebSearch.

## Machine & Host Ownership
No multi-host information is available; `homelab.yaml` records `runtime.production.host: unknown` (`managed_by: unknown`, `unit: docs-cache`, `monitoring.state: standby`) and live status probing is disabled.

## What is actually built
- **Project Contract (`homelab.yaml`)**: Declarative metadata under schema `homelab.project/v1` identifying project `docs-cache` (lifecycle: `development`, kind: `service`, owner: `homelab`). Defines observability sinks (`homelab-api:/observations` with sanitized evidence policy), secret broker consumer `docs-cache`, health checks via `homelab-api`, zero external dependencies, and operations documentation at `docs/OPERATIONS.md`.
- **Documentation Cache Core (`docs/cache/`)**: Centralized tree of curated service and library documentation indexed via `docs/cache/.index.md`. Partitions include:
  - `tools/`: Convex, Supabase, Vercel, Traefik, n8n.
  - `python/`: FastAPI, HTTPX, Poetry, Typer, Click, Uvicorn, Transformers, TikToken, BeautifulSoup.
  - `javascript/`: Next.js, Astro, Better Auth, React, Playwright.
  - `services/`: Docker, Tailscale, Polymarket, Cloudflare Workers, Sentry.
  - Anthropic & AI Tooling: Claude cookbooks, quickstarts, anthropic-tools, Anthropic skills, claude-code, and Anthropic SDKs.
  - Homelab Infrastructure: Core architecture and service reference material.
- **Library Catalog (`library-catalog.md`)**: Master catalog listing 514 external libraries prioritized for cached reference.
- **Symlink Management Utility (`bin/docs-link`)**: Shell/CLI executable providing subcommands to link cached documentation into consuming project trees (`docs/external/<name>`). Distributed and installed to `~/.local/bin/docs-link` via the `oneshot` repository.
- **Directory Layout (`docs/`)**: Subdivided into `docs/cache/` (authoritative content store), `docs/external/` (active symlink mount references), `docs/findings/` (investigation records), and `docs/research/` (background analysis).
- **Agent Integration Layer (`CLAUDE.md`, `CONTEXT.md`)**: Configures repository discovery rules and establishes pattern imports (`~/.claude/rules/docs-cache-pattern.md`) instructing agents to query local cache directories prior to initiating web requests.

## Canonical entry points
- `bin/docs-link`: CLI tool managing local documentation symlinks (`add`, `list`, `remove`, `available`).
- `docs/cache/.index.md`: Primary index and catalog of all cached documentation artifacts.
- `library-catalog.md`: Comprehensive catalog of 514 tracked external libraries.
- `homelab.yaml`: Machine-readable homelab project contract and runtime configuration.
- `README.md`: Central documentation detailing setup, symlink workflows, and search precedence.
- `docs/OPERATIONS.md`: Operations and administrative runbook declared in `homelab.yaml`.
