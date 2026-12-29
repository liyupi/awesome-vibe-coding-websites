# Mobile Fridge Pantry Expiry Mini-App

> Warm-paper biophilic fridge and pantry freshness tracker with Use-Soon bars, quick-add drawer, consume streak, and rescue recipes.

<a href="https://vibefather.ai/templates/mobile-fridge-pantry-expiry-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/mobile-fridge-pantry-expiry-mini-app/2cd3894b-2824-4e3d-bd75-a8e6b821b099/webp.e50b403fea.webp" width="100%" alt="Mobile Fridge Pantry Expiry Mini-App — Biophilic Warm-Paper Fridge &amp; Pantry Mini-App built by Claude Opus 5.6"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/mobile-fridge-pantry-expiry-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

A mobile-first zero-waste smart fridge, freezer, and pantry freshness countdown mini-app designed for mindful home cooks, busy households, and sustainable kitchen tool builders. Crafted in a calm biophilic warm-paper aesthetic pairing oat parchment surfaces, soft ceramic cards, deep pine canopy ink, fresh basil greens, ripening honey amber, and persimmon rescue highlights, the app turns daily food inventory management into a tranquil, rewarding ritual. On mobile viewports at 640px and below, the experience renders completely edge-to-edge as a native thumb-friendly mini-program with zero outer frame, a sticky freshness summary bar, and a four-tab bottom navigation bar. On desktop viewports, the exact same interactive app sits inside a minimalist architectural viewport shell paired with a synchronized kitchen overview rail displaying urgent Use-Soon counts, your top matched rescue recipe, and live zero-waste savings. Every interaction runs 100% offline with localStorage persistence and zero backend dependencies: monitor color-coded Use-Soon freshness countdown bars across Fridge, Freezer, and Pantry tabs with zero calendar dates; tap Add Item to open a tactile Quick Category Add drawer with produce presets, zone picker, and freshness slider; tap any item's Used button to grow your zero-waste streak and saved-grocery total with instant undo; browse dynamically scored Rescue Recipes matched to your expiring ingredients and cook-and-consume matched items in one tap; and maintain a smart restock checklist with crisper storage tips. Customize the fictional brand, household kitchen label, monthly savings goal, streak target, and currency symbol from a single content file.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) |
| Site type | [Mobile App](../../types/mobile-app.md), [Dashboard](../../types/dashboard.md) |
| Style | [Warm Paper](../../styles/warm-paper.md), [Biophilic](../../styles/biophilic.md), [Calm Modular Workspace](../../styles/calm-workspace.md) |
| Effects | Micro-interactions, Page Transitions |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Claude Code |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/mobile-fridge-pantry-expiry-mini-app?case=2cd3894b-2824-4e3d-bd75-a8e6b821b099&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/mobile-fridge-pantry-expiry-mini-app/2cd3894b-2824-4e3d-bd75-a8e6b821b099/shot_desktop.f5bf1dd718.webp" width="100%" alt="Mobile Fridge Pantry Expiry Mini-App — CrispShelf zero-waste kitchen, built by Claude Opus 5.6 in Claude Code"></a><br>
<b>CrispShelf zero-waste kitchen</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Claude Code · <a href="https://vibefather.ai/templates/mobile-fridge-pantry-expiry-mini-app?case=2cd3894b-2824-4e3d-bd75-a8e6b821b099&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Smart fridge & pantry app name | CrispShelf |
| `[HOUSEHOLD_NAME]` | Kitchen workspace subtitle | Sunroom Kitchen · 3 Zones |
| `[SAVINGS_GOAL]` | Zero-waste grocery savings target | $80 / Cycle Saved |
| `[STREAK_GOAL]` | Zero-waste habit streak milestone | 14-Day Zero-Waste Goal |
| `[KITCHEN_NOTE]` | Active storage climate badge | 4°C Fridge · 62% RH |

## How to use it

