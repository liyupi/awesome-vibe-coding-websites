# Prismatic Iris Lens Wipe Motion

> Chromatic diagonal iris lens wipe studio with 60fps refraction blade, WebM export, and multi-engine code.

<a href="https://vibefather.ai/templates/prismatic-iris-lens-wipe-motion?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/prismatic-iris-lens-wipe-motion/68324888-a42f-43fe-a5a1-4ff7e893cac6/webp.f98bd80d23.webp" width="100%" alt="Prismatic Iris Lens Wipe Motion — Chromatic Diagonal Lens Wipe Motion Tool built by Claude Opus 5.6"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/prismatic-iris-lens-wipe-motion?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Prismatic Iris Lens Wipe Motion is a standalone 60fps browser motion studio built around a single cinematic optical transition: a luminous chromatic refraction blade and expanding polygonal iris aperture sweeping cleanly between two customizable typographic scenes. Created for video editors, motion designers, creators, and creative engineers, the studio opens directly into a centered cinema stage looping at locked 60fps with instant toggles for 16:9 widescreen, 9:16 vertical, 1:1 square, and transparent alpha checkerboard framing. A deterministic normalized clock from 0 to 1 powers every optical layer—RGB spectral dispersion offsets, diagonal caustic flares, polygonal iris blades, and anamorphic bokeh orbs—ensuring frame-accurate scrubbing, single-frame stepping, playback rate control, and seamless looping. Alongside the viewport, an intuitive parameter deck lets users edit Scene A and Scene B headlines and subtitles, switch transition modes between combined blade-plus-iris, pure diagonal wipe, or pure polygonal iris, tune refraction angle, spectral spread, blade count, duration, easing curves, and choose from curated optical spectrum palettes. An optional Web Audio synthesizer crafts subtle glass-refraction sweeps and harmonic chimes on wipe crossings while remaining muted until toggled by user gesture. Production outputs work completely offline: export a real 60fps WebM loop via canvas captureStream and MediaRecorder, or download a crisp 2x transparent PNG snapshot at any scrubbed frame. The companion code panel converts active settings into clean, copyable HTML plus GSAP, Remotion TSX, and React Motion implementations with local imports and zero external CDN links, packaged in a responsive Vite, React, TypeScript, and Tailwind CSS architecture.

