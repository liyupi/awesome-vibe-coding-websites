# Prismatic Iris Lens Wipe Motion

> Chromatic diagonal iris lens wipe studio with 60fps refraction blade, WebM export, and multi-engine code.

<a href="https://vibefather.ai/motion/prismatic-iris-lens-wipe-motion?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/prismatic-iris-lens-wipe-motion/68324888-a42f-43fe-a5a1-4ff7e893cac6/webp.f98bd80d23.webp" width="100%" alt="Prismatic Iris Lens Wipe Motion — Chromatic Diagonal Lens Wipe Motion Tool built by Claude Opus 5.6"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/motion/prismatic-iris-lens-wipe-motion?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Prismatic Iris Lens Wipe Motion is a standalone 60fps browser motion studio built around a single cinematic optical transition: a luminous chromatic refraction blade and expanding polygonal iris aperture sweeping cleanly between two customizable typographic scenes. Created for video editors, motion designers, creators, and creative engineers, the studio opens directly into a centered cinema stage looping at locked 60fps with instant toggles for 16:9 widescreen, 9:16 vertical, 1:1 square, and transparent alpha checkerboard framing. A deterministic normalized clock from 0 to 1 powers every optical layer—RGB spectral dispersion offsets, diagonal caustic flares, polygonal iris blades, and anamorphic bokeh orbs—ensuring frame-accurate scrubbing, single-frame stepping, playback rate control, and seamless looping. Alongside the viewport, an intuitive parameter deck lets users edit Scene A and Scene B headlines and subtitles, switch transition modes between combined blade-plus-iris, pure diagonal wipe, or pure polygonal iris, tune refraction angle, spectral spread, blade count, duration, easing curves, and choose from curated optical spectrum palettes. An optional Web Audio synthesizer crafts subtle glass-refraction sweeps and harmonic chimes on wipe crossings while remaining muted until toggled by user gesture. Production outputs work completely offline: export a real 60fps WebM loop via canvas captureStream and MediaRecorder, or download a crisp 2x transparent PNG snapshot at any scrubbed frame. The companion code panel converts active settings into clean, copyable HTML plus GSAP, Remotion TSX, and React Motion implementations with local imports and zero external CDN links, packaged in a responsive Vite, React, TypeScript, and Tailwind CSS architecture.

| | |
|---|---|
| Asset kind | [60fps Motion & Video Effect](../README.md) |
| Style | Dark, Aurora, Glass |
| Effects | Generative / Canvas, Page Transitions, Tactile Sound |
| Stack | Vite 6 + React 19 + TypeScript + Tailwind CSS 4 + lucide-react |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Claude Code |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/motion/prismatic-iris-lens-wipe-motion?case=68324888-a42f-43fe-a5a1-4ff7e893cac6&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/prismatic-iris-lens-wipe-motion/68324888-a42f-43fe-a5a1-4ff7e893cac6/shot_desktop.a85a6b30e7.webp" width="100%" alt="Prismatic Iris Lens Wipe Motion — Chromatic cinema scene wipe, built by Claude Opus 5.6 in Claude Code"></a><br>
<b>Chromatic cinema scene wipe</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Claude Code · <a href="https://vibefather.ai/motion/prismatic-iris-lens-wipe-motion?case=68324888-a42f-43fe-a5a1-4ff7e893cac6&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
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

1. Open the [live 60fps stage](https://vibefather.ai/motion/prismatic-iris-lens-wipe-motion?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) to edit text, colors and speed, then export watermark-free 60fps WebM video or 2x PNG frames locally.
2. Copy [prompt.md](prompt.md) (or run `npx vibefather add prismatic-iris-lens-wipe-motion`) and grab ready-to-use HyperFrames, Remotion and Web snippets on the [motion page](https://vibefather.ai/motion/prismatic-iris-lens-wipe-motion?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto).
3. Swap the `[VARIABLES]` and drop it into your product video or website.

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

### How do I export 60fps video or code from Prismatic Iris Lens Wipe Motion?
Customize the text, palette, and timing directly in the live Prismatic Iris Lens Wipe Motion stage above to export watermark-free 60fps WebM video or crisp PNG frames locally. Developers can also copy the HyperFrames (HTML+GSAP), Remotion TSX, or Web snippets right below.

### Can my AI coding agent assemble Prismatic Iris Lens Wipe Motion into a full video automatically?
Yes. Connect VibeFather's remote MCP server or Agent Skill in Claude Code or Cursor, then ask your agent to pull prismatic-iris-lens-wipe-motion and compose it with your other scenes in HyperFrames, Remotion, or a React web app.

### Can I use Prismatic Iris Lens Wipe Motion in YouTube videos, product demos, or commercial apps?
Prismatic Iris Lens Wipe Motion is free to preview, customize, and use in personal non-commercial projects under CC BY-NC 4.0. Commercial campaigns, client videos, and commercial software products are covered by VibeFather Pro.

---

[← All assets](../../README.md) · [All motion effects](../README.md) · [Prismatic Iris Lens Wipe Motion on VibeFather](https://vibefather.ai/motion/prismatic-iris-lens-wipe-motion?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
