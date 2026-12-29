# Specialty Pour Over Coffee Ratio App <sup>PRO</sup>

> Zero-bezel tactile pour-over PWA with ratio dial, Web Audio brew timer, dripper profiles, and taste compass.

<a href="https://vibefather.ai/templates/specialty-pour-over-coffee-ratio-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/specialty-pour-over-coffee-ratio-app/6c9eabb7-6f78-4aa4-b1cf-3487243b202a/webp.b23fbf4693.webp" width="100%" alt="Specialty Pour Over Coffee Ratio App — Responsive Pour-Over Brew Timer &amp; Ratio PWA built by Claude Opus 5.6"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/specialty-pour-over-coffee-ratio-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

This specialty pour-over coffee ratio and timer web app is built as a true zero-bezel progressive web companion for home baristas, roastery trainers, and filter-coffee enthusiasts. Rather than trapping the interface inside a fake smartphone frame on desktop, the viewport itself is the application across all breakpoints: mobile screens render a thumb-friendly four-tab bottom navigation bar and slide-up drawers with generous touch targets, while tablet and desktop viewports open into a signature roasted-walnut left navigation rail paired with a calm, spacious multi-column brew workbench. Its visual identity draws from warm glazed stoneware, kiln porcelain cards, deep roasted walnut ink, burnt terracotta bloom progress rings, and botanical sage extraction badges, set in Fraunces, Plus Jakarta Sans, and tabular JetBrains Mono. On first load the workspace opens directly to a populated brew deck where users select between four generic dripper archetypes, turn an interactive radial dose-to-water ratio dial, and see total water weight, bloom volume, brew temperature, and grind click guidance recalculate instantaneously. Starting the live multi-stage countdown timer traces a real-time SVG cumulative water-weight curve and plays subtle, warm ceramic step chimes synthesized purely via the Web Audio API with an always-visible mute toggle. Beyond the timer, baristas can manage custom dripper recipes, tap sensory descriptors on an interactive 2D extraction taste compass for concrete grind and ratio fixes, and track single-origin cups in a pre-populated tasting journal persisted to browser storage. All brand labels, default recipes, and fictional lots sit cleanly in one content file for effortless customization.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../categories/saas-ai-apps.md) |
| Site type | [Mobile App](../../types/mobile-app.md) |
| Style | [Minimal](../../styles/minimal.md), [Editorial](../../styles/editorial.md) |
| Effects | Tactile Sound, Micro-interactions |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Claude Code |
| Access | Pro — brief, stack and variables are public; [full prompt & source with VibeFather Pro](https://vibefather.ai/templates/specialty-pour-over-coffee-ratio-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/specialty-pour-over-coffee-ratio-app?case=6c9eabb7-6f78-4aa4-b1cf-3487243b202a&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/specialty-pour-over-coffee-ratio-app/6c9eabb7-6f78-4aa4-b1cf-3487243b202a/shot_desktop.62296f944f.webp" width="100%" alt="Specialty Pour Over Coffee Ratio App — Nordic home pour-over bar, built by Claude Opus 5.6 in Claude Code"></a><br>
<b>Nordic home pour-over bar</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Claude Code · <a href="https://vibefather.ai/templates/specialty-pour-over-coffee-ratio-app?case=6c9eabb7-6f78-4aa4-b1cf-3487243b202a&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Coffee companion app name | KilnPour |
| `[DEFAULT_DOSE]` | Default coffee dose in grams | 16 |
| `[DEFAULT_RATIO]` | Default water ratio denominator | 16 |
| `[FEATURED_ORIGIN]` | Featured fictional single-origin lot | Kirinyaga Washed Peaberry · Lot 12 |
| `[ROAST_STUDIO]` | Fictional micro-roaster name | Alder & Kiln Micro-Roasters |

## How to use it

1. Get the full prompt on the [template page](https://vibefather.ai/templates/specialty-pour-over-coffee-ratio-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) (VibeFather Pro), or read the public part in [prompt.md](prompt.md).
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A micro-roastery: set the brand and roaster credit to your studio, pin your current single-origin lot as the featured coffee, and replace the fictional journal entries with your own lots.
- A café training program: keep the four dripper archetypes, set the default dose and ratio to your house recipe, and use the taste compass as a shared language for grind corrections.
- A coffee subscription seller: set the featured origin to this month's shipment, adjust the default ratio to your recommended brew, and point the journal at the coffees you ship.
- A home barista building a personal brew log: choose your own dose and ratio defaults, add your dripper profiles as custom recipes, and log each bag in the tasting journal.

## FAQ

### How do the ratio dial, bloom timer and taste compass work together during a brew?
The Specialty Pour Over Coffee Ratio App starts with a radial dose-to-water dial: pick a dose and ratio and total water weight, bloom volume, brew temperature and grind click guidance recalculate instantly. Starting the multi-stage timer traces a cumulative water-weight curve and plays ceramic chimes synthesized with the Web Audio API. After tasting, tap descriptors on the 2D extraction taste compass for concrete grind and ratio fixes.

### Can I add my own dripper recipes and save my tasting notes in the app?
Yes. The Specialty Pour Over Coffee Ratio App ships with four generic dripper archetypes, and you can manage custom dripper recipes alongside them. Single-origin cups go into a pre-populated tasting journal, and custom recipes, active dial parameters and journal entries persist to browser storage, so your setup stays on the device between sessions without any backend or account.

### Does the pour-over timer make sound, and can I mute it?
The Specialty Pour Over Coffee Ratio App synthesizes its own audio with the Web Audio API and loads no audio files: soft ceramic bell chimes mark pour stage transitions, wooden detent ticks sound on ratio adjustments, and a warm harmonic triad plays when the brew finishes. Audio starts only after your first tap, and an always-visible mute toggle sits in the mobile header and the desktop navigation rail.

### How do I rebrand the app for my roastery and change the default coffee and dose?
All brand labels, default recipes and fictional lots sit in one content file, so a roastery can rewrite the app name, default dose, default ratio, featured single-origin lot and micro-roaster credit without touching layout. The brief lists those as variables with defaults, and the copy across the brew deck, tasting journal and taste compass is written for those defaults, so rewrite any headline or label that names them.

### Is the Specialty Pour Over Coffee Ratio App a real installable app or a website?
The Specialty Pour Over Coffee Ratio App is a static progressive web companion built with Vite, React, TypeScript and Tailwind CSS, with no backend, server code or external APIs. It runs full-viewport rather than inside a phone frame, uses a four-tab bottom bar on phones and a walnut navigation rail on larger screens, and stores recipes and the tasting journal locally. The full prompt and demo source come with VibeFather Pro.

### How do I build a specialty pour over coffee ratio app template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add specialty-pour-over-coffee-ratio-app, replace [BRAND], [DEFAULT_DOSE], [DEFAULT_RATIO] and [FEATURED_ORIGIN] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the Specialty Pour Over Coffee Ratio App template demo?
The Nordic home pour-over bar case was built by Claude Opus 5.6 in Claude Code. Each build used the published prompt with nothing added.

### What tech stack and pages does the Specialty Pour Over Coffee Ratio App template use?
Specialty Pour Over Coffee Ratio App is a single-page website template tailored for data & metrics and teaching & explaining, built with React and Tailwind CSS and tactile sound and micro-interactions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the Specialty Pour Over Coffee Ratio App template free to use?
Specialty Pour Over Coffee Ratio App is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the Specialty Pour Over Coffee Ratio App template work on mobile?
Yes. Every Specialty Pour Over Coffee Ratio App build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All assets](../../README.md) · [More SaaS, AI & App Sites](../../categories/saas-ai-apps.md) · [Specialty Pour Over Coffee Ratio App on VibeFather](https://vibefather.ai/templates/specialty-pour-over-coffee-ratio-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
