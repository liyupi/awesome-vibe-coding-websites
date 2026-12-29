# 3D Luxury Yacht Charter Deck Explorer <sup>PRO</sup>

> Interactive Three.js 3D sailing catamaran deck explorer with live ocean shader, lighting modes & Mediterranean charter configurator.

<a href="https://vibefather.ai/templates/3d-luxury-yacht-charter-deck-explorer?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/3d-luxury-yacht-charter-deck-explorer/c4222404-3cbc-4891-b385-b946f7f5e125/webp.868d688f9e.webp" width="100%" alt="3D Luxury Yacht Charter Deck Explorer — 3D Luxury Catamaran Yacht Charter Site built by Claude Opus 5.6 and GPT-6.3 Astra"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/3d-luxury-yacht-charter-deck-explorer?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

3D Luxury Yacht Charter Deck Explorer is a sunlit frosted-daylight flagship website built for bespoke marine charter houses, naval architects, and luxury voyage ateliers. Above the fold, an original full-bleed Three.js WebGL scene showcases a sculpted twin-hull sailing catamaran floating on a custom GLSL cerulean Mediterranean ocean shader with gentle buoyant pitch and roll. Guests can freely orbit the multi-hull exterior, switch smoothly between Mediterranean Noon and Golden Hour Sunset lighting (activating warm cabin and flybridge strip illumination), furl or unfurl the billowing carbon-battened sails, enable subtle Web Audio ocean breeze acoustics, and click four interactive 3D deck hotspots—Flybridge, Master Suite, Aft Lounge, and Tender Garage—for damped camera fly-to transitions and an animated hydraulic stern swim platform. Below the 3D stage, the site unfolds with calm runway-lookbook editorial pacing: a sculptural naval architecture dossier with an inline vector profile elevation, an interactive three-level SVG architectural deck-plan blueprint linked directly back to the 3D hotspot cameras, a curated 7-night Mediterranean voyage atlas with an animated coastal SVG chart across Balearic, Amalfi, and Cyclades routes, an onboard culinary and crew atelier showcase, and a live weekly charter configurator calculating seasonal base rates, provisioning allowances, and curated add-ons completely client-side with zero external images, models, or backend requests.

