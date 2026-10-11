# LLM-OVERVIEW — docs-cache
> Current compressed briefing. Updated 2026-10-04. Agent behavior is defined in `AGENTS.md`. This derived file is not an independent authority.

## What this repo is

A centralized documentation cache for AI agents. Stores external service documentation locally so agents can reference it before using WebSearch. The repo contains no application code — it is a pure documentation repository with a CLI tool for managing symlinks to cached docs. The `docs-link` CLI (maintained externally in the `oneshot` repo) creates symlinks in `docs/external/<name>` pointing to the central cache.

## Machine & Host Ownership

No multi-host information available. Per `homelab.yaml`, this is a single-project service owned by `homelab`, lifecycle `development`, monitoring state `standby`. Runtime production host and managed_by are both `unknown`. No health checks, dependencies, or secret references are defined.

## What is actually built

**Documentation cache** (`docs/cache/`): Organized by category — `tools/` (Convex, Supabase, Vercel, Traefik, n8n), `python/` (FastAPI, HTTPX, Poetry, Typer), `javascript/` (Next.js), `services/` (Docker, Tailscale). Full catalog at `docs/cache/.index.md`.

**Library catalog** (`library-catalog.md`): 514 libraries cataloged with documentation references.

**docs-link CLI** (`bin/docs-link`): External tool installed to `~/.local/bin/docs-link`. Commands: `add <name>...`, `list`, `remove <name>`, `available`. Creates symlinks in `docs/external/<name>`.

**Supporting directories**: `docs/external/` (linked docs), `docs/findings/`, `docs/research/`.

**Project contract** (`homelab.yaml`): Schema `homelab.project/v1`. Defines project metadata, monitoring (standby), runtime (unknown host), health (no checks), observability (event sink to homelab-api), and operations (index: README.md, operations: docs/OPERATIONS.md).

**No application code, API routes, database tables, or runtime services exist in this repository.**

## Canonical entry points

- `README.md` — primary documentation and usage guide
- `bin/docs-link` — CLI for managing documentation symlinks
- `docs/cache/.index.md` — full catalog of cached documentation
- `library-catalog.md` — 514-library documentation catalog
- `homelab.yaml` — project contract and operational metadata
- `CLAUDE.md` / `CONTEXT.md` — agent context files

<!-- janitor:brief-provenance
{"body_sha256": "532413046efaf85fc0da986ffdc7fdce0652c1fb5bdb1575ac90248adada25c8", "default_branch": "master", "generated_at": "2026-10-04T12:19:17+00:00", "input_dirty": false, "input_hashes": {"LLM-OVERVIEW.md": "46becc9c7c2f96b1a9dd011dced50f9859cfd6c92b925a242dc5dad2dbc177e1", "README.md": "daa04de602894de2ce4bcdaf8b8f1248692b36e09438b37044c58e7c421e3dd3", "homelab.yaml": "9cece34762a9654a1eb9db1c29b7df8061da6f152bb87182b58a549c64fa4ddc"}, "lifecycle": "archived", "observed_default_branch_sha": "51823c78c505ebe184c15d76d1060abeda3ca1f4", "origin_repository": "Khamel83/docs-cache", "prompt_sha256": "72d9013313cb868c0efcffdf4bfd05c041d90af86cedbdd4f1ddff6eb8d15fe4", "repository": "Khamel83/docs-cache", "repository_id": "R_kgDORLM1qg", "schema": "janitor.brief/v1", "source_observed_at": "2026-10-04T12:18:52+00:00", "source_sha": "05743a165a8c91d2f150ebb9381fd8bcddc3e5f9", "source_status": "local_commit", "visibility": "public"}
-->
