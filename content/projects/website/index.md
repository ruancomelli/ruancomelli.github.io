+++
title = "ruancomelli.com"
description = "Bilingual personal website and blog built with Zola and deployed on GitHub Pages"
weight = 5

[taxonomies]
tags = ["Zola", "Sass", "GitHub Pages", "Open Source"]

[extra]
local_image = "images/profile-hero.jpg"
+++

My personal website, blog, and project portfolio — the very site you are browsing right now. Built with [Zola](https://www.getzola.org/) on top of the [tabi](https://welpo.github.io/tabi/) theme and automatically deployed to GitHub Pages.

<div style="text-align: center">

[GitHub](https://github.com/ruancomelli/ruancomelli.github.io) • [Live Site](https://www.ruancomelli.com)

</div>

## Highlights

- **Bilingual by design (EN / PT)** — Every page, post, and project has paired English and Portuguese versions, plus a custom floating language switcher that preserves the current route.
- **Structured content sections** — Long-form [Blog](/blog/) posts, short [Bits](/bits/), filterable [Projects](/projects/) cards, a [`/now`](/now/) page with custom templates and a live Spotify card, and a bilingual [Résumé](/about/resume/).
- **Developer-friendly features** — Light and dark themes, Elasticlunr full-text search, KaTeX math and Mermaid diagrams, RSS/Atom feeds, and [Giscus](https://giscus.app/) comments backed by GitHub Discussions.
- **Reproducible builds & CI/CD** — Pinned Zola toolchain managed with [mise](https://mise.jdx.dev/) and automated GitHub Actions deployment to GitHub Pages on every push to `main`.

## Local development

```bash
# Clone the repository with theme submodule
git clone --recurse-submodules https://github.com/ruancomelli/ruancomelli.github.io.git
cd ruancomelli.github.io

# Serve locally with live reload
mise run serve
```
