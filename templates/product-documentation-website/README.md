# Product Documentation Website

> A guides-first three-column SDK documentation site with synced code tabs, version switching, and live try-it requests.

<a href="https://vibefather.ai/templates/product-documentation-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/product-documentation-website/dc2b03ec-8ba9-4d8a-a91c-9dd47c63000d/webp.f77d10a7e0.webp" width="100%" alt="Product Documentation Website — Three-Column Developer SDK Documentation Site built by GPT-6.2 Sol and Gemini 4 Neon"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/product-documentation-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Product Documentation Website is a guides-first technical documentation template built for developer SDKs, APIs, and software platforms. It implements the classic three-column reading experience: a collapsible left navigation rail with active section tracking, a focused central documentation column, and a right-hand 'On this page' table of contents that highlights the active heading as you scroll. Content lives in 18+ local Markdown files organized into logical guide groups, making it effortless for teams to add or edit pages without touching React components. Key developer ergonomics work out of the box: a v2 / v3 version switcher that genuinely swaps prose, endpoints, and parameter tables; synchronized JavaScript, Python, and cURL code tabs across the entire page with one-click copy buttons; styled callouts (note, tip, warning, danger); numbered step lists; structured parameter tables; and an interactive 'Try it' request runner that returns realistic mocked JSON payloads. A Cmd+K search palette indexes every document heading with full keyboard navigation, while prev/next links, an edit-this-page link, local 'Was this page helpful?' feedback, a versioned changelog, and a helpful 404 route complete the shell. Styled in crisp paper white, graphite (#1C1E26), ultraviolet (#6C4CFF), and lime code highlights (#C3F53C) with a dark mode toggle, the site adapts smoothly to mobile drawers and swap-ready variables for any SDK brand.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) |
| Site type | [Docs](../../types/docs.md) |
| Style | [Minimal](../../styles/minimal.md), [Editorial](../../styles/editorial.md), [Dark](../../styles/dark.md) |
| Effects | Micro-interactions, Page Transitions |
| Stack | Vite 6 + React 18 + TypeScript + Tailwind CSS 4 + lucide-react |
| Pages | 4 |
| Built with | <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="13" height="13" alt=""></picture> [GPT-6.2 Sol](../../models/gpt-6-2-sol.md) in Codex, <img src="https://vibefather.ai/icons/tools/gemini.svg" width="13" height="13" alt=""> [Gemini 4 Neon](../../models/gemini-4-neon.md) in Antigravity |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/product-documentation-website?case=dc2b03ec-8ba9-4d8a-a91c-9dd47c63000d&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/product-documentation-website/dc2b03ec-8ba9-4d8a-a91c-9dd47c63000d/shot_desktop.62b7650244.webp" width="100%" alt="Product Documentation Website — Background job queue SDK, built by GPT-6.2 Sol in Codex"></a><br>
<b>Background job queue SDK</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="12" height="12" alt=""></picture>&nbsp;GPT-6.2 Sol in Codex · <a href="https://vibefather.ai/templates/product-documentation-website?case=dc2b03ec-8ba9-4d8a-a91c-9dd47c63000d&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/product-documentation-website?case=c905f12a-8b26-4ab4-9b9b-f1dffbbb1f0d&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/product-documentation-website/c905f12a-8b26-4ab4-9b9b-f1dffbbb1f0d/shot_desktop.23d76a594f.webp" width="100%" alt="Product Documentation Website — Event routing SDK docs, built by Gemini 4 Neon in Antigravity"></a><br>
<b>Event routing SDK docs</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/gemini.svg" width="12" height="12" alt="">&nbsp;Gemini 4 Neon in Antigravity · <a href="https://vibefather.ai/templates/product-documentation-website?case=c905f12a-8b26-4ab4-9b9b-f1dffbbb1f0d&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | SDK Brand Name | RelayMesh |
| `[PKG_NAME]` | Package Slug | relaymesh |
| `[API_BASE]` | Mock API Base URL | https://api.relaymesh.dev |
| `[TAGLINE]` | SDK One-Line Summary | Low-latency event routing, signed webhooks, and fan-out delivery for modern services. |

## How to use it

1. Copy [prompt.md](prompt.md), or run `npx vibefather add product-documentation-website` in your project.
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A startup shipping its first public SDK: set BRAND and PKG_NAME, replace the RelayMesh guides with your install, auth and first-request pages, and point API_BASE at your real endpoint.
- A developer-experience team documenting a webhook product: keep the Core Concepts group, rewrite Event Routing and Signed Webhooks around your payloads, and use the Try it panel for sample deliveries.
- A technical writer launching an API reference: trim the sidebar to API Reference and Operations, then fill the parameter tables and error code callouts with your own endpoints and status codes.
- An open-source maintainer moving off a wiki: write each guide as Markdown in the existing groups, keep the changelog timeline for releases, and link the edit-this-page button to your repository.

## FAQ

### Is there a free technical documentation website template I can build with AI?
Yes. The Product Documentation Website template on VibeFather is free: its prompt and DESIGN.md are published for personal, non-commercial use under CC BY-NC 4.0, and you can build the site with any AI coding agent. Commercial and client work needs Pro, which also unlocks the full prompt and the demo source code. You can add it with npx vibefather add product-documentation-website.

### How do I add my own API guides and pages to the Product Documentation Website template?
The Product Documentation Website template stores its content in 18+ local Markdown files grouped into Getting Started, Core Concepts, SDK Guides, API Reference and Operations. Add or edit a Markdown file, give it front matter, and the sidebar, the Cmd+K heading search and the prev/next links pick it up. Callouts, numbered steps, parameter tables and synced code tabs are written in the Markdown, so you rarely touch components.

### What do I change first to make the Product Documentation Website fit my SDK?
Set the four variables first: BRAND for the product name, PKG_NAME for the lowercase package and CLI slug, API_BASE for the endpoint shown in cURL and the Try it panel, and TAGLINE for the one-line summary in the hero strip. Then rewrite the seeded guide copy, which is written for the default RelayMesh SDK, so every headline, example payload and endpoint path matches your own API.

### Can the Product Documentation Website template show two API versions and switch between them?
Yes. The Product Documentation Website template has a version switcher in the top bar with v3 (Latest) and v2 (Legacy). Switching genuinely changes page prose, code examples, endpoint paths and parameter tables, and shows an amber notice on v2 pages. The chosen version is remembered between visits, so a reader returning to the docs lands on the version they last used.

### Are the code examples and Try it request panel in the Product Documentation Website template real?
The code examples are real readable snippets in JavaScript, Python and cURL, and clicking a language tab switches every multi-language block on the page at once, with one-click copy buttons. The Try it panel is a front-end mock: you edit fields like topic, region and idempotencyKey, send a request, and get a realistic mocked JSON response with an HTTP 202 badge and a simulated latency readout. No backend is involved.

### How do I build a product documentation website template with AI?
Copy the prompt from this page or run npx vibefather add product-documentation-website, replace [BRAND], [PKG_NAME], [API_BASE] and [TAGLINE] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the Product Documentation Website template demo?
The Background job queue SDK case was built by GPT-6.2 Sol in Codex; the Event routing SDK docs case was built by Gemini 4 Neon in Antigravity. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the Product Documentation Website template use?
Product Documentation Website is a 4-page website template tailored for teaching & explaining and product launches, built with React and Tailwind CSS and micro-interactions and page transitions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the Product Documentation Website template for a client or a business?
The Product Documentation Website template prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the Product Documentation Website template work on mobile?
Yes. Every Product Documentation Website build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) · [Product Documentation Website on VibeFather](https://vibefather.ai/templates/product-documentation-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
