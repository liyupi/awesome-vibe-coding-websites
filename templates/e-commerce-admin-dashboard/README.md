# E-commerce Admin Dashboard

> Clean store-admin app: KPI cards, a hand-rolled revenue chart, orders table with filters, product editor and inventory alerts.

<a href="https://vibefather.ai/templates/e-commerce-admin-dashboard?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/e-commerce-admin-dashboard/50ff67d1-9248-4f08-a292-75605e63dd4a/webp.51855ee54f.webp" width="100%" alt="E-commerce Admin Dashboard — Store Admin Dashboard with Charts built by Gemini 4 Neon, DeepSeek V4.1 Flash and GLM-5.3"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/e-commerce-admin-dashboard?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文译文](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md)

A single-page admin app for one small online store: a collapsible sidebar over four views — Overview (four KPI cards with deltas, a 30-day revenue area chart drawn as inline SVG, a top-products bar list, recent orders); Orders (a dense table with status chips, text search and status filter tabs, clicking a row opens a detail drawer with line items and a timeline); Products (a list plus an editor form with live validation and an auto-generated monogram tile, saved to localStorage); and Inventory (low-stock alert rows with quick-restock steppers and toast confirmations). Data is invented, seeded once into localStorage, and a topbar button resets the demo data with a confirmation toast. The default store sells invented gear, but the structure suits any small store's back office. The look is clean operations: cool gray ground, white panels, one indigo accent, charts hand-rolled so the craft is visible. No chart or table libraries; no network.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) |
| Site type | [E-commerce](../../types/ecommerce.md), [Dashboard](../../types/dashboard.md), [App](../../types/app.md) |
| Style | [Minimal](../../styles/minimal.md), [Swiss](../../styles/swiss.md) |
| Effects | Micro-interactions |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + motion + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/gemini.svg" width="13" height="13" alt=""> [Gemini 4 Neon](../../models/gemini-4-neon.md) in Antigravity, <img src="https://vibefather.ai/icons/tools/deepseek.svg" width="13" height="13" alt=""> [DeepSeek V4.1 Flash](../../models/deepseek-v4-1-flash.md) in DeepSeek Harness, <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/zcode.svg"><img src="https://vibefather.ai/icons/tools/zcode.svg" width="13" height="13" alt=""></picture> [GLM-5.3](../../models/glm-5-3.md) in ZCode |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/e-commerce-admin-dashboard?case=50ff67d1-9248-4f08-a292-75605e63dd4a&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/e-commerce-admin-dashboard/50ff67d1-9248-4f08-a292-75605e63dd4a/shot_desktop.fa5f6f52b0.webp" width="100%" alt="E-commerce Admin Dashboard — Gemini 4 Neon, built by Gemini 4 Neon in Antigravity"></a><br>
<b>Gemini 4 Neon</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/gemini.svg" width="12" height="12" alt="">&nbsp;Gemini 4 Neon in Antigravity · <a href="https://vibefather.ai/templates/e-commerce-admin-dashboard?case=50ff67d1-9248-4f08-a292-75605e63dd4a&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/e-commerce-admin-dashboard?case=d3aabe35-2a58-4f81-b9a3-f1740abf3e05&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/e-commerce-admin-dashboard/d3aabe35-2a58-4f81-b9a3-f1740abf3e05/shot_desktop.d9c4680a73.webp" width="100%" alt="E-commerce Admin Dashboard — Candle studio admin, built by DeepSeek V4.1 Flash in DeepSeek Harness"></a><br>
<b>Candle studio admin</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/deepseek.svg" width="12" height="12" alt="">&nbsp;DeepSeek V4.1 Flash in DeepSeek Harness · <a href="https://vibefather.ai/templates/e-commerce-admin-dashboard?case=d3aabe35-2a58-4f81-b9a3-f1740abf3e05&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
<tr>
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

- A ceramics studio owner: set SHOP to your studio and NICHE to tableware, then rewrite the product roster with your glazes and SKUs and keep the restock steppers for kiln batches.
- A bike shop manager: point SHOP at the shop, swap the top-products list for your best-selling parts and relabel the order timeline steps to match your pickup and fitting flow.
- A coffee roaster running wholesale: set NICHE to roasted beans, rewrite order line items as bag sizes and use the low-stock alerts to track green coffee before a roast day.
- A solo candle maker: set SHOP to your label, trim the product list to a small catalog and edit the KPI labels to match the numbers you check between pours.

## FAQ

### Is there a free e-commerce admin dashboard template I can build with AI?
The E-commerce Admin Dashboard template on VibeFather is free. Its prompt and the DESIGN.md are free for personal, non-commercial use under CC BY-NC 4.0, and the live demos are public. Commercial or client work needs Pro, which also includes the source code of the demos. The template is a single page that runs entirely in the browser with no backend.

### What do the Overview, Orders, Products and Inventory views actually show?
The E-commerce Admin Dashboard template has four sidebar views. Overview holds four KPI cards with deltas, a 30-day revenue area chart drawn as inline SVG, a top-products bar list and recent orders. Orders is a dense table with status chips, text search and filter tabs, and a row opens a detail drawer with line items and a timeline. Products is a list plus an editor form, and Inventory shows low-stock alert rows with restock steppers.

### How do I change the store name and the products in the E-commerce Admin Dashboard?
Set the SHOP variable to your store name, which drives the wordmark, page title, order email and the localStorage key, and set NICHE to one lowercase phrase describing what you sell. Then rewrite the product roster, order roster and overview copy in the content file so names, SKUs and line items fit that catalog. Layout, colors and motion stay as designed.

### Where does the dashboard store its data, and how do I reset it?
The E-commerce Admin Dashboard template keeps invented sample data in the browser's localStorage, seeded once on first run. Edits to products, restocks and order status changes write through to the same key, so they survive a refresh. A reset button in the topbar asks for confirmation, then reseeds the demo data and confirms with a toast. Nothing is sent over a network.

### Can I connect the E-commerce Admin Dashboard to my real store data?
Not as shipped: the E-commerce Admin Dashboard template has no backend, no server code and no external APIs, so all figures are invented sample content. To run it against real orders you would replace the seeded dataset in the content and seed files with your own data source and keep the same shape for products, orders and the revenue series. The views, table, drawer and editor can stay as they are.

### How do I build an e-commerce admin dashboard template with AI?
Copy the prompt from this page or run npx vibefather add e-commerce-admin-dashboard, replace [SHOP] and [NICHE] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the E-commerce Admin Dashboard template demo?
The Gemini 4 Neon case was built by Gemini 4 Neon in Antigravity; the Candle studio admin case was built by DeepSeek V4.1 Flash in DeepSeek Harness; the Outdoor gear store admin case was built by GLM-5.3 in ZCode. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the E-commerce Admin Dashboard template use?
E-commerce Admin Dashboard is a single-page website template tailored for showcasing work and internal tools, built with Tailwind CSS, React and Motion and micro-interactions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the E-commerce Admin Dashboard template for a client or a business?
The E-commerce Admin Dashboard template prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the E-commerce Admin Dashboard template work on mobile?
Yes. Every E-commerce Admin Dashboard build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) · [E-commerce Admin Dashboard on VibeFather](https://vibefather.ai/templates/e-commerce-admin-dashboard?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
