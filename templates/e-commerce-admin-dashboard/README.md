# E-commerce Admin Dashboard

> Clean store-admin app: KPI cards, a hand-rolled revenue chart, orders table with filters, product editor and inventory alerts.

<a href="https://vibefather.ai/templates/e-commerce-admin-dashboard?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/e-commerce-admin-dashboard/d3aabe35-2a58-4f81-b9a3-f1740abf3e05/webp.9bb522d5db.webp" width="100%" alt="E-commerce Admin Dashboard — Store Admin Dashboard with Charts built by DeepSeek V4.1 Flash and GLM-5.3"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/e-commerce-admin-dashboard?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文译文](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md)

A single-page admin app for one small online store: a collapsible sidebar over four views — Overview (four KPI cards with deltas, a 30-day revenue area chart drawn as inline SVG, a top-products bar list, recent orders); Orders (a dense table with status chips, text search and status filter tabs, clicking a row opens a detail drawer with line items and a timeline); Products (a list plus an editor form with live validation and an auto-generated monogram tile, saved to localStorage); and Inventory (low-stock alert rows with quick-restock steppers and toast confirmations). Data is invented, seeded once into localStorage, and a topbar button resets the demo data with a confirmation toast. The default store sells invented gear, but the structure suits any small store's back office. The look is clean operations: cool gray ground, white panels, one indigo accent, charts hand-rolled so the craft is visible. No chart or table libraries; no network.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) |
| Site type | [Dashboard](../../types/dashboard.md), [E-commerce](../../types/ecommerce.md), [App](../../types/app.md) |
| Style | [Swiss](../../styles/swiss.md), [Minimal](../../styles/minimal.md) |
| Effects | Micro-interactions |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + motion + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/deepseek.svg" width="13" height="13" alt=""> [DeepSeek V4.1 Flash](../../models/deepseek-v4-1-flash.md) in DeepSeek Harness, <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/zcode.svg"><img src="https://vibefather.ai/icons/tools/zcode.svg" width="13" height="13" alt=""></picture> [GLM-5.3](../../models/glm-5-3.md) in ZCode |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/e-commerce-admin-dashboard?case=d3aabe35-2a58-4f81-b9a3-f1740abf3e05&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/e-commerce-admin-dashboard/d3aabe35-2a58-4f81-b9a3-f1740abf3e05/shot_desktop.d9c4680a73.webp" width="100%" alt="E-commerce Admin Dashboard — Candle studio admin, built by DeepSeek V4.1 Flash in DeepSeek Harness"></a><br>
<b>Candle studio admin</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/deepseek.svg" width="12" height="12" alt="">&nbsp;DeepSeek V4.1 Flash in DeepSeek Harness · <a href="https://vibefather.ai/templates/e-commerce-admin-dashboard?case=d3aabe35-2a58-4f81-b9a3-f1740abf3e05&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/e-commerce-admin-dashboard?case=2a1587a3-b06e-4164-b9d5-345d50489060&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/e-commerce-admin-dashboard/2a1587a3-b06e-4164-b9d5-345d50489060/shot_desktop.e4f02c7c20.webp" width="100%" alt="E-commerce Admin Dashboard — Outdoor gear store admin, built by GLM-5.3 in ZCode"></a><br>
<b>Outdoor gear store admin</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/zcode.svg"><img src="https://vibefather.ai/icons/tools/zcode.svg" width="12" height="12" alt=""></picture>&nbsp;GLM-5.3 in ZCode · <a href="https://vibefather.ai/templates/e-commerce-admin-dashboard?case=2a1587a3-b06e-4164-b9d5-345d50489060&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[SHOP]` | Store name | Trailhead Supply |
| `[NICHE]` | What it sells | outdoor gear and trail kit |

## How to use it

1. Copy [prompt.md](prompt.md), or run `npx vibefather add e-commerce-admin-dashboard` in your project.
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A candle studio owner: set SHOP to your studio name and NICHE to candles, then rewrite the seeded products, SKUs and order items to match your catalog.
- A coffee roastery: keep the four views but rename top products to best-selling beans and adjust the revenue chart labels to your sales week.
- A small bike shop: use the Inventory view as your parts shelf, setting low-stock thresholds and restock steppers to match your reorder points.
- A freelance developer showing work: keep the invented data and present the dashboard as a portfolio piece, pointing the reset button at a fresh demo dataset.

## FAQ

### What comes included in the E-commerce Admin Dashboard template?
The E-commerce Admin Dashboard template is a single-page admin app with four sidebar views: Overview with four KPI cards, a 30-day revenue area chart and top products, Orders with a filterable table and detail drawer, Products with a list and editor form, and Inventory with low-stock alerts and restock steppers. Data is invented sample content seeded into localStorage, and a reset button restores it.

### How do I change the store name and product catalog in the admin dashboard?
Set the SHOP variable to your store name and the NICHE variable to what you sell. The E-commerce Admin Dashboard template uses SHOP in the wordmark, page title, footer and email address, and NICHE rewrites product names, SKUs, overview copy and order items. The sample data is seeded from those values, so reset the demo data after changing them to see your catalog.

### Is there a free e-commerce admin dashboard template I can build with AI?
Yes. The E-commerce Admin Dashboard template is free, and its prompt is free for personal, non-commercial use under CC BY-NC 4.0. Commercial and client work needs Pro, which also includes the source code of the demos. The page lists the full brief, stack and variables publicly, and the prompt is available to Pro members.

### How do I add a new product or restock inventory in the dashboard?
In the Products view, the New product button opens a blank editor with a generated SKU; fill in name, price, stock and status, and Save writes the product to localStorage with a toast confirmation. In the Inventory view, low-stock rows have quick-restock steppers that raise stock and show a toast. The E-commerce Admin Dashboard template keeps all edits in the browser.

### Can I use the E-commerce Admin Dashboard template for a real store's back office?
The E-commerce Admin Dashboard template is a front-end demo with invented data stored in localStorage, so it does not connect to a real store, database or payment system. It suits showing a back-office layout, prototyping an internal tool or learning the structure. For real orders and stock you would need to replace the seeded data with your own backend, which is outside what the template provides.

### How do I build an e-commerce admin dashboard with AI?
Copy the prompt from this page or run npx vibefather add e-commerce-admin-dashboard, replace [SHOP] and [NICHE] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the E-commerce Admin Dashboard demo?
The Candle studio admin case was built by DeepSeek V4.1 Flash in DeepSeek Harness; the Outdoor gear store admin case was built by GLM-5.3 in ZCode. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the E-commerce Admin Dashboard template use?
E-commerce Admin Dashboard is a single-page site built with React, Tailwind CSS and Motion, with micro-interactions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the E-commerce Admin Dashboard template for a client or a business?
The E-commerce Admin Dashboard prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the E-commerce Admin Dashboard template work on mobile?
Yes. Every E-commerce Admin Dashboard build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) · [E-commerce Admin Dashboard on VibeFather](https://vibefather.ai/templates/e-commerce-admin-dashboard?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
