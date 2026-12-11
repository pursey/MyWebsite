---
title: Let the Unity loader decompress the game on static hosting
author: Pursey
date: 2026-12-11
branch: gh-pages
id: l-7a823d76
scope: repo
status: active
src: agent
touches:
  - kuzey-gecidi/index.html
---

## Decided
Keep the Web player and its generated build files together under a dedicated website route. Use Unity's browser decompression fallback so the same static files work without host-specific response headers.

## Tried and ruled out
Serving precompressed WebAssembly and JavaScript with native compression alone would depend on custom Content-Encoding headers. This website publishes a branch directly with GitHub Pages, so the build uses the browser fallback and preserves the loader's relative file paths.

## Watch out
An HTML response alone does not verify the game. Load the public route and confirm the Unity runtime starts and fetches the data, framework, and WebAssembly payloads successfully.

In the code:
The site publishes gh-pages at its root. The entry point is `kuzey-gecidi/index.html`. Keep the whole `kuzey-gecidi/Build/` directory from Unity Web with Gzip and Decompression Fallback enabled.
