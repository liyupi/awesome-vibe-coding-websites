# Algorithmic Portfolio Backtest Lab

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A razor-sharp light-mode Swiss Institutional Algorithmic Portfolio Backtest Lab for [BRAND] (default strategy '[STRATEGY_NAME]' vs '[BENCHMARK]', initial capital '[CAPITAL]'). Designed with archival paper precision (crisp alabaster background, carbon charcoal typography, deep institutional forest emerald for positive alpha, muted vermilion crimson for drawdowns, hairline 1px tables — zero dark neon clutter), it runs a real deterministic pure-TypeScript quantitative simulation across 1,260 trading sessions (5 synthetic market cycles labeled Cycle I–V / Sessions 001–1260, zero calendar dates) over 6 multi-asset series. Users pick from 5 systematic strategies or customize parameters live (Lookback Window, Rebalance Frequency, Target Volatility %, Max Drawdown Stop, Slippage bps, Commission bps, Initial Capital, Asset Weights), immediately watching: (1) Synchronized High-DPI Canvas Equity Curve & Benchmark Overlay with interactive crosshair tooltip, (2) Underwater Drawdown Plot, (3) Cycle × Period Return Heatmap Matrix, (4) Live 500-Path Bootstrap Monte Carlo Stress Fan Chart (P5/P25/P50/P75/P95) + Regime Stress Scenarios (Rate Shock, Stagflation, Liquidity Crash), (5) Institutional KPI Strip (CAGR, Sharpe, Sortino, Max Drawdown, Calmar, Annualized Vol, Win Rate, 95% Daily VaR), and (6) Searchable/Sortable Trade Execution Blotter — plus true offline CSV blotter download, JSON strategy export, and clean `@media print` 1-page Institutional Tear Sheet PDF.

- Audience: Quantitative developers, fintech startups, portfolio managers, systematic traders, and finance educators.
- Goal: Prove how a complex data-intensive financial engineering workbench can look as calm, legible, and authoritative as a Swiss private-bank research monograph while doing real math client-side.
- Tone: Swiss institutional rigor, numerical precision, calm high-contrast editorial typography.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts.
  - Bundle @fontsource/plus-jakarta-sans (400, 500, 600, 700) and @fontsource/jetbrains-mono (400, 500, 600) locally in src/main.tsx.
  - Implement a seeded deterministic multi-asset return generator (src/engine/marketData.ts) producing 1,260 correlated daily sessions across 6 asset classes with realistic volatility clusters and regime shifts (labeled Cycle I–V and Session S001–S1260 — strictly NO calendar dates).
  - Implement a genuine pure-TypeScript backtesting & risk engine (src/engine/backtest.ts) computing daily NAV, benchmark NAV, rebalance trades with exact bps commission/slippage drag, underwater drawdown series, rolling 63-session Sharpe, asset allocation history, CAGR, Sharpe, Sortino, Calmar, Max Drawdown, 95% VaR, Profit Factor, and a seeded 500-path block-bootstrap Monte Carlo forward projection engine.
  - Build crisp high-DPI Canvas2D financial visualizations (Equity Curve + Benchmark + Crosshair Scrub, Underwater Drawdown Chart, Monte Carlo Fan Chart, Asset Weight Stacked Area Chart) plus an interactive Cycle × Period Return Heatmap and sortable/filterable Trade Blotter table.
  - Include true offline exports: Trade Blotter `.csv` download, Strategy Config `.json` download/import, and a crisp `@media print` Institutional Tear Sheet PDF layout, plus localStorage persistence for custom strategy presets.
  - Centralize [BRAND], [STRATEGY_NAME], [BENCHMARK], [CAPITAL], strategy presets, and glossary notes in src/content.ts. Respect prefers-reduced-motion and ensure zero console errors or horizontal overflow at 1440x900 and 390x844.

## Variables
- [BRAND] — Research platform name (default: "Meridian Quant"). Invented quantitative research platform name
- [STRATEGY_NAME] — Default strategy title (default: "Dual Momentum Alpha"). Initial active systematic strategy
- [BENCHMARK] — Comparison benchmark name (default: "60/40 Balanced Index"). Baseline portfolio index label
- [CAPITAL] — Initial capital display (default: "$1,000,000"). Starting simulated portfolio notional
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/algorithmic-portfolio-backtest-lab in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/algorithmic-portfolio-backtest-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/algorithmic-portfolio-backtest-lab · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
