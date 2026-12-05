# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

This is a GitHub **profile repository** (`Zeres-Engel/Zeres-Engel`). It has no source code, build system, tests or linter. The only content is `README.md`, which GitHub renders on the profile page, plus `assets/images/` (currently just `.gitkeep`). Work here means editing the README.

## Structure of `README.md`

It is a single file of HTML and Markdown, arranged in sections separated by `---`:

1. Hero banner (capsule-render), typing SVG and badge links
2. "The Lore": bio bullets and GIFs
3. "Character Build": a Rust-style stats block and a skills table (gaming theme)
4. Tech stack: shields.io badges grouped by category
5. "Featured Quests": 2x2 HTML table of real side projects (InsightNote, VoxDynamics, ILLUMINUS, Eco-Design), each with a demo GIF from `assets/images/demo-*.gif`. Those GIFs are compressed copies (about 520-560px wide, 8-10 fps, under 4 MB each) of the originals in each project repo (14-24 MB). Keep new demo GIFs similarly small, because every profile view downloads them.
6. "Trophy Room": Codeforces stats card, dynamic rating badges and the Hall of Fame table
7. Peer-reviewed publications
8. Live metrics: streak card and contribution heatmap
9. Footer

## Conventions to preserve

- **Theme**: Vingroup crimson red. The palette runs from dark `150002` and `5A0005` through `9E000B` and `D91A2A` to `FF3B3F` and `FF334B`. Reuse these hex values for new badges and gradients so the colors stay consistent.
- **Tone**: humorous, gaming and "RPG stats" voice with emoji section headings. Match it when adding content.
- **Third-party image services**: all visuals load from external hosts (capsule-render, readme-typing-svg, shields.io, giphy, codeforces-readme-stats, streak-stats.demolab.com, ghchart.rshah.org). Public Vercel deployments die often: `github-readme-stats`, `github-readme-activity-graph` and `github-profile-trophy` were dead (402/503) in Dec 2026 and were removed, so avoid reintroducing them. Check every URL with `curl -g -sL -o /dev/null -w '%{http_code}'` (`-g` is needed for `[ ]` in the dynamic badges); 403s from codeforces.com and researchgate.net are bot blocks, not dead links. Their URLs carry parameters (colors, text, handles). In the typing SVG, `lines=` is `;`-separated and needs URL-encoding (`+` for a space, `%2C` for a comma, `%26` for `&`).
- **Handles**: GitHub `Zeres-Engel`, Codeforces `ZeresEngel`. Keep these consistent in all stat URLs.
- Git history uses emoji-prefixed or conventional-commit style messages (`feat: ...`).

## Verifying changes

There is nothing to run. Preview by pushing and viewing the GitHub profile, or by opening the README in a Markdown preview. External widgets only render online.
