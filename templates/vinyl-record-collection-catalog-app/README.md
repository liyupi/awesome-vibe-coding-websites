# Vinyl Record Collection Catalog App <sup>PRO</sup>

> Zero-bezel archival vinyl record catalog PWA with modernist SVG sleeves, RPM and grading filters, stylus wear gauge, and crate log.

<a href="https://vibefather.ai/templates/vinyl-record-collection-catalog-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/vinyl-record-collection-catalog-app/ea08d632-682b-4a7c-9003-f0e3fd69170b/webp.01ec7eea5e.webp" width="100%" alt="Vinyl Record Collection Catalog App — Zero-Bezel Vinyl Record Catalog PWA built by Gemini 4 Neon"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/vinyl-record-collection-catalog-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文译文](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md)

A warm, museum-tactile zero-bezel daylight mobile PWA crafted for vinyl record collectors and analog listening rooms. Centered cleanly at mobile width (`max-w-[430px]` resting over warm archival linen on desktop, native edge-to-edge on `390×844` mobile — zero fake phone bezels or notches!), every invented pressing in the crate features **bespoke Midcentury Swiss / modernist geometric SVG album sleeve artwork** with interactive vinyl-disc peek animation on tap. Filter your crate by genre (`All`, `Jazz`, `Ambient`, `Electronic`, `Folk`, `Classical`), pressing speed (`33⅓` / `45 RPM`), and sleeve/media condition (`NM`, `VG+`, `VG`), hit **Spin Random Record** for tonight's listening pick, log plays to automatically track your **Turntable Stylus Wear Gauge (`248 / 1,000 hrs`)**, add new records via an offline `localStorage` form, and export your catalog CSV.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) |
| Site type | [Mobile App](../../types/mobile-app.md) |
| Style | [Editorial](../../styles/editorial.md), [Minimal](../../styles/minimal.md), [Warm](../../styles/warm.md) |
| Effects | SVG Art, Offline PWA |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/gemini.svg" width="13" height="13" alt=""> [Gemini 4 Neon](../../models/gemini-4-neon.md) in Antigravity |
| Access | Pro — brief, stack and variables are public; [full prompt with VibeFather Pro](https://vibefather.ai/templates/vinyl-record-collection-catalog-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/vinyl-record-collection-catalog-app?case=ea08d632-682b-4a7c-9003-f0e3fd69170b&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/vinyl-record-collection-catalog-app/ea08d632-682b-4a7c-9003-f0e3fd69170b/shot_desktop.3a6834c8ba.webp" width="100%" alt="Vinyl Record Collection Catalog App — GrooveShelf — Archival Vinyl Record Catalog PWA, built by Gemini 4 Neon in Antigravity"></a><br>
<b>GrooveShelf — Archival Vinyl Record Catalog PWA</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/gemini.svg" width="12" height="12" alt="">&nbsp;Gemini 4 Neon in Antigravity · <a href="https://vibefather.ai/templates/vinyl-record-collection-catalog-app?case=ea08d632-682b-4a7c-9003-f0e3fd69170b&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Vinyl catalog app name | GrooveShelf |
| `[DEFAULT_SHELF]` | Collection header subtitle | LISTENING ROOM · 16 PRESSINGS |
| `[DEFAULT_CARTRIDGE]` | Default turntable cartridge label | Nude Shibata Moving-Coil |

## How to use it

1. Get the full prompt on the [template page](https://vibefather.ai/templates/vinyl-record-collection-catalog-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) (VibeFather Pro), or read the public part in [prompt.md](prompt.md).
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A record shop: set [BRAND] to the store name, list current stock as pressings, and use the genre and condition filters so customers can browse by section and grade.
- A listening bar: set [DEFAULT_SHELF] to the room's shelf summary and [DEFAULT_CARTRIDGE] to the house turntable, then log each night's plays to track stylus hours.
- A private collector: keep the default brand, add your own pressings through the Add Pressing drawer and export the CSV as a backup of your crate.
- A hi-fi reviewer: rename the brand to your channel, use the condition grades to note review copies and the stylus gauge to track hours on each test cartridge.

## FAQ

### How do I add my own records to the Vinyl Record Collection Catalog App?
The Vinyl Record Collection Catalog App template includes an Add Pressing drawer that saves new records to your browser's localStorage, so your crate persists on that device without a backend. Each entry takes the artist, title, genre, pressing speed and sleeve and media grades, and the app generates a modernist SVG sleeve for it. Use the CSV export to keep a backup outside the browser.

### Can I use the Vinyl Record Collection Catalog App template for a record store or listening bar?
Commercial and client use of the Vinyl Record Collection Catalog App template requires Pro, which also includes the full prompt and the source code of the demo. A record store or listening bar can set [BRAND] to the shop name, rewrite [DEFAULT_SHELF] as its shelf summary and [DEFAULT_CARTRIDGE] as the house turntable setup, then replace the invented pressings with the shop's own stock.

### How does the stylus wear gauge work in the Vinyl Record Collection Catalog App?
The Vinyl Record Collection Catalog App template tracks turntable stylus hours in localStorage and shows them against a 1,000-hour gauge, starting from 248 hours in the demo. Each play you log adds to the counter, so the gauge reflects the cartridge named in [DEFAULT_CARTRIDGE]. Edit the starting figure in the content file to match your own cartridge.

### What do the RPM and grading filters do in the Vinyl Record Collection Catalog App?
The Vinyl Record Collection Catalog App template filters the crate by genre (All, Jazz, Ambient, Electronic, Folk, Classical), pressing speed (33⅓ or 45 RPM) and sleeve and media condition (NM, VG+, VG). The filters combine, so you can narrow to, for example, 45 RPM jazz pressings in VG+ condition. Spin Random Record then picks tonight's listen from the filtered set.

### Can I edit the Vinyl Record Collection Catalog App prompt in Claude Code or Codex?
Yes. Pro members get the Vinyl Record Collection Catalog App prompt, and you can paste it into Claude Code, Codex, Cursor, Windsurf, Gemini CLI or Antigravity and change the [BRAND], [DEFAULT_SHELF] and [DEFAULT_CARTRIDGE] values before running it. The demo on this page was built by Gemini 4 Neon in Antigravity. Keep the layout, colours and motion as written and rewrite the copy for your own values.

### How do I build a vinyl record collection catalog app template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add vinyl-record-collection-catalog-app, replace [BRAND], [DEFAULT_SHELF] and [DEFAULT_CARTRIDGE] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the Vinyl Record Collection Catalog App template demo?
The GrooveShelf — Archival Vinyl Record Catalog PWA case was built by Gemini 4 Neon in Antigravity. Each build used the published prompt with nothing added.

### What tech stack and pages does the Vinyl Record Collection Catalog App template use?
Vinyl Record Collection Catalog App is a single-page website template tailored for collection and music, built with Tailwind CSS, React and Vite and svg art and offline pwa. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the Vinyl Record Collection Catalog App template free to use?
Vinyl Record Collection Catalog App is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the Vinyl Record Collection Catalog App template work on mobile?
Yes. Every Vinyl Record Collection Catalog App build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) · [Vinyl Record Collection Catalog App on VibeFather](https://vibefather.ai/templates/vinyl-record-collection-catalog-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
