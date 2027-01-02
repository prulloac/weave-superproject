# Kumonosu Superproject

Umbrella repository that pins the Kumonosu project repositories as git submodules. It contains no
product code: each submodule stays an independent repository with its own history, CI, tags, and
releases.

## Projects

| Path | Repository | Role |
| --- | --- | --- |
| `kumonosu/` | [prulloac/kumonosu](https://github.com/prulloac/kumonosu) | Core CLI, engine, storage, MCP, built-in codecs (`none`, `zstd`, `lz4`) |
| `kumonosu-extensions/` | [prulloac/kumonosu-extensions](https://github.com/prulloac/kumonosu-extensions) | Consolidated first-party Go extensions (`kumonosu-ai`, `kumonosu-code`, `kumonosu-git`, `kumonosu-image`) |
| `kumonosu-docs/` | [prulloac/kumonosu-docs](https://github.com/prulloac/kumonosu-docs) | Specs, ADRs, roadmap, backlog |
| `kumonosu-skills/` | [prulloac/kumonosu-skills](https://github.com/prulloac/kumonosu-skills) | Agent skills and installers |
| `kumonosu-ui/` | [prulloac/kumonosu-ui](https://github.com/prulloac/kumonosu-ui) | Desktop UI (Wails) |

Legacy individual plugin repositories (`kumonosu-ai`, `kumonosu-code`, `kumonosu-codec-lz4`,
`kumonosu-git`, `kumonosu-image`) are archived on GitHub and removed from `.gitmodules`.

## Clone

```sh
git clone --recurse-submodules https://github.com/prulloac/kumonosu-superproject.git
```

For an existing checkout, initialize or update every submodule:

```sh
git submodule update --init --recursive
```

## Daily workflow

Each submodule tracks `main`. By default it checks out a detached commit recorded by this
repository. To edit, switch to `main` inside the submodule first:

```sh
cd kumonosu
git switch main
# edit, commit, push as usual
```

After pushing a submodule change, update the pointer in this repository:

```sh
git add kumonosu
git commit -m "chore: bump kumonosu"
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
- Extensions remain standalone binaries that depend on the published Kumonosu contracts, not on this
  repository layout.
- Release tags belong to each submodule repository; this repository records a compatible snapshot
  of their commits.
