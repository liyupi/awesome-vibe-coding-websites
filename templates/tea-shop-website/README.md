# Tea Shop Website

> Calm tea shop with flavor notes, brewing guides, a working steep timer and sampler sets.

<a href="https://vibefather.ai/templates/tea-shop-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/tea-shop-website/7177c224-de13-48e2-a3de-39a82660d9d4/webp.099d84bd4c.webp" width="100%" alt="Tea Shop Website — Tea Shop with Steep Timer built by DeepSeek V4.1 Flash and GLM-5.3"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/tea-shop-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

This template builds a calm, earthy shop for a loose-leaf tea seller: warm paper textures, muted green and clay tones, quiet serif headings, and photography graded warm throughout — amber liquor, curling steam, leaves on linen. The hero is a tea-pour macro with steam rising over the shop name, setting the unhurried tone the whole page keeps. It fits tea shops, coffee roasters, spice merchants and any small maker selling taste and ritual rather than urgency. Teas are grouped by type with flavor-note chips and filtered live by type and caffeine. Product pages are query-routed — the first tea appears when no query is given — and carry a brewing guide with temperature and leaf amount, plus a working steep timer: a real mm:ss countdown with pause and reset that customers can actually run while their pot draws. Sampler sets appear as calm cards, a subscription tin is explained quietly as sample copy with no payments, and a brewing-basics strip keeps the teaching light. The stack is entirely client-side — React, Tailwind and Motion — with fonts self-hosted through Fontsource and every photograph bundled. Four variables (brand, city, specialty line and subscription price) rewrite the copy from one content file. Reveals are slow and steam-like, the timer breathes quietly while it runs, and prefers-reduced-motion returns a still page. The template also works well beyond tea: swap the variables to a coffee roaster or a spice house and the same calm rhythm carries. Six photographs from one warm-graded shoot ship with the template: pours, leaves and pots, no faces, no readable packaging.

