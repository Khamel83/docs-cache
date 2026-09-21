# LLM-OVERVIEW — docs-cache
> Current compressed briefing. Updated 2026-09-19. Agent behavior is defined in `AGENTS.md`. This derived file is not an independent authority.

## What this repo is
A centralized offline cache of external service, tool, and library documentation designed for AI agents to query prior to web searching. Enforces a strict search resolution hierarchy (`cache → freesearch → training → websearch`) to conserve external API quotas and minimize retrieval latency. Registered under the Homelab schema contract as service `docs-cache` (lifecycle: `development`, owner: `homelab`).

## Machine & Host Ownership
According to `homelab.yaml`, production runtime host is listed as `unknown` (managed_by: `unknown`, unit: `docs-cache`); no active multi-host deployment information is available.

## What is actually built
- **Central Offline Documentation Cache (`docs/`)**:
  - `docs/cache/`: Categorized reference collections containing cached technical documentation:
    - `python/`: Libraries including FastAPI, HTTPX, Poetry, Typer, Click, Transformers, TikToken, BeautifulSoup, Uvicorn.
    - `javascript/`: Next.js, Astro, BetterAuth, React, Playwright.
    - `services/`: Docker, Tailscale, Polymarket, Cloudflare Workers.
    - `tools/`: Convex, Supabase, Vercel, Traefik, n8n, Sentry.
    - `anthropic/`: Claude cookbooks, quickstarts, Anthropic skills, Claude Code, and SDK documentation.
    - `homelab/`: Internal homelab infrastructure references.
  - `docs/cache/.index.md`: Master index file cataloging cached offline documentation targets.
  - `docs/external/`: Target mount/symlink directory where consumer projects attach documentation links.
  - `docs/findings/` & `docs/research/`: Analytical records and technical research findings.
- **Library Catalog Inventory (`library-catalog.md`)**:
  - Comprehensive index tracking 514 priority and standard third-party libraries across software ecosystems.
- **Symlink CLI Tooling (`bin/docs-link`)**:
  - Executable shell script for symlink management (distributed via `oneshot` to `~/.local/bin/docs-link`):
    - `docs-link add <name>...`: Creates relative symlinks under `docs/external/<name>` targeting `docs/cache/`.
    - `docs-link list`: Lists active documentation symlinks in the current workspace.
    - `docs-link available`: Scans and reports available document collections in the cache.
    - `docs-link remove <name>`: Deletes specified documentation symlinks.
- **Agent Integration Protocols (`CLAUDE.md`, `CONTEXT.md`)**:
  - Encodes smart discovery, Context Hub annotations, and direct rule referencing via `~/.claude/rules/docs-cache-pattern.md`. Enforces cache lookup before using web search tools.
- **Homelab Contract Declaration (`homelab.yaml`)**:
  - Schema contract `homelab.project/v1` declaring service metadata (`id: docs-cache`, `kind: service`, `lifecycle: development`, `owner: homelab`).
  - Monitoring state set to `standby`.
  - Health checks sourced via `homelab-api` (empty check set).
  - Observability configured with event sink `homelab-api:/observations` under a `sanitized` evidence policy.
  - Zero required or optional external runtime dependencies.
  - Operations documentation mapped to `docs/OPERATIONS.md`.

## Canonical entry points
- `README.md`: Central user guide, installation patterns via `oneshot`, and usage instructions.
- `library-catalog.md`: Master registry of all 514 tracked third-party libraries.
- `docs/cache/.index.md`: Primary discovery index for offline cached documentation.
- `bin/docs-link`: CLI tool entry point for symlink generation and documentation management.
- `homelab.yaml`: Homelab project definition, runtime, monitoring, and contract specification.
- `CLAUDE.md`: Agent configuration and documentation query precedence rules.
