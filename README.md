# Kickoff Report showcase

Screenshots and a short overview of [kickoffreport.com](https://kickoffreport.com/), a football fixtures, match preview and where-to-watch site I built and run.

Live pages: [Homepage](https://kickoffreport.com/) | [Match preview](https://kickoffreport.com/as-roma-juventus-fc-serie-a-2026-preview/) | [Predicted table](https://kickoffreport.com/premier-league-2026-27-predicted-table/) | [Public prediction record](https://kickoffreport.com/prediction-results/)

## Screenshots

| Page | Desktop | Mobile |
|------|---------|--------|
| Homepage, today's matches | ![](home-desktop.png) | ![](home-mobile.png) |
| Match preview (answer-first layout) | ![](preview-roma-juventus-desktop.png) | ![](preview-roma-juventus-mobile.png) |
| Premier League predicted table | ![](predicted-table-desktop.png) | |
| Public prediction record | ![](prediction-results-desktop.png) | |

## What it is

- Eight European leagues: fixtures, kickoff times, TV and streaming guides per country, match previews, predicted tables and match reports.
- A match model (Elo team strength plus an Elo-adjusted Poisson goal model) produces 1X2, double chance and expected goals for every fixture.
- Every prediction is fixed before kickoff and graded afterwards. The public record page shows 1,253 graded predictions from 13 June to 18 December 2026 across 10 competitions: 52.6% right result vs 44.3% always-home, RPS 0.2074 vs 0.2384 for a blind one-in-three. On the held-out backtest it does not beat bookmakers' closing odds (0.2029 vs 0.1978), and the page says so.
- Dataset on Zenodo: [10.5281/zenodo.25423846](https://doi.org/10.5281/zenodo.25423846). Model code and daily pre-kickoff snapshots: [kickoffreport-model](https://github.com/cristianmanoliu/kickoffreport-model).

## Stack

- Go service: ingests football-data.org fixtures and results into PostgreSQL, builds previews from computed facts (ratings, head-to-head, probabilities), publishes to WordPress over its REST API.
- WordPress (Astra) with Yoast, cookie consent and LiteSpeed cache for the public pages.
- A Hetzner VM runs the ingest worker, the daily prediction snapshot jobs and the scheduled page generation.
- Answer-first preview layout: model verdict in the first lines, then a few short fact blocks; the numbers always come from the model, never from the prose generator.

## Status

The site is live. The search-indexing results are tiny (Google indexed 1 of 226 sitemap URLs in the December 2026 baseline), which is the honest measure of whether the content strategy works.
