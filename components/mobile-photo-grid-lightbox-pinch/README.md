# Mobile Photo Grid Lightbox Pinch <sup>PRO</sup>

> Dark editorial 2x2 photo grid with shared-element FLIP lightbox, pinch/double-tap zoom, pan, swipe, and elastic dismiss.

<a href="https://vibefather.ai/components/mobile-photo-grid-lightbox-pinch?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/mobile-photo-grid-lightbox-pinch/5dd970cd-3254-4f19-9870-dc6411192bc0/webp.3160d77925.webp" width="100%" alt="Mobile Photo Grid Lightbox Pinch — Dark Editorial 2x2 Photo Grid Zoom Lightbox built by GPT-6.3 Astra"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/components/mobile-photo-grid-lightbox-pinch?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

This standalone interactive UI component showcases a dark editorial 2x2 mobile photo grid paired with a fluid shared-element zoom lightbox engineered for galleries, design monographs, and media-heavy mobile interfaces. Centered on a pure obsidian studio stage with zero surrounding page chrome, the compact gallery card opens immediately with four original geometric architectural light prints rendered purely in crisp scalable SVG with subtle procedural film grain so details stay razor-sharp even at maximum zoom. Tapping any tile measures its exact viewport bounds and launches a FLIP shared-element spring transition directly into an immersive dark lightbox. Inside the viewer, users can double-tap or two-finger pinch to zoom cleanly around the focal point up to 3x, drag across the artwork with rubber-banded boundary physics, swipe horizontally between plates with flick momentum, or pull downward with progressive backdrop fade to snap elastically back into the origin tile. Keyboard shortcuts for navigation, zoom, and dismissal work seamlessly alongside touch and pointer gestures. Every series label, print title, and technical lens caption lives in a single content file so teams can swap in photography or bespoke artwork without rewriting gesture code. A minimal floating Controls and Code pill anchored to the bottom-right corner offers live corner-radius, aspect-ratio, and film-grain controls plus copy-ready React and TypeScript source code while staying completely unobtrusive at desktop and 390px mobile viewports.

