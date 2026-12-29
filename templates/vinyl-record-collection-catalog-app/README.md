# Vinyl Record Collection Catalog App <sup>PRO</sup>

> Zero-bezel archival vinyl record catalog PWA with modernist SVG sleeves, RPM and grading filters, stylus wear gauge, and crate log.

<a href="https://vibefather.ai/templates/vinyl-record-collection-catalog-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/vinyl-record-collection-catalog-app/ea08d632-682b-4a7c-9003-f0e3fd69170b/webp.01ec7eea5e.webp" width="100%" alt="Vinyl Record Collection Catalog App — Zero-Bezel Vinyl Record Catalog PWA built by Gemini 4 Neon"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/vinyl-record-collection-catalog-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

A warm, museum-tactile zero-bezel daylight mobile PWA crafted for vinyl record collectors and analog listening rooms. Centered cleanly at mobile width (`max-w-[430px]` resting over warm archival linen on desktop, native edge-to-edge on `390×844` mobile — zero fake phone bezels or notches!), every invented pressing in the crate features **bespoke Midcentury Swiss / modernist geometric SVG album sleeve artwork** with interactive vinyl-disc peek animation on tap. Filter your crate by genre (`All`, `Jazz`, `Ambient`, `Electronic`, `Folk`, `Classical`), pressing speed (`33⅓` / `45 RPM`), and sleeve/media condition (`NM`, `VG+`, `VG`), hit **Spin Random Record** for tonight's listening pick, log plays to automatically track your **Turntable Stylus Wear Gauge (`248 / 1,000 hrs`)**, add new records via an offline `localStorage` form, and export your catalog CSV.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../categories/saas-ai-apps.md) |
| Site type | [Mobile App](../../types/mobile-app.md) |
| Style | [Editorial](../../styles/editorial.md), [Warm](../../styles/warm.md), [Minimal](../../styles/minimal.md) |
| Effects | SVG Art, Offline PWA |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/gemini.svg" width="13" height="13" alt=""> [Gemini 4 Neon](../../models/gemini-4-neon.md) in Antigravity |
| Access | Pro — brief, stack and variables are public; [full prompt & source with VibeFather Pro](https://vibefather.ai/templates/vinyl-record-collection-catalog-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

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

- A neighborhood record shop: set [BRAND] to your store name, relabel the shelf subtitle as your in-store crate, and use the genre and RPM filters as browsing aisles.
- A hi-fi listening bar: name the app after the venue, set the cartridge to your house turntable, and use Spin Random Record as the nightly listening pick.
- A private collector with a large shelf: replace the invented pressings with your own titles, keep the condition grades for insurance notes, and export the CSV as a catalog backup.
- A vinyl club or swap group: set the brand to the club, use the Add Pressing drawer for member submissions, and share the CSV as a trade list.

## FAQ

### How do I change the record sleeves and add my own pressings to the Vinyl Record Collection Catalog App?
The Vinyl Record Collection Catalog App generates its sleeves from a procedural modernist SVG cover component, so every pressing gets geometric artwork without image files. To add records, use the Add Pressing drawer, which saves to localStorage offline. Set the brand, shelf subtitle and cartridge in the content file, then rewrite the invented titles, genres and condition grades to match your own crate.

### Can I use the Vinyl Record Collection Catalog App for a record store or listening bar instead of a personal collection?
Yes. The Vinyl Record Collection Catalog App suits any analog music business that wants a tactile catalog. Set the brand to your shop or bar, change the shelf subtitle to your in-store selection, and use the genre, RPM and condition filters as listening categories. The Spin Random Record feature works as a staff pick or tonight's play, and CSV export gives you a stock list.

### How does the stylus wear gauge work in the Vinyl Record Collection Catalog App?
The Vinyl Record Collection Catalog App tracks turntable cartridge hours in a live gauge that starts at 248 of 1,000 hours. Each logged play adds to the running total, and the data persists in localStorage so it survives a reload. Set the cartridge label to your own stylus type in the content file, and reset the starting hours if your cartridge is new.

### What do I need to change first to make the Vinyl Record Collection Catalog App my own?
Start with the three variables: brand name, collection subtitle and cartridge label. Then replace the invented pressing titles, genres and condition grades with your real records. Check that the genre filters still match your crate, adjust the stylus starting hours, and confirm the Spin Random Record picks from your full list. The sleeve artwork regenerates from the record data.

### Does the Vinyl Record Collection Catalog App work offline and can I export my catalog?
The Vinyl Record Collection Catalog App is built as an offline PWA with localStorage persistence, so your added records and stylus hours stay on the device without a backend. The catalog can be exported as a CSV file for backup or spreadsheet use. Because everything is client-side, clearing browser storage removes saved records, so export before you clear data.

### How do I build a vinyl record collection catalog app template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add vinyl-record-collection-catalog-app, replace [BRAND], [DEFAULT_SHELF] and [DEFAULT_CARTRIDGE] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the Vinyl Record Collection Catalog App template demo?
The GrooveShelf — Archival Vinyl Record Catalog PWA case was built by Gemini 4 Neon in Antigravity. Each build used the published prompt with nothing added.

### What tech stack and pages does the Vinyl Record Collection Catalog App template use?
Vinyl Record Collection Catalog App is a single-page website template tailored for collection and music, built with React, Tailwind CSS and Vite and svg art and offline pwa. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the Vinyl Record Collection Catalog App template free to use?
Vinyl Record Collection Catalog App is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the Vinyl Record Collection Catalog App template work on mobile?
Yes. Every Vinyl Record Collection Catalog App build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All assets](../../README.md) · [More SaaS, AI & App Sites](../../categories/saas-ai-apps.md) · [Vinyl Record Collection Catalog App on VibeFather](https://vibefather.ai/templates/vinyl-record-collection-catalog-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
