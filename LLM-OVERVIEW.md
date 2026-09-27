<!-- janitor:begin:overview -->
<!-- janitor:fingerprint:overview sha256=991f929b7cdf58e14c182790082221cfa88e2c955ff655cf340ee1d6e3a71415 managed=d9adac4116385d29a46718b8829514d20547a9766ca14f141d8659a1cdcebb0b -->
# LLM-OVERVIEW — docs-cache
> Current compressed briefing. Updated 2026-09-25. Agent behavior is defined in `AGENTS.md`. This derived file is not an independent authority.

## What this repo is
`docs-cache` is a centralized, offline-accessible documentation cache repository for AI agents. It stores static Markdown snapshots of external documentation for libraries, frameworks, tools, and services to reduce WebSearch API quota consumption, eliminate doc drift, and provide rapid local reference.

Documentation files are consumed across projects by creating symlinks in target repositories under `docs/external/<name>` pointing back to this central store.

## Machine & Host Ownership
- **Checkout Path**: `/Volumes/2TB_SSD/GitHub/docs-cache` (referenced in project manifests alternatively as `/home/ubuntu/github/docs-cache/docs/cache`).
- **CLI Maintenance**: The `docs-link` CLI utility is maintained externally in the `oneshot` repository (`https://github.com/Khamel83/oneshot/blob/master/scripts/docs-link`) and installed to `~/.local/bin/docs-link`. The in-repo `bin/` directory is legacy.
- **Consumer Projects**: Target projects track linked documentation state in `.docs-links.json` and configure agent caching rules via `~/.claude/rules/docs-cache-pattern.md`.

## What is actually built
The repository contains no compilation outputs or binary build artifacts; it is a structured repository of documentation and research assets:
- **`docs/cache/`**: Document catalog indexed via `docs/cache/.index.md`, divided into categories:
  - `javascript/`: Astro, BetterAuth, Hono, Next.js, Playwright, React, TypeScript, Vite, Zod.
  - `python/`: Beautiful Soup 4, Click, FastAPI, HTTPX, Poetry, Pydantic, pytest, Requests, TikToken, Transformers, Uvicorn.
  - `services/`: Cloudflare, Docker, Docker Compose (with index references to Tailscale, Polymarket, etc.).
  - `tools/`: Category for frameworks, utilities, and infrastructure tools.
- **`docs/research/`**: Workspace for research findings.
- **Environment**: Configured via `.env` (template at `.env.example`) supporting `EXA_API_KEY` (Exa API / `/freesearch`) and `JINA_API_KEY` (web reading/summarization).

## Canonical entry points
- **Documentation Catalog**: `docs/cache/.index.md`
- **Repo Instructions & Overview**: `README.md`
- **Agent Guidelines**: `CLAUDE.md`
- **CLI Tool**: `docs-link` (commands: `add`, `list`, `remove`, `available`, `sync`)
- **Environment Template**: `.env.example`
- **Legacy Script Directory**: `bin/`
<!-- janitor:end:overview -->
