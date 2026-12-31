# Craft Cocktail Bar Tab Mini-App <sup>PRO</sup>

> Interactive flavor compass, custom SVG glassware, table drink queue, and shared tab splitting.

<a href="https://vibefather.ai/templates/craft-cocktail-bar-tab-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/craft-cocktail-bar-tab-mini-app/999dc7d7-365c-4fa9-bf8c-1eb02085786a/webp.89080041c4.webp" width="100%" alt="Craft Cocktail Bar Tab Mini-App — Dark Luxury Cocktail Bar Ordering Mini-App built by GPT-6.3 Astra"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/craft-cocktail-bar-tab-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Craft Cocktail Bar Tab Mini-App is a responsive dark luxury web application built for speakeasies, hotel cocktail lounges, and tasting rooms that want table-side ordering without paper menus or fake phone frames. Across phones, tablets, and wide desktop screens, the layout adapts natively: compact viewports use a frosted bottom tab bar and slide-up bartender customization sheets, while larger screens open into an apothecary left navigation rail beside a multi-column workspace and persistent live table tab drawer. The default setup presents Nocturne Apothecary, a fictional cellar cocktail bar styled in deep obsidian, charred oak, smoked copper amber, absinthe emerald, and crimson bitters, paired with self-hosted serif, geometric sans, and tabular monospace typography. Its centerpiece is an interactive 2D Spirit by Flavor compass plotting every bespoke drink across Smoky, Spirit-Forward, Citrus, and Botanical poles; dragging or clicking the luminous copper reticle recalculates flavor match percentages in real time and re-ranks recommended pours. Each cocktail card renders an original multi-layered inline SVG glass silhouette with liquid color gradients, crystal ice geometry, garnishes, and four-axis tasting note bars that respond immediately when guests request hand-carved ice spheres, smoked cedar cloches, or zero-proof botanical swaps. Guests fire rounds into a live bar preparation queue, track drinks from mixing to table delivery, and settle the shared check via itemized per-seat assignment, equal split, or custom percentages with an instant perforated digital receipt persisted in browser localStorage. Every cocktail, flavor coordinate, glassware preset, modifier, and guest roster lives in one structured src/content.ts module for effortless customization.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../categories/saas-ai-apps.md) |
| Site type | [Mobile App](../../types/mobile-app.md) |
| Style | [Dark](../../styles/dark.md), [Luxury](../../styles/luxury.md), [Cinematic](../../styles/cinematic.md) |
| Effects | Micro-interactions, Page Transitions, Tactile Sound |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 4 |
| Built with | <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="13" height="13" alt=""></picture> [GPT-6.3 Astra](../../models/gpt-6-3-astra.md) in Codex |
| Access | Pro — brief, stack and variables are public; [full prompt & source with VibeFather Pro](https://vibefather.ai/templates/craft-cocktail-bar-tab-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/craft-cocktail-bar-tab-mini-app?case=999dc7d7-365c-4fa9-bf8c-1eb02085786a&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/craft-cocktail-bar-tab-mini-app/999dc7d7-365c-4fa9-bf8c-1eb02085786a/shot_desktop.033e117b6e.webp" width="100%" alt="Craft Cocktail Bar Tab Mini-App — Speakeasy craft cocktail bar, built by GPT-6.3 Astra in Codex"></a><br>
<b>Speakeasy craft cocktail bar</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="12" height="12" alt=""></picture>&nbsp;GPT-6.3 Astra in Codex · <a href="https://vibefather.ai/templates/craft-cocktail-bar-tab-mini-app?case=999dc7d7-365c-4fa9-bf8c-1eb02085786a&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Cocktail bar brand name | Nocturne Apothecary |
| `[CITY]` | Neighborhood & city | Lower East Side, New York |
| `[TABLE_LABEL]` | Active seated table label | Booth 04 · Velvet Corner |
| `[TAGLINE]` | Editorial bar tagline | Bespoke spirit alchemy, live flavor compass & effortless shared table tabs |
| `[ADDRESS]` | Bar cellar address | 118 Orchard Cellar, Side Door B |

## How to use it

1. Get the full prompt on the [template page](https://vibefather.ai/templates/craft-cocktail-bar-tab-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) (VibeFather Pro), or read the public part in [prompt.md](prompt.md).
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A hotel cocktail lounge: set the brand and city to your venue, rename the table label per suite, and link the shared tab receipt to your front desk billing.
- A zero-proof bar or botanical tasting room: keep the compass and tasting notes, replace the spirits list with elixirs, and make the zero-proof swap the default modifier.
- A private event or wedding bar: change the table label to the party name, seed the guest roster with your seats, and use the equal split for a hosted round.
- A hospitality founder testing a table-ordering concept: swap the seeded cocktails for your menu, wire the bar queue to your kitchen display, and keep the compass as the discovery hook.

## FAQ

### How does the flavor compass recommend cocktails on the Craft Cocktail Bar Tab Mini-App?
The Craft Cocktail Bar Tab Mini-App plots every bespoke drink on a two-dimensional Spirit by Flavor compass with Smoky, Botanical, Citrus and Spirit-Forward poles. A guest drags or clicks the copper reticle, and the app recalculates flavor match percentages in real time and re-ranks the recommended pours. Each drink carries its own compass coordinates, glassware type, liquid gradient colors, garnish and four-axis tasting scores in the single content file, so you can add house cocktails by giving them coordinates.

### Can guests split a shared bar tab between people on the Craft Cocktail Bar Tab Mini-App?
Yes. The Craft Cocktail Bar Tab Mini-App settles a shared check with itemized per-seat assignment, an equal split, or custom percentages, then produces an instant perforated digital receipt. The table state, split mode, tip rate and paid seat IDs persist in browser localStorage, so a guest can refresh or reopen the page and keep their place. A print stylesheet turns the receipt into a crisp monochrome itemized bar check for printing or saving.

### What do I need to change to rebrand the Craft Cocktail Bar Tab Mini-App for my own cocktail bar?
The Craft Cocktail Bar Tab Mini-App keeps every brand value, cocktail, flavor coordinate, glassware preset, modifier and guest roster in one structured content file. Change the brand name, city, table label, tagline and address, then rewrite the copy that references the default Nocturne Apothecary bar. The layout, apothecary color tokens, serif and geometric sans typography, and motion stay as described, so the rebrand is a content edit rather than a redesign.

### Does the Craft Cocktail Bar Tab Mini-App need a backend or database to take orders?
The Craft Cocktail Bar Tab Mini-App builds to static files with no backend, server code or external APIs. Table activity, fired rounds, the live bar preparation queue, service requests and the settled check are stored in browser localStorage with safe fallback hydration, so the demo always loads with pre-populated table activity. For a real venue you would connect the queue and receipt to your own ordering system, but the template itself runs as a static site.

### What is included in the Craft Cocktail Bar Tab Mini-App template and its live demo?
The Craft Cocktail Bar Tab Mini-App covers four pages: a flavor compass, a drink menu, a live bar preparation queue and a shared tab ledger. It ships with ten bespoke cocktails, three zero-proof botanical elixirs, four late-night bar bites, tasting flights and bartender modifiers such as hand-carved ice spheres, smoked cedar cloches and zero-proof swaps. The live demo was built by GPT-6.3 Astra in Codex, and the full prompt and source code come with Pro.

### How do I build a craft cocktail bar tab Mini-App template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add craft-cocktail-bar-tab-mini-app, replace [BRAND], [CITY], [TABLE_LABEL] and [TAGLINE] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the Craft Cocktail Bar Tab Mini-App template demo?
The Speakeasy craft cocktail bar case was built by GPT-6.3 Astra in Codex. Each build used the published prompt with nothing added.

### What tech stack and pages does the Craft Cocktail Bar Tab Mini-App template use?
Craft Cocktail Bar Tab Mini-App is a 4-page website template tailored for selling online and bookings & reservations, built with React and Tailwind CSS and micro-interactions, page transitions and tactile sound. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the Craft Cocktail Bar Tab Mini-App template free to use?
Craft Cocktail Bar Tab Mini-App is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the Craft Cocktail Bar Tab Mini-App template work on mobile?
Yes. Every Craft Cocktail Bar Tab Mini-App build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All assets](../../README.md) · [More SaaS, AI & App Sites](../../categories/saas-ai-apps.md) · [Craft Cocktail Bar Tab Mini-App on VibeFather](https://vibefather.ai/templates/craft-cocktail-bar-tab-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