| | |
|---|---|
| Asset kind | [Standalone UI Component](../README.md) |
| Style | Dark, Editorial, Minimal |
| Effects | Micro-interactions, Drag & Physics, Page Transitions |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| shadcn CLI | `npx shadcn@latest add https://vibefather.ai/r/mobile-photo-grid-lightbox-pinch.json` |
| Built with | <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="13" height="13" alt=""></picture> [GPT-6.3 Astra](../../models/gpt-6-3-astra.md) in Codex |
| Access | Pro — brief, stack and variables are public; [full prompt & source with VibeFather Pro](https://vibefather.ai/components/mobile-photo-grid-lightbox-pinch?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/components/mobile-photo-grid-lightbox-pinch?case=5dd970cd-3254-4f19-9870-dc6411192bc0&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/mobile-photo-grid-lightbox-pinch/5dd970cd-3254-4f19-9870-dc6411192bc0/shot_desktop.141268ca60.webp" width="100%" alt="Mobile Photo Grid Lightbox Pinch — Architectural light monograph, built by GPT-6.3 Astra in Codex"></a><br>
<b>Architectural light monograph</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="12" height="12" alt=""></picture>&nbsp;GPT-6.3 Astra in Codex · <a href="https://vibefather.ai/components/mobile-photo-grid-lightbox-pinch?case=5dd970cd-3254-4f19-9870-dc6411192bc0&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Editorial studio or publisher imprint | Monolith Press |
| `[SERIES_TITLE]` | Editorial photo series title | Concrete Light Studies |
| `[COLLECTION_CODE]` | Compact index code badge | FOLIO 09 · 04 PLATES |
| `[INTERACTION_HINT]` | Compact interaction hint under the grid | Tap plate to expand · Pinch or double-tap to zoom |

## How to use it

1. Install via your Pro `@vibefather` shadcn Registry or get the full prompt on the [component page](https://vibefather.ai/components/mobile-photo-grid-lightbox-pinch?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto).
2. Replace the `[VARIABLES]` with your own brand, labels and palette.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent to adapt to React, Vue, Svelte or plain HTML. [DESIGN.md](DESIGN.md) holds the standalone tokens.

## Make it yours

- A photographer's portfolio: set [BRAND] to your studio, replace the four SVG plates with your strongest series images, and rewrite the print titles and lens captions to match each frame.
- An architecture or design studio's project index: use [SERIES_TITLE] for the project name, keep the geometric plates as drawings, and set [COLLECTION_CODE] to your drawing set reference.
- A print shop or art publisher's product viewer: swap the plates for your editions, set [COLLECTION_CODE] to the catalogue number, and adjust the aspect ratio control to match your print formats.
- A mobile app team's image viewer prototype: drop the grid and lightbox into an existing React app, keep the pinch, pan and swipe physics, and replace the content file with your own media feed.

## FAQ

### What exactly does the Mobile Photo Grid Lightbox Pinch template include?
The Mobile Photo Grid Lightbox Pinch template is a single-page React component: a dark 2x2 photo grid on an obsidian stage with four geometric architectural SVG prints, plus a shared-element lightbox that supports pinch and double-tap zoom up to 3x, bounded panning, horizontal swipe between plates, and elastic pull-down dismissal. Keyboard shortcuts work alongside touch. A floating Controls and Code pill lets you adjust corner radius, aspect ratio and film grain, and copy the source.

### How do I swap the four architectural prints for my own photography?
All series copy, print titles, architectural notes and lens captions live in one content file, so you replace the four SVG plates with your own images or artwork and update the labels there without touching the gesture code. The [BRAND], [SERIES_TITLE] and [COLLECTION_CODE] variables set the imprint, series name and index badge, and [INTERACTION_HINT] sets the single-line cue under the grid.

### Can I use the Mobile Photo Grid Lightbox Pinch template for client work?
Commercial and client use of the Mobile Photo Grid Lightbox Pinch template needs Pro. The page shows the brief, stack and variables publicly, while the full prompt and the demo source code come with Pro membership. Free prompts and every DESIGN.md are licensed for personal, non-commercial use under CC BY-NC 4.0, so a paid client gallery or portfolio needs the Pro tier.

### How do I add the Mobile Photo Grid Lightbox Pinch component to an existing project?
Run npx vibefather add mobile-photo-grid-lightbox-pinch to pull the component into your project, or paste the prompt into an AI coding agent such as Codex, Claude Code or Cursor. The component is built on Vite, React, TypeScript and Tailwind CSS with lucide-react, has no backend or external APIs, and renders a single page, so you can drop it into a gallery route or a media-heavy mobile interface.

### What should I check first when adapting the gesture lightbox for my own gallery?
Start with the four plates: replace the SVG art with your images and rewrite the titles, notes and lens captions in the content file so they match your work. Then set [BRAND], [SERIES_TITLE] and [COLLECTION_CODE], and confirm the lightbox still measures the grid tiles correctly after any layout change. Test pinch zoom, swipe and pull-down dismissal on a real phone, since pointer gestures behave differently from a desktop trackpad.

### How do I install or reuse the Mobile Photo Grid Lightbox Pinch UI component in my project?
Run npx shadcn@latest add https://vibefather.ai/r/mobile-photo-grid-lightbox-pinch.json for direct React + Tailwind integration, or copy the full Pro prompt (npx vibefather add mobile-photo-grid-lightbox-pinch) and replace [BRAND], [SERIES_TITLE], [COLLECTION_CODE] and [INTERACTION_HINT] inside Claude Code, Cursor, or Codex.

### Does Mobile Photo Grid Lightbox Pinch work with Vue, Svelte, Ant Design, or non-shadcn apps?
Yes. Alongside React/Tailwind source and shadcn Registry JSON, Mobile Photo Grid Lightbox Pinch includes a framework-agnostic prompt and Google Labs DESIGN.md tokens so any AI coding agent can adapt the exact physics, surfaces, and states to your stack.

### Is the Mobile Photo Grid Lightbox Pinch component free or Pro?
You can play with the live Mobile Photo Grid Lightbox Pinch demo and copy its DESIGN.md for free. The complete prompt, downloadable source code, private shadcn Registry access, and commercial client-delivery license come with VibeFather Pro.

---

[← All assets](../../README.md) · [All UI components](../README.md) · [Mobile Photo Grid Lightbox Pinch on VibeFather](https://vibefather.ai/components/mobile-photo-grid-lightbox-pinch?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
