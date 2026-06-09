# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

MoneyMate is a single-file personal finance dashboard (`index.html`) with no build system, no dependencies, and no package manager. All HTML, CSS, and JavaScript live inline in one file.

## Running the app

Open `index.html` directly in a browser — no server required. All external data is fetched client-side.

## Architecture

The entire application is `index.html`. JavaScript is organized into distinct sections separated by banner comments:

| Section | Function(s) | External API |
|---|---|---|
| Fear & Greed Index | `loadFearGreed()` | `api.alternative.me/fng` (free, no auth) |
| US Market Indices | `loadAllIndices()` | Yahoo Finance via `corsproxy.io` |
| Crypto Prices | `loadCrypto()` | CoinGecko public API (rate-limited) |
| Stock Search | `searchStock()`, `quickSearch()` | Yahoo Finance via `corsproxy.io` |
| AI Insights | `getAIInsight()`, `quickAsk()` | Anthropic Claude API (direct browser call) |
| Financial News | `loadNews()` | Yahoo Finance RSS via `rss2json.com` |
| Refresh All | `refreshAll()` | Orchestrates all of the above in parallel |

## Key design notes

**CORS proxy**: Yahoo Finance blocks direct browser requests. All Yahoo Finance calls go through `https://api.allorigins.win/raw?url=<encoded-url>`. If stock or index data breaks, this proxy is the first thing to check.

**AI API call**: `getAIInsight()` calls `https://api.anthropic.com/v1/messages` directly from the browser. This requires the Anthropic API key to be available client-side — there is currently no backend proxy for this. The model used is `claude-sonnet-4-20250514`.

**Parallel loading**: `refreshAll()` uses `Promise.all()` to fire all data fetches simultaneously. Each section handles its own errors independently so one failing API doesn't block others.

**Skeleton loading**: Crypto and indices sections render CSS skeleton placeholders (`.skeleton` class with shimmer animation) before data arrives.

**Theming**: All colors are CSS custom properties on `:root`. The palette uses a dark navy theme (`--dark`, `--dark-2`, `--dark-3`, `--card`, `--card-2`) with `--primary: #6c63ff`.

## Add Unit Tests
- Whenever you make any code changes, run unit tests and make sure it passes.