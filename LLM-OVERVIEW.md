# LLM-OVERVIEW — docs-cache
> Current compressed briefing. Updated 2026-09-13. Agent behavior is defined in `AGENTS.md`. This derived file is not an independent authority.

## What this repo is
`docs-cache` is a centralized repository caching external library, framework, tool, and service documentation. It provides a local reference source for AI agents prior to using secondary tools like `/freesearch` or external WebSearch.

## Machine & Host Ownership
No multi-host information available (`homelab.yaml` records runtime host and management target as `unknown` for unit `docs-cache`).

## What is actually built
- **Documentation Storage Hierarchy (`docs/cache/`)**: Structured cache containing documentation sets across categories including `tools/` (Convex, Supabase, Vercel, Traefik, n8n), `python/` (FastAPI, HTTPX, Poetry, Typer, Click), `javascript/` (Next.js, Astro, BetterAuth, React), `services/` (Docker, Tailscale, Polymarket, Cloudflare Workers), Anthropic/Claude SDKs, cookbooks, skills, and homelab infrastructure docs.
- **Library Catalog (`library-catalog.md`)**: A tracking index listing over 500 cataloged external libraries and documentation targets.
- **Symlink Management (`bin/docs-link`)**: CLI tool integration (sourced from `oneshot`) for adding, removing, and listing documentation symlinks (`docs/external/<name>`) into target project workspaces.
- **Homelab Contract (`homelab.yaml`)**: Project metadata definition conforming to `homelab.project/v1`, marking lifecycle as `development`, monitoring state as `standby`, and event sink destination `homelab-api:/observations`.

## Canonical entry points
- `docs/cache/`: Primary directory hosting cached external documentation files.
- `library-catalog.md`: Comprehensive index of available external libraries.
- `bin/docs-link`: CLI executable entry point for managing documentation symlinks across project repositories.
- `homelab.yaml`: Homelab project contract and metadata definition.
- `README.md`: User and agent operational guide for `docs-link` commands and lookup fallbacks.