| | |
|---|---|
| Category | [Landing Pages & Product Launches](../../README.md#landing-pages--product-launches) |
| Site type | [Visual Generator](../../types/visual-asset.md) |
| Style | [Dark](../../styles/dark.md), [Aurora](../../styles/aurora.md), [Glass](../../styles/glass.md) |
| Effects | Generative / Canvas, Page Transitions, Tactile Sound |
| Stack | Vite 6 + React 19 + TypeScript + Tailwind CSS 4 + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Claude Code |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/prismatic-iris-lens-wipe-motion?case=68324888-a42f-43fe-a5a1-4ff7e893cac6&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/prismatic-iris-lens-wipe-motion/68324888-a42f-43fe-a5a1-4ff7e893cac6/shot_desktop.a85a6b30e7.webp" width="100%" alt="Prismatic Iris Lens Wipe Motion — Chromatic cinema scene wipe, built by Claude Opus 5.6 in Claude Code"></a><br>
<b>Chromatic cinema scene wipe</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Claude Code · <a href="https://vibefather.ai/templates/prismatic-iris-lens-wipe-motion?case=68324888-a42f-43fe-a5a1-4ff7e893cac6&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Optical studio brand name | PrismGate |
| `[SCENE_A_TITLE]` | Outgoing Scene A headline | AFTER DARK |
| `[SCENE_A_SUBTITLE]` | Outgoing Scene A subtitle | OPTICAL STUDY · REEL 01 |
| `[SCENE_B_TITLE]` | Incoming Scene B headline | PURE SPECTRUM |
| `[SCENE_B_SUBTITLE]` | Incoming Scene B subtitle | CHROMATIC PASS · REEL 02 |

## How to use it

1. Copy [prompt.md](prompt.md), or run `npx vibefather add prismatic-iris-lens-wipe-motion` in your project.
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A product launch team: set the brand name to the product, put the launch headline in Scene A and the reveal line in Scene B, then export a WebM loop for the hero.
- A motion designer building a reel opener: swap both scene titles for reel labels, keep the 9:16 vertical format and export a transparent PNG keyframe.
- A creative developer embedding a page transition: copy the React Motion or Remotion snippet, then set the refraction angle and blade count to match the site's palette.
- A music or event promoter: set Scene A to the event name and Scene B to the date-free tagline, turn on the glass chime and record a square loop for social posts.

## FAQ

### How do I export a 60fps video or a transparent PNG from the Prismatic Iris Lens Wipe Motion studio?
The Prismatic Iris Lens Wipe Motion studio records a real 60fps WebM loop from the live canvas with the Export WebM button, which shows a spectral progress bar while it captures. The PNG 2x button saves a crisp transparent snapshot at whatever frame you have scrubbed to. Both exports run entirely in the browser with no backend, and the Alpha format mode gives the snapshot a clean transparent background for compositing.

### Can I change the two headlines and subtitles that the lens wipe transitions between?
Yes. The parameter deck lets you edit the Scene A and Scene B headlines and subtitles directly, so the outgoing and incoming copy update on the canvas immediately. The same strings are used in the copied code snippets, and the studio brand name sets the exported file prefix. Keeping both scenes short and bold keeps the wipe readable at 16:9, 9:16 and 1:1 framing.

### Which transition modes can I switch between in the Prismatic Iris Lens Wipe Motion template?
The Prismatic Iris Lens Wipe Motion template offers three transition modes: the combined refraction blade plus polygonal iris, a pure diagonal wipe, and a pure polygonal iris aperture. You can also tune the refraction angle, spectral spread, blade count, duration and easing curves, and choose from curated optical spectrum palettes, so the same studio covers several different wipe looks.

### Is there a sound effect with the lens wipe, and does it play automatically?
The studio includes a Web Audio synthesizer that produces subtle glass-refraction sweeps and harmonic chimes as the wipe crosses the frame. It stays muted until you toggle it on with a click, so nothing plays unexpectedly on load. The mute control sits in the top instrument bar next to the format switcher and export buttons.

### What code does the Prismatic Iris Lens Wipe Motion template generate for my own project?
The code panel converts your active studio settings into copyable HTML plus GSAP, Remotion TSX and React Motion implementations. Each snippet uses local imports with no external CDN links, so it can drop into an existing project. The snippets reflect the scene copy, transition mode, angle, spread, blade count and duration you have set in the parameter deck.

### How do I build a prismatic iris lens wipe motion website template with AI?
Copy the prompt from this page or run npx vibefather add prismatic-iris-lens-wipe-motion, replace [BRAND], [SCENE_A_TITLE], [SCENE_A_SUBTITLE] and [SCENE_B_TITLE] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the Prismatic Iris Lens Wipe Motion website template demo?
The Chromatic cinema scene wipe case was built by Claude Opus 5.6 in Claude Code. Each build used the published prompt with nothing added.

### What tech stack and pages does the Prismatic Iris Lens Wipe Motion website template use?
Prismatic Iris Lens Wipe Motion is a single-page website template tailored for product launches and showcasing work, built with React and Tailwind CSS and generative / canvas, page transitions and tactile sound. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the Prismatic Iris Lens Wipe Motion website template for a client or a business?
The Prismatic Iris Lens Wipe Motion website template prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the Prismatic Iris Lens Wipe Motion website template work on mobile?
Yes. Every Prismatic Iris Lens Wipe Motion build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More Landing Pages & Product Launches](../../README.md#landing-pages--product-launches) · [Prismatic Iris Lens Wipe Motion on VibeFather](https://vibefather.ai/templates/prismatic-iris-lens-wipe-motion?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
