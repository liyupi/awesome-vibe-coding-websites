# Film Burn Halftone Transition FX <sup>PRO</sup>

> 60fps 35mm amber-crimson film burn & halftone dissolve transition with alpha-key WebM & 2x PNG export.

<a href="https://vibefather.ai/motion/film-burn-halftone-transition-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/film-burn-halftone-transition-fx/d650dabb-35ba-4429-8698-bf814667c293/webp.550475cb63.webp" width="100%" alt="Film Burn Halftone Transition FX — 60fps 35mm Film Burn Halftone Transition built by Claude Opus 5.6"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/motion/film-burn-halftone-transition-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Film Burn Halftone Transition FX is an analog-cinema 60fps deterministic transition studio crafted for film editors, product launch directors, and motion designers. Centered on a minimalist darkroom stage free of distracting headers or sidebars, the high-DPI HTML5 Canvas 2D renderer combines organic 35mm amber-crimson light-leak film burns with a razor-crisp procedural halftone dot-matrix dissolve and subtle sprocket-gate micro-jitter to bridge two customizable editorial showcase plates. By compositing offscreen Scene A (midnight-indigo noir typography with precision optical rings) and Scene B (warm archival ivory typography with deep sepia studio geometry) through an angled circular halftone matrix mask, every pixel transitions crisply without muddy double-text overlap while feathered multi-lobe tungsten and crimson optical flares wash across the moving seam and sprocket rails. Switching to Transparent Alpha-Key mode isolates the glowing 35mm light leak, halftone dissolve matte, and sprocket flare over a true transparency checkerboard so editors can export watermark-free 60fps alpha-channel WebM overlays or crisp 2x PNG stills directly into any video timeline. Driven by an exported renderAt(ctx, width, height, tSeconds, config) renderer mirrored on window.__VF_RENDER_AT__(t), the seamless 6-second loop opens at its dramatic mid-dissolve hero peak frame and adapts cleanly across 16:9 widescreen and 9:16 vertical reel layouts on both 1440px desktop and 390px mobile. One compact bottom-right floating control pill marked with data-vf-stage-chrome houses playback scrubbing, aspect toggle, and a collapsible Studio drawer for plate copy, transition curve presets, burn intensity, alpha-key mode, local exports, and live-synced Web, HyperFrames, and Remotion code.

