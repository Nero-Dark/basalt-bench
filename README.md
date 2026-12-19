# Basalt Bench

Anonymous benchmark scores for models running on the [Basalt](https://github.com/jesdga95/basalt) engine, submitted through [Basalt Hub](https://github.com/Nero-Dark/basalt-hub).

## How it works

1. Run the built-in benchmark in Basalt Hub (Server tab).
2. Click **Share to leaderboard** (opt-in, off by default) — the app opens a prefilled issue in this repository; you review and submit it from your browser.
3. Basalt Hub aggregates the issues into the in-app leaderboard through the public GitHub API.

No accounts, no tracking, no personal data.

## Issue format (the data contract)

The issue **title** is for humans only (`Benchmark: <model> — <tok/s> tok/s`). The **body** must contain one `Key: value` line per field. Keys are matched case-insensitively, the first `:` separates key from value, and unknown lines are ignored — feel free to add context around the block.

| Key | Required | Format |
|---|---|---|
| `Model` | yes | model name, e.g. `Qwen4-35B-A3B` |
| `GPU` | no | GPU name as reported by the engine |
| `Engine` | no | Basalt engine version the score was measured on, e.g. `0.9.0` |
| `Tokens per second` | yes | decimal, e.g. `42.7` |
| `Time to first token (ms)` | no | integer milliseconds |
| `Hub version` | no | `x.y.z` |
| `Date` | always emitted | `YYYY-MM-DD` (UTC) |
| `Driver` | no | NVIDIA driver version |

Example body:

```
Model: Qwen4-35B-A3B
GPU: NVIDIA GeForce RTX 5090
Engine: 0.9.0
Tokens per second: 42.7
Time to first token (ms): 310
Hub version: 1.0.3
Date: 2026-12-19
```

Issues missing `Model` or `Tokens per second` (or with a non-numeric speed) are skipped by the parser. Exact duplicates (same model, GPU, engine version, speed, date) are collapsed. Sorting: tokens/sec desc → date desc → model asc.

## Privacy

Scores contain only: model name, GPU name, engine version, tokens/sec, time-to-first-token, hub version, and date. Never usernames, file paths, IP addresses, or hostnames.