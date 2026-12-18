+++
title = "Spotify Now Playing"
description = "Self-hosted Go service on Vercel rendering my live Spotify track as a dual-theme SVG card"
path = "spotify-now-playing"
weight = 3

[taxonomies]
tags = ["Go", "Vercel", "Spotify", "SVG", "Open Source"]

[extra]
remote_image = "https://spotify-now-playing-theta-seven.vercel.app/api/now-playing?theme=light"
remote_image_dark = "https://spotify-now-playing-theta-seven.vercel.app/api/now-playing?theme=dark"
+++

A self-hosted, zero-dependency Go service deployed on Vercel that renders whatever I'm currently listening to (or most recently played) on Spotify as an embeddable SVG card.

<div style="text-align: center">

[GitHub](https://github.com/ruancomelli/spotify-now-playing) • [Live Endpoint](https://spotify-now-playing-theta-seven.vercel.app/api/now-playing?theme=dark)

</div>

<p style="text-align: center; margin: 1.5rem 0;">
<a href="https://spotify-now-playing-theta-seven.vercel.app/api/now-playing?redirect=true" target="_blank" rel="noopener noreferrer" style="display: inline-block; background: none;">
{{< dual_theme_image light_src="https://spotify-now-playing-theta-seven.vercel.app/api/now-playing?theme=light" dark_src="https://spotify-now-playing-theta-seven.vercel.app/api/now-playing?theme=dark" alt="Spotify Now Playing" />}}
</a>
</p>

## Why self-host?

I used to rely on a third-party hosted badge on my [GitHub profile](https://github.com/ruancomelli), but hosted multi-user widgets eventually run into quota limits, downtime, or database maintenance. Because this only serves a single Spotify account, it needs **no database** and **no third-party dependencies** — just a tiny Go binary and three encrypted environment variables on Vercel.

## How it works

1. **Token refresh & caching** — Exchanges a one-time `SPOTIFY_REFRESH_TOKEN` for an access token and caches it in memory across warm invocations.
2. **Live playback with fallback** — Queries Spotify's `currently-playing` endpoint and falls back to `recently-played` when nothing is playing.
3. **Self-contained SVG** — Fetches the album art, base64-inlines it so GitHub's `camo` image proxy renders it reliably, XML-escapes all metadata, and returns a light or dark SVG (`?theme=light` / `?theme=dark`) with animated equalizer bars when playing.
4. **Click-through redirect** — Calling `?redirect=true` returns a `302` straight to the current or most recent track on `open.spotify.com`.

## Embed in a GitHub README

```html
<a href="https://spotify-now-playing-theta-seven.vercel.app/api/now-playing?redirect=true">
<picture>
<source srcset="https://spotify-now-playing-theta-seven.vercel.app/api/now-playing?theme=dark" media="(prefers-color-scheme: dark)" />
<source srcset="https://spotify-now-playing-theta-seven.vercel.app/api/now-playing?theme=light" media="(prefers-color-scheme: light), (prefers-color-scheme: no-preference)" />
<img src="https://spotify-now-playing-theta-seven.vercel.app/api/now-playing?theme=light" alt="Spotify Now Playing" />
</picture>
</a>
```