| | |
|---|---|
| Asset kind | [60fps Motion & Video Effect](../README.md) |
| Style | Cinematic, Editorial, Dark |
| Effects | Page Transitions, Generative / Canvas, Text Animation |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Claude Code |
| Access | Pro — brief, stack and variables are public; [full prompt & source with VibeFather Pro](https://vibefather.ai/motion/film-burn-halftone-transition-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/motion/film-burn-halftone-transition-fx?case=d650dabb-35ba-4429-8698-bf814667c293&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/film-burn-halftone-transition-fx/d650dabb-35ba-4429-8698-bf814667c293/shot_desktop.3909416da8.webp" width="100%" alt="Film Burn Halftone Transition FX — Solaris 35mm amber-crimson dissolve, built by Claude Opus 5.6 in Claude Code"></a><br>
<b>Solaris 35mm amber-crimson dissolve</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Claude Code · <a href="https://vibefather.ai/motion/film-burn-halftone-transition-fx?case=d650dabb-35ba-4429-8698-bf814667c293&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Fictional film studio or editorial label | SOLARIS FILM LAB |
| `[PLATE_A_TITLE]` | Scene A editorial plate headline | NIGHT EDITION |
| `[PLATE_B_TITLE]` | Scene B editorial plate headline | GOLDEN HOUR |
| `[STOCK_CODE]` | 35mm film-gate edge stamp | 35MM · TUNGSTEN 400 |
| `[BURN_ACCENT]` | Primary 35mm light-leak flare hex | #F59E0B |

## How to use it

1. Open the [live 60fps stage](https://vibefather.ai/motion/film-burn-halftone-transition-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) to edit text, colors and speed, then export watermark-free 60fps WebM video or 2x PNG frames locally.
2. Get the full prompt, runnable source and HyperFrames / Remotion / Web snippets on the [motion page](https://vibefather.ai/motion/film-burn-halftone-transition-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) (VibeFather Pro).
3. Swap the `[VARIABLES]` and drop it into your product video or website.

## Make it yours

- A product launch video team: set [BRAND] to your studio, [PLATE_A_TITLE] and [PLATE_B_TITLE] to your before-and-after headlines, and export an alpha-key WebM to cut between feature shots.
- A vertical reel creator: flip the aspect toggle to 9:16, shorten the plate titles to two words, and use the whip-snap curve so the burn lands on the beat of a short-form edit.
- An independent filmmaker promoting a screening: set [STOCK_CODE] to your film's edge notation, choose Solar Copper as [BURN_ACCENT], and export 2x PNG stills for a title card and poster.
- A motion design studio pitching a brand film: set [BRAND] to the client, use the slow-melt curve with bold halftone dots, and hand over the synced Remotion code for their timeline.

## FAQ

### Can I export the film burn transition with a transparent background for a video editor?
Yes. Switch the Film Burn Halftone Transition FX studio to Transparent Alpha-Key mode and the canvas clears to true transparent pixels, rendering only the amber-crimson light-leak flares, the halftone dissolve matte, sprocket gate flashes and subtle grain. From there you export watermark-free 60fps WebM overlays or 2x PNG stills that drop straight onto a timeline. On screen the transparency sits over a dark checkerboard so you can judge the edges before exporting.

### What can I customize in the Film Burn Halftone Transition FX studio drawer?
The collapsible Studio drawer holds the plate copy and look controls: set [BRAND], [PLATE_A_TITLE], [PLATE_B_TITLE] and the [STOCK_CODE] edge stamp, pick [BURN_ACCENT] from four emulsion palettes (Tungsten Amber, Halation Crimson, Solar Copper, Rose Emulsion), choose a transition curve such as whip-snap or slow-melt, set burn intensity, halftone dot density (fine, medium or bold), aspect ratio and alpha-key mode. Every change updates the live canvas and the synced code.

### How do I get the film burn effect into a Remotion or HyperFrames composition?
The Film Burn Halftone Transition FX studio generates live-synced code in three formats inside the Studio drawer: a standalone HTML5 Canvas script for the web, a deterministic six-second HyperFrames loop, and a 60fps Remotion composition. Each generator mirrors the parameters you set on screen, so your plate titles, burn accent, curve and dot density carry over. Copy the snippet into your project and the transition renders identically without any external network requests.

### Does the halftone dissolve loop cleanly, and can I scrub to a specific frame?
The Film Burn Halftone Transition FX renderer is deterministic over a six-second loop with no random calls, so every playback produces the same frames. The floating control pill lets you scrub to any point, and the page opens on the dramatic mid-dissolve peak so you see the hero frame immediately. Sprocket gate micro-jitter only fires during peak burn sweeps, so static holds stay steady while you inspect a frame.

### Will the plate titles stay readable while the film burn passes over them?
Yes. The Film Burn Halftone Transition FX template composites Scene B over Scene A through an angled halftone dot-matrix mask, so the two plates never double-print over each other. The amber-crimson light leak is capped at mid-frame luminance so both the midnight-indigo Night Edition plate and the archival-ivory Golden Hour plate keep their typography legible on every frame, and the sprocket rails stay inset from the text on both 16:9 and 9:16.

### How do I export 60fps video or code from Film Burn Halftone Transition FX?
Customize the text, palette, and timing directly in the live Film Burn Halftone Transition FX stage above to export watermark-free 60fps WebM video or crisp PNG frames locally. Developers can also copy the HyperFrames (HTML+GSAP), Remotion TSX, or Web snippets right below.

### Can my AI coding agent assemble Film Burn Halftone Transition FX into a full video automatically?
Yes. Connect VibeFather's remote MCP server or Agent Skill in Claude Code or Cursor, then ask your agent to pull film-burn-halftone-transition-fx and compose it with your other scenes in HyperFrames, Remotion, or a React web app.

### What is included with VibeFather Pro for Film Burn Halftone Transition FX?
The interactive preview and DESIGN.md palette are free to inspect. VibeFather Pro unlocks the full generation prompt, complete runnable source code, private shadcn Registry access, and commercial video/web distribution rights.

---

[← All assets](../../README.md) · [All motion effects](../README.md) · [Film Burn Halftone Transition FX on VibeFather](https://vibefather.ai/motion/film-burn-halftone-transition-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