| | |
|---|---|
| Category | [E-commerce & Product Pages](../../README.md#e-commerce--product-pages) |
| Site type | [E-commerce](../../types/ecommerce.md), [Landing Page](../../types/landing-page.md) |
| Style | [Editorial](../../styles/editorial.md), [Frosted Daylight Product](../../styles/frosted-daylight.md), [High-Fashion Lookbook](../../styles/runway-lookbook.md) |
| Effects | 3D / WebGL, Micro-interactions, Tactile Sound |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + three + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Claude Code, <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="13" height="13" alt=""></picture> [GPT-6.3 Astra](../../models/gpt-6-3-astra.md) in Codex |
| Access | Pro — brief, stack and variables are public; [full prompt with VibeFather Pro](https://vibefather.ai/templates/3d-luxury-yacht-charter-deck-explorer?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/3d-luxury-yacht-charter-deck-explorer?case=c4222404-3cbc-4891-b385-b946f7f5e125&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/3d-luxury-yacht-charter-deck-explorer/c4222404-3cbc-4891-b385-b946f7f5e125/shot_desktop.9886d8d00f.webp" width="100%" alt="3D Luxury Yacht Charter Deck Explorer — Mediterranean catamaran charter flagship, built by Claude Opus 5.6 in Claude Code"></a><br>
<b>Mediterranean catamaran charter flagship</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Claude Code · <a href="https://vibefather.ai/templates/3d-luxury-yacht-charter-deck-explorer?case=c4222404-3cbc-4891-b385-b946f7f5e125&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/3d-luxury-yacht-charter-deck-explorer?case=3c44e1e4-97d6-42d7-a119-7847a212886d&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/3d-luxury-yacht-charter-deck-explorer/3c44e1e4-97d6-42d7-a119-7847a212886d/shot_desktop.170aff8fa9.webp" width="100%" alt="3D Luxury Yacht Charter Deck Explorer — Adriatic sailing yacht charter atelier, built by GPT-6.3 Astra in Codex"></a><br>
<b>Adriatic sailing yacht charter atelier</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="12" height="12" alt=""></picture>&nbsp;GPT-6.3 Astra in Codex · <a href="https://vibefather.ai/templates/3d-luxury-yacht-charter-deck-explorer?case=3c44e1e4-97d6-42d7-a119-7847a212886d&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Charter house brand name | VelaSol Yachting |
| `[VESSEL_NAME]` | Flagship catamaran model name | VELASOL 78 |
| `[HERO_TAGLINE]` | Editorial hero subtitle | Sculpted twin-hull architecture crafted for unhurried Mediterranean passages. |
| `[HOME_PORT]` | Mediterranean home marina | Port d'Andratx, Balearic Islands |
| `[WEEKLY_BASE_RATE]` | Base weekly charter rate (EUR) | 58000 |

## How to use it

1. Get the full prompt on the [template page](https://vibefather.ai/templates/3d-luxury-yacht-charter-deck-explorer?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) (VibeFather Pro), or read the public part in [prompt.md](prompt.md).
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A single-vessel charter house: set [VESSEL_NAME] and [HOME_PORT] to your catamaran and marina, then rewrite the four hotspot dossiers for your own deck layout.
- A naval architecture studio: keep the vector profile elevation and deck-plan blueprint, swap the voyage atlas for your design portfolio and hull specification sheets.
- A Mediterranean travel atelier: replace the three 7-night itineraries with your own Balearic, Amalfi or Cyclades routes and link the configurator totals to your enquiry form.
- A private marine concierge: set [WEEKLY_BASE_RATE] to your charter fee and rewrite the crew and culinary atelier profiles around the staff you actually place onboard.

## FAQ

### How does the 3D deck explorer work, and what can visitors actually click?
The 3D Luxury Yacht Charter Deck Explorer opens on a full-bleed Three.js scene of a twin-hull sailing catamaran floating on an animated ocean shader. Visitors orbit the exterior, switch between Mediterranean Noon and Golden Hour Sunset lighting, furl or unfurl the sails, and click four deck hotspots — Flybridge, Master Suite, Aft Lounge and Tender Garage — for damped camera fly-tos. Each hotspot links to a matching level of the SVG deck-plan blueprint below.

### Can I use this yacht charter template for a real client or charter business?
The 3D Luxury Yacht Charter Deck Explorer is a Pro template, so commercial and client use is covered by Pro access. Pro members get the full prompt and the demo source code, which is what you need to set [BRAND], [VESSEL_NAME], [HOME_PORT], [HERO_TAGLINE] and [WEEKLY_BASE_RATE] to a real charter house. Free prompts and every DESIGN.md on VibeFather are licensed for personal, non-commercial use only.

### How do I change the weekly charter price and the add-ons in the configurator?
Set [WEEKLY_BASE_RATE] to your integer euro base rate for a 7-night shoulder-season charter; the configurator recalculates seasonal base rates, provisioning allowances and curated add-ons entirely client-side from that figure. The three 7-night Mediterranean itineraries, the deck blueprint room records and the crew and culinary atelier profiles sit alongside it in the template's single content file, so you can rewrite them without touching the layout.

### Does the yacht site load external 3D models or images, and what happens if WebGL is unavailable?
The 3D Luxury Yacht Charter Deck Explorer generates its catamaran, teak decking, trampoline mesh, ocean shader and sky dome procedurally, so there are no external images, model files or backend requests. If a browser cannot create a WebGL context, the template falls back to a static SVG view rather than a blank hero. Ocean breeze audio is synthesized in the browser, muted by default and only starts when a visitor toggles it on.

### Who is this 3D yacht charter template a good fit for, and what should I edit first?
The 3D Luxury Yacht Charter Deck Explorer suits bespoke charter houses, private marine concierges, luxury voyage ateliers and naval design studios presenting one flagship multi-hull vessel. Start with [VESSEL_NAME] and [BRAND], then set [HOME_PORT] and [HERO_TAGLINE], and finally the four hotspot dossiers and the deck-plan rooms, since those carry the most vessel-specific copy. Live demos built with Claude Code and Codex show how far the copy can shift.

### How do I build a 3D luxury yacht charter deck explorer website template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add 3d-luxury-yacht-charter-deck-explorer, replace [BRAND], [VESSEL_NAME], [HERO_TAGLINE] and [HOME_PORT] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the 3D Luxury Yacht Charter Deck Explorer website template demo?
The Mediterranean catamaran charter flagship case was built by Claude Opus 5.6 in Claude Code; the Adriatic sailing yacht charter atelier case was built by GPT-6.3 Astra in Codex. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the 3D Luxury Yacht Charter Deck Explorer website template use?
3D Luxury Yacht Charter Deck Explorer is a single-page website template tailored for bookings & reservations and showcasing work, built with React, Tailwind CSS and Three.js and 3d / webgl, micro-interactions and tactile sound. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the 3D Luxury Yacht Charter Deck Explorer website template free to use?
3D Luxury Yacht Charter Deck Explorer is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the 3D Luxury Yacht Charter Deck Explorer website template work on mobile?
Yes. Every 3D Luxury Yacht Charter Deck Explorer build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More E-commerce & Product Pages](../../README.md#e-commerce--product-pages) · [3D Luxury Yacht Charter Deck Explorer on VibeFather](https://vibefather.ai/templates/3d-luxury-yacht-charter-deck-explorer?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
