# AGENTS.md

This repository is an umbrella superproject for the Weave projects. It contains no product code:
every project lives in its own git submodule with independent history, CI, tags, and releases.

## Submodule behavior

- Each submodule records an exact commit pointer in this repository. The superproject is a
  reproducible snapshot, not a copy of the projects.
- Submodules track `main` via `.gitmodules` (`branch = main`), but a clone checks out the pinned
  commit in detached `HEAD` by default. Run `git switch main` inside a submodule before editing.
- A submodule change follows this sequence:
  1. Commit and push the change in the submodule repository.
  2. Run `git add <submodule>` in this repository.
  3. Commit the updated pointer here.
- Cross-repository changes are **not atomic**. A feature spanning `weave`, `weave-docs`, or an
  extension still needs separate commits and usually separate pull requests, plus a pointer update
  in this repository.
- Do not commit uncommitted work inside a submodule from here. Each submodule's own `AGENTS.md`
  and workflow rules apply.
- Do not hand-edit submodule contents. Edit the owning repository's checkout.

## Commands

```sh
# Clone everything
git clone --recurse-submodules https://github.com/prulloac/weave-superproject.git

# Initialize or restore pinned submodule commits
git submodule update --init --recursive

# Inspect pinned commits and working state
git submodule status
git submodule foreach 'git status --short --branch'

# Fast-forward every submodule to the latest commit on its tracked branch
git submodule update --remote --merge
git status

# Record updated pointers after reviewing them
git add <submodule>
git commit -m "chore: bump <submodule>"
```

Submodule tags and releases belong to the submodule repositories. Do not tag a product release
from this repository.

## Project layout

| Path | Role |
| --- | --- |
| `weave/` | Core CLI, engine, storage, MCP |
| `weave-ai/` | AI enrichment, embeddings, reranking, vision |
| `weave-code/` | Code and project analysis extension |
| `weave-codec-lz4/` | LZ4 codec extension |
| `weave-docs/` | Specs, ADRs, roadmap, backlog |
| `weave-git/` | Git source-provider extension |
| `weave-image/` | Image enrichment extension |
| `weave-skills/` | Agent skills and installers |

Extensions remain standalone binaries that depend on the published Weave contracts, never on this
repository layout or on core Go internals.