1. Copy [prompt.md](prompt.md), or run `npx vibefather add mobile-fridge-pantry-expiry-mini-app` in your project.
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A meal-kit or grocery delivery brand: set the app name to your service, replace the produce presets with your box contents, and link the restock checklist to your ordering flow.
- A community food-waste nonprofit: rename the household label to your program, rewrite the storage tips as donation guidance, and keep the streak ring as a volunteer habit tracker.
- A shared student flat: set the household label to the flat name, raise the streak target for the whole group, and use the restock checklist as a shared shopping list.
- A wellness coach's client tool: swap the savings goal for a produce-intake target and adjust the Rescue Recipes to match the meals you recommend.

## FAQ

### How does the freshness tracker know what's about to expire without calendar dates?
The Mobile Fridge Pantry Expiry Mini-App stores a relative days-left countdown for each item across the Fridge, Freezer, and Pantry tabs, so every item shows a color-coded Use-Soon bar instead of a date. Fresh Basil Green marks items with five days or more, Ripening Honey Amber marks two to four days, and Persimmon Rescue Rust marks anything at one day or less. The Quick Category Add drawer includes a freshness slider that shifts the preview bar color as you drag.

### Does the fridge and pantry app need an account or an internet connection to save my inventory?
The Mobile Fridge Pantry Expiry Mini-App runs entirely offline with no backend and no external network calls. Shelf items, quick-added groceries, consumed rescue history, your zero-waste streak, saved grocery total, cooked recipes, and restock checklist all persist in localStorage keyed to the brand name. That means the app keeps its state in the browser you use, and a Reset Demo button clears it back to the pre-populated kitchen.

### How do the Rescue Recipes decide which dishes match my expiring ingredients?
Rescue Recipes are scored against the item tags in your shelves, so the mini-app surfaces dishes that use ingredients in your critical and Use-Soon ranges. Each recipe shows a match percentage in JetBrains Mono, and cooking one marks the matched items as consumed in a single tap, animating the confirmation banner and updating the ingredient pills. You then see the rescued amount added to your zero-waste savings total.

### What can I customize in the Mobile Fridge Pantry Expiry Mini-App template, and where do I change it?
All brand copy sits in one content file, so you can change the app name, the household kitchen label, the monthly savings goal, the streak target, and the storage climate badge without touching layout or styling. The same file holds the pre-populated kitchen items, the quick-add category presets, the Rescue Recipes, and the crisper storage tips. Rewrite the headings and labels to match your new values while keeping the tone and structure.

### Is the Mobile Fridge Pantry Expiry Mini-App template free to use for my own kitchen or a side project?
The Mobile Fridge Pantry Expiry Mini-App is a free template on VibeFather. Its prompt and the DESIGN.md are free for personal, non-commercial use under CC BY-NC 4.0, so you can build it for your own household. Commercial or client use requires Pro, and the demo source code comes with Pro membership. You can add the template to a project with the VibeFather command line.

### How do I build a mobile fridge pantry expiry Mini-App template with AI?
Copy the prompt from this page or run npx vibefather add mobile-fridge-pantry-expiry-mini-app, replace [BRAND], [HOUSEHOLD_NAME], [SAVINGS_GOAL] and [STREAK_GOAL] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the Mobile Fridge Pantry Expiry Mini-App template demo?
The CrispShelf zero-waste kitchen case was built by Claude Opus 5.6 in Claude Code. Each build used the published prompt with nothing added.

### What tech stack and pages does the Mobile Fridge Pantry Expiry Mini-App template use?
Mobile Fridge Pantry Expiry Mini-App is a single-page website template tailored for data & metrics and fun & play, built with React and Tailwind CSS and micro-interactions and page transitions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the Mobile Fridge Pantry Expiry Mini-App template for a client or a business?
The Mobile Fridge Pantry Expiry Mini-App template prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the Mobile Fridge Pantry Expiry Mini-App template work on mobile?
Yes. Every Mobile Fridge Pantry Expiry Mini-App build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) · [Mobile Fridge Pantry Expiry Mini-App on VibeFather](https://vibefather.ai/templates/mobile-fridge-pantry-expiry-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
