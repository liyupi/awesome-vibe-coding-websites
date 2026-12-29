# Mobile Photo Grid Lightbox Pinch <sup>PRO</sup>

> Dark editorial 2x2 photo grid with shared-element FLIP lightbox, pinch/double-tap zoom, pan, swipe, and elastic dismiss.

<a href="https://vibefather.ai/templates/mobile-photo-grid-lightbox-pinch?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/mobile-photo-grid-lightbox-pinch/5dd970cd-3254-4f19-9870-dc6411192bc0/webp.3160d77925.webp" width="100%" alt="Mobile Photo Grid Lightbox Pinch — Dark Editorial 2x2 Photo Grid Zoom Lightbox built by GPT-6.3 Astra"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/mobile-photo-grid-lightbox-pinch?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

This standalone interactive UI component showcases a dark editorial 2x2 mobile photo grid paired with a fluid shared-element zoom lightbox engineered for galleries, design monographs, and media-heavy mobile interfaces. Centered on a pure obsidian studio stage with zero surrounding page chrome, the compact gallery card opens immediately with four original geometric architectural light prints rendered purely in crisp scalable SVG with subtle procedural film grain so details stay razor-sharp even at maximum zoom. Tapping any tile measures its exact viewport bounds and launches a FLIP shared-element spring transition directly into an immersive dark lightbox. Inside the viewer, users can double-tap or two-finger pinch to zoom cleanly around the focal point up to 3x, drag across the artwork with rubber-banded boundary physics, swipe horizontally between plates with flick momentum, or pull downward with progressive backdrop fade to snap elastically back into the origin tile. Keyboard shortcuts for navigation, zoom, and dismissal work seamlessly alongside touch and pointer gestures. Every series label, print title, and technical lens caption lives in a single content file so teams can swap in photography or bespoke artwork without rewriting gesture code. A minimal floating Controls and Code pill anchored to the bottom-right corner offers live corner-radius, aspect-ratio, and film-grain controls plus copy-ready React and TypeScript source code while staying completely unobtrusive at desktop and 390px mobile viewports.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) |
| Site type | [Mobile App](../../types/mobile-app.md) |
| Style | [Dark](../../styles/dark.md), [Editorial](../../styles/editorial.md), [Minimal](../../styles/minimal.md) |
| Effects | Micro-interactions, Drag & Physics, Page Transitions |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 1 |
| Built with | <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="13" height="13" alt=""></picture> [GPT-6.3 Astra](../../models/gpt-6-3-astra.md) in Codex |
| Access | Pro — brief, stack and variables are public; [full prompt with VibeFather Pro](https://vibefather.ai/templates/mobile-photo-grid-lightbox-pinch?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/mobile-photo-grid-lightbox-pinch?case=5dd970cd-3254-4f19-9870-dc6411192bc0&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/mobile-photo-grid-lightbox-pinch/5dd970cd-3254-4f19-9870-dc6411192bc0/shot_desktop.141268ca60.webp" width="100%" alt="Mobile Photo Grid Lightbox Pinch — Architectural light monograph, built by GPT-6.3 Astra in Codex"></a><br>
<b>Architectural light monograph</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="12" height="12" alt=""></picture>&nbsp;GPT-6.3 Astra in Codex · <a href="https://vibefather.ai/templates/mobile-photo-grid-lightbox-pinch?case=5dd970cd-3254-4f19-9870-dc6411192bc0&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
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

1. Get the full prompt on the [template page](https://vibefather.ai/templates/mobile-photo-grid-lightbox-pinch?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) (VibeFather Pro), or read the public part in [prompt.md](prompt.md).
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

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

### How do I build a mobile photo grid lightbox pinch website template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add mobile-photo-grid-lightbox-pinch, replace [BRAND], [SERIES_TITLE], [COLLECTION_CODE] and [INTERACTION_HINT] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the Mobile Photo Grid Lightbox Pinch website template demo?
The Architectural light monograph case was built by GPT-6.3 Astra in Codex. Each build used the published prompt with nothing added.

### What tech stack and pages does the Mobile Photo Grid Lightbox Pinch website template use?
Mobile Photo Grid Lightbox Pinch is a single-page website template tailored for showcasing work and product launches, built with React and Tailwind CSS and micro-interactions, drag & physics and page transitions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the Mobile Photo Grid Lightbox Pinch website template free to use?
Mobile Photo Grid Lightbox Pinch is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the Mobile Photo Grid Lightbox Pinch website template work on mobile?
Yes. Every Mobile Photo Grid Lightbox Pinch build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) · [Mobile Photo Grid Lightbox Pinch on VibeFather](https://vibefather.ai/templates/mobile-photo-grid-lightbox-pinch?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
