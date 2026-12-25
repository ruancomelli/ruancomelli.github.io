+++
title = "gitree"
description = "Native git worktree workflow CLI in Rust built around a bare-clone layout"
weight = 4

[taxonomies]
tags = ["Rust", "Git", "CLI", "Open Source"]

[extra]
local_image = "projects/gitree/gitree-hero.jpeg"
+++

A native `git worktree` workflow CLI written in Rust that implements a bare-clone + worktree layout, giving every branch its own clean sibling directory without replacing regular `git` commands.

<div style="text-align: center">

[GitHub](https://github.com/ruancomelli/gitree)

</div>

## The layout

```text
my-project/              ← wrapper directory
├── .bare/               ← shared git database
├── .git                 ← pointer file ("gitdir: ./.bare")
├── .shared/             ← gitignored files symlinked into each worktree
│   └── .env
├── main/                ← worktree: main branch
│   ├── .env -> ../.shared/.env
│   └── src/
└── feature/my-feature/  ← worktree: feature/my-feature branch
    ├── .env -> ../.shared/.env
    └── src/
```

Each worktree has an isolated working directory and build artifacts, while git history, stashes, and remotes stay shared through `.bare/`.

## Highlights

- **Lifecycle & migration** — Start fresh with `gitree init <url>` or convert an existing clone in place with `gitree migrate` (backed by strict pre-flight safety checks).
- **`.shared/` symlink automation** — Automatically symlinks shared gitignored files (like `.env` or local editor configs) into every new worktree while refusing to clobber tracked paths.
- **Multi-worktree & fork housekeeping** — Keep branches updated and tidy with `pull` (including `--all` and `--autostash`), one-shot post-merge `sync`, `clean`, `foreach --parallel`, `status`, and `doctor`.
- **Shell integration & completions** — `gitree env` wires up `gtr` and `gtrsw` so switching worktrees runs a native `cd`, alongside branch-aware completions for Bash, Zsh, Fish, Elvish, and PowerShell.

## Quick start

```bash
# Install from source
cargo install --path . --locked

# Enable shell integration (bash / zsh)
eval "$(gitree env bash)"

# Initialize a repository and switch between worktrees
gitree init https://github.com/my-org/my-project.git
cd my-project
gitree add main
gtrsw main
```
