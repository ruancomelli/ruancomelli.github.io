+++
title = "Spotify Now Playing"
description = "Serviço auto-hospedado em Go na Vercel que renderiza o que estou ouvindo no Spotify em um cartão SVG"
path = "/pt/spotify-now-playing"
weight = 3

[taxonomies]
tags = ["Go", "Vercel", "Spotify", "SVG", "Open Source"]

[extra]
remote_image = "https://spotify-now-playing-theta-seven.vercel.app/api/now-playing?theme=light"
remote_image_dark = "https://spotify-now-playing-theta-seven.vercel.app/api/now-playing?theme=dark"
+++

Um serviço auto-hospedado em Go, sem dependências externas e hospedado na Vercel, que renderiza o que estou ouvindo agora (ou a última faixa tocada) no Spotify como um cartão SVG incorporável.

<div style="text-align: center">

[GitHub](https://github.com/ruancomelli/spotify-now-playing) • [Endpoint ao vivo](https://spotify-now-playing-theta-seven.vercel.app/api/now-playing?theme=dark)

</div>

<p style="text-align: center; margin: 1.5rem 0;">
<a href="https://spotify-now-playing-theta-seven.vercel.app/api/now-playing?redirect=true" target="_blank" rel="noopener noreferrer" style="display: inline-block; background: none;">
{{< dual_theme_image light_src="https://spotify-now-playing-theta-seven.vercel.app/api/now-playing?theme=light" dark_src="https://spotify-now-playing-theta-seven.vercel.app/api/now-playing?theme=dark" alt="Spotify Now Playing" />}}
</a>
</p>

## Por que auto-hospedar?

Antes eu usava um badge hospedado por terceiros no meu [perfil do GitHub](https://github.com/ruancomelli), mas serviços multiusuário eventualmente sofrem com limites de cota, instabilidade ou manutenção de banco de dados. Como este serviço atende apenas uma conta do Spotify, ele dispensa **banco de dados** e **dependências externas** — apenas um pequeno binário Go e três variáveis de ambiente criptografadas na Vercel.

## Como funciona

1. **Renovação e cache do token** — Troca um `SPOTIFY_REFRESH_TOKEN` gerado uma única vez por um token de acesso e o mantém em cache na memória entre requisições quentes.
2. **Faixa atual com fallback** — Consulta o endpoint `currently-playing` da API do Spotify e recorre a `recently-played` quando nada está tocando.
3. **SVG autossuficiente** — Baixa a capa do álbum e a incorpora em base64 para que o proxy `camo` do GitHub renderize a imagem sem bloqueios, faz escape XML dos metadados e retorna um SVG em tema claro ou escuro (`?theme=light` / `?theme=dark`) com barras animadas enquanto a música toca.
4. **Redirecionamento ao clicar** — Chamar `?redirect=true` retorna um `302` direto para a faixa atual ou mais recente em `open.spotify.com`.

## Incorporar em um README do GitHub

```html
<a href="https://spotify-now-playing-theta-seven.vercel.app/api/now-playing?redirect=true">
<picture>
<source srcset="https://spotify-now-playing-theta-seven.vercel.app/api/now-playing?theme=dark" media="(prefers-color-scheme: dark)" />
<source srcset="https://spotify-now-playing-theta-seven.vercel.app/api/now-playing?theme=light" media="(prefers-color-scheme: light), (prefers-color-scheme: no-preference)" />
<img src="https://spotify-now-playing-theta-seven.vercel.app/api/now-playing?theme=light" alt="Spotify Now Playing" />
</picture>
</a>
```
