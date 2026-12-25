+++
title = "gitree"
description = "CLI em Rust para fluxos com git worktree baseada em repositório bare"
weight = 4

[taxonomies]
tags = ["Rust", "Git", "CLI", "Open Source"]

[extra]
local_image = "projects/gitree/gitree-hero.jpeg"
+++

Uma CLI em Rust para fluxos de trabalho com `git worktree` baseada em repositório *bare*, onde cada branch vive em seu próprio diretório irmão sem substituir os comandos tradicionais do `git`.

<div style="text-align: center">

[GitHub](https://github.com/ruancomelli/gitree)

</div>

## A estrutura

```text
my-project/              ← diretório wrapper
├── .bare/               ← banco de dados git compartilhado
├── .git                 ← arquivo ponteiro ("gitdir: ./.bare")
├── .shared/             ← arquivos ignorados pelo git linkados em cada worktree
│   └── .env
├── main/                ← worktree: branch main
│   ├── .env -> ../.shared/.env
│   └── src/
└── feature/my-feature/  ← worktree: branch feature/my-feature
    ├── .env -> ../.shared/.env
    └── src/
```

Cada worktree mantém seu próprio diretório de trabalho e artefatos de build isolados, enquanto histórico, stashes e remotes permanecem compartilhados via `.bare/`.

## Destaques

- **Ciclo de vida e migração** — Comece do zero com `gitree init <url>` ou converta um clone existente com `gitree migrate` (protegido por verificações rigorosas de pré-voo).
- **Symlinks automáticos com `.shared/`** — Cria symlinks automáticos de arquivos ignorados pelo git (como `.env` ou configurações locais) em cada nova worktree, sem sobrescrever arquivos rastreados.
- **Manutenção em múltiplas worktrees e forks** — Mantenha branches atualizadas e limpas com `pull` (incluindo `--all` e `--autostash`), `sync` pós-merge, `clean`, `foreach --parallel`, `status` e `doctor`.
- **Integração com shell e autocompletar** — `gitree env` configura `gtr` e `gtrsw` para alternar worktrees com `cd` nativo, além de completions com nomes de branches para Bash, Zsh, Fish, Elvish e PowerShell.

## Início rápido

```bash
# Instalar a partir do código-fonte
cargo install --path . --locked

# Ativar integração com o shell (bash / zsh)
eval "$(gitree env bash)"

# Inicializar um repositório e alternar entre worktrees
gitree init https://github.com/my-org/my-project.git
cd my-project
gitree add main
gtrsw main
```
