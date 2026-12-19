# Weave Superproject

Umbrella repository that pins the Weave project repositories as git submodules. It contains no
product code: each submodule stays an independent repository with its own history, CI, tags, and
releases.

## Projects

| Path | Repository | Role |
| --- | --- | --- |
| `weave/` | [prulloac/weave](https://github.com/prulloac/weave) | Core CLI, engine, storage, MCP |
| `weave-ai/` | [prulloac/weave-ai](https://github.com/prulloac/weave-ai) | AI enrichment, embeddings, reranking, vision |
| `weave-code/` | [prulloac/weave-code](https://github.com/prulloac/weave-code) | Code and project analysis extension |
| `weave-codec-lz4/` | [prulloac/weave-codec-lz4](https://github.com/prulloac/weave-codec-lz4) | LZ4 codec extension |
| `weave-docs/` | [prulloac/weave-docs](https://github.com/prulloac/weave-docs) | Specs, ADRs, roadmap, backlog |
| `weave-git/` | [prulloac/weave-git](https://github.com/prulloac/weave-git) | Git source-provider extension |
| `weave-image/` | [prulloac/weave-image](https://github.com/prulloac/weave-image) | Image enrichment extension |
| `weave-skills/` | [prulloac/weave-skills](https://github.com/prulloac/weave-skills) | Agent skills and installers |

## Clone

```sh
git clone --recurse-submodules https://github.com/prulloac/weave-superproject.git
```

For an existing checkout, initialize or update every submodule:

```sh
git submodule update --init --recursive
```

## Daily workflow

Each submodule tracks `main`. By default it checks out a detached commit recorded by this
repository. To edit, switch to `main` inside the submodule first:

```sh
cd weave
git switch main
# edit, commit, push as usual
```

After pushing a submodule change, update the pointer in this repository:

```sh
git add weave
git commit -m "chore: bump weave"
```

To fast-forward every submodule to the latest commit on its tracked branch:

```sh
git submodule update --remote --merge
git status
# review and commit the updated pointers
```

Useful checks:

```sh
git submodule status
git submodule foreach 'git status --short --branch'
```

## Boundaries

- The superproject does **not** make cross-repository changes atomic: code, docs, specs, and
  pointer bumps are still separate commits and usually separate pull requests.
- Extensions remain standalone binaries that depend on the published Weave contracts, not on this
  repository layout.
- Release tags belong to each submodule repository; this repository records a compatible snapshot
  of their commits.
