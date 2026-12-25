+++
title = "ruancomelli.com"
description = "Site pessoal e blog bilíngue construído com Zola e publicado no GitHub Pages"
weight = 5

[taxonomies]
tags = ["Zola", "Sass", "GitHub Pages", "Open Source"]

[extra]
local_image = "images/profile-hero.jpg"
+++

Meu site pessoal, blog e portfólio de projetos — o próprio site que você está navegando agora. Construído com [Zola](https://www.getzola.org/) sobre o tema [tabi](https://welpo.github.io/tabi/) e publicado automaticamente no GitHub Pages.

<div style="text-align: center">

[GitHub](https://github.com/ruancomelli/ruancomelli.github.io) • [Site ao vivo](https://www.ruancomelli.com)

</div>

## Destaques

- **Bilíngue por padrão (EN / PT)** — Cada página, post e projeto tem versões pareadas em inglês e português, além de um seletor flutuante de idioma que mantém a rota atual.
- **Seções de conteúdo organizadas** — Posts no [Blog](/pt/blog/), micro-posts em [Bits](/pt/bits/), cartões filtráveis em [Projetos](/pt/projects/), página [`/now`](/pt/now/) com templates customizados e cartão ao vivo do Spotify, e [Currículo](/pt/about/resume/) bilíngue.
- **Recursos para leitura e escrita** — Temas claro e escuro, busca full-text com Elasticlunr, fórmulas com KaTeX e diagramas Mermaid, feeds RSS/Atom e comentários via [Giscus](https://giscus.app/) integrados ao GitHub Discussions.
- **Build reproduzível e CI/CD** — Versão do Zola fixada com [mise](https://mise.jdx.dev/) e deploy automático via GitHub Actions para o GitHub Pages a cada push na `main`.

## Desenvolvimento local

```bash
# Clonar o repositório com o submódulo do tema
git clone --recurse-submodules https://github.com/ruancomelli/ruancomelli.github.io.git
cd ruancomelli.github.io

# Rodar localmente com recarregamento automático
mise run serve
```