| | |
|---|---|
| Category | [E-commerce & Product Pages](../../README.md#e-commerce--product-pages) |
| Site type | [E-commerce](../../types/ecommerce.md) |
| Style | [Editorial](../../styles/editorial.md), [Minimal](../../styles/minimal.md) |
| Effects | Micro-interactions |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + motion + lucide-react |
| Pages | 2 |
| Built with | <img src="https://vibefather.ai/icons/tools/deepseek.svg" width="13" height="13" alt=""> [DeepSeek V4.1 Flash](../../models/deepseek-v4-1-flash.md) in DeepSeek Harness, <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/zcode.svg"><img src="https://vibefather.ai/icons/tools/zcode.svg" width="13" height="13" alt=""></picture> [GLM-5.3](../../models/glm-5-3.md) in ZCode |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/tea-shop-website?case=7177c224-de13-48e2-a3de-39a82660d9d4&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/tea-shop-website/7177c224-de13-48e2-a3de-39a82660d9d4/shot_desktop.03b2366b26.webp" width="100%" alt="Tea Shop Website — Craft coffee roaster, built by DeepSeek V4.1 Flash in DeepSeek Harness"></a><br>
<b>Craft coffee roaster</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/deepseek.svg" width="12" height="12" alt="">&nbsp;DeepSeek V4.1 Flash in DeepSeek Harness · <a href="https://vibefather.ai/templates/tea-shop-website?case=7177c224-de13-48e2-a3de-39a82660d9d4&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/tea-shop-website?case=36b73c96-be02-4765-9444-89323d6302cd&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/tea-shop-website/36b73c96-be02-4765-9444-89323d6302cd/shot_desktop.62de41ca72.webp" width="100%" alt="Tea Shop Website — Loose-leaf tea shop, built by GLM-5.3 in ZCode"></a><br>
<b>Loose-leaf tea shop</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/zcode.svg"><img src="https://vibefather.ai/icons/tools/zcode.svg" width="12" height="12" alt=""></picture>&nbsp;GLM-5.3 in ZCode · <a href="https://vibefather.ai/templates/tea-shop-website?case=36b73c96-be02-4765-9444-89323d6302cd&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Shop name | Amber & Ash |
| `[CITY]` | City | Burlington, Vermont |
| `[SPECIALTY]` | Specialty line | small-lot oolong and black teas |
| `[SUB_PRICE]` | Subscription price | $19/month |

## How to use it

1. Copy [prompt.md](prompt.md), or run `npx vibefather add tea-shop-website` in your project.
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A craft coffee roaster: set BRAND and CITY to your roastery, rewrite the tea entries as single-origin beans with roast notes, and keep the steep timer for pour-over times.
- A spice merchant: point SPECIALTY at your blends, rename the type filters to heat levels, and swap brewing guides for toasting and grinding notes.
- A tea subscription club: set SUB_PRICE to your monthly tin, rewrite the subscription copy around your shipping rhythm, and link the shelf to your mailing list.
- A gift shop for tea drinkers: turn the sampler set cards into curated gift boxes, adjust the set names and prices, and keep the brewing-basics strip as a teaching insert.

## FAQ

### How does the steep timer on the Tea Shop Website template work?
Each tea page on the Tea Shop Website template carries a working steep timer: a real mm:ss countdown with pause and reset that customers can run while their pot draws. It ends exactly at 00:00, drains a thin clay progress ring, and breathes the digits once per second while running. It makes no sound and sends no notification, and it pauses its tick when the tab is hidden.

### How do I change the shop name, city and subscription price in the tea shop template?
The Tea Shop Website template rewrites its copy from four variables: BRAND, CITY, SPECIALTY and SUB_PRICE. Set BRAND to your shop name, CITY to where you trade, SPECIALTY to your lowercase specialty line such as small-lot oolong and black teas, and SUB_PRICE to your monthly tin price string. All copy lives in one content file, so the variables propagate through the hero, subscription line and footer address.

### Can the Tea Shop Website template be adapted for a coffee roaster or spice merchant?
The Tea Shop Website template works for any small maker selling taste and ritual rather than urgency. One live demo already rebuilds it as a craft coffee roaster. Swap the variables to your roastery or spice house, rewrite the tea entries in the content file as beans or blends with their own flavor notes, brewing temperatures and steep times, and the calm layout and warm photography rhythm carry over.

### What is included with the free Tea Shop Website template?
The Tea Shop Website template is free and ships two pages, six bundled photographs from one warm-graded shoot, a tea grid filtered live by type and caffeine, query-routed product pages with brewing guides, a working steep timer, sampler set cards, subscription sample copy and a brewing-basics strip. The prompt and every DESIGN.md are free for personal, non-commercial use under CC BY-NC 4.0; commercial and client use needs Pro.

### How do customers save teas to their shelf on the Tea Shop Website template?
The Tea Shop Website template gives each visitor a local shelf: a Bookmark button on every tea page adds that tea to a list stored in the browser under a key built from your brand name. The header shows the live count as customers browse, and the shelf needs no account, backend or payment setup, so it works on the static build as shipped.

### How do I build a tea shop website template with AI?
Copy the prompt from this page or run npx vibefather add tea-shop-website, replace [BRAND], [CITY], [SPECIALTY] and [SUB_PRICE] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the Tea Shop Website template demo?
The Craft coffee roaster case was built by DeepSeek V4.1 Flash in DeepSeek Harness; the Loose-leaf tea shop case was built by GLM-5.3 in ZCode. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the Tea Shop Website template use?
Tea Shop Website is a 2-page website template tailored for selling online, built with React, Tailwind CSS and Motion and micro-interactions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the Tea Shop Website template for a client or a business?
The Tea Shop Website template prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the Tea Shop Website template work on mobile?
Yes. Every Tea Shop Website build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More E-commerce & Product Pages](../../README.md#e-commerce--product-pages) · [Tea Shop Website on VibeFather](https://vibefather.ai/templates/tea-shop-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
