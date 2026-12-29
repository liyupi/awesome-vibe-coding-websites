# Whip Pan Speed Ramp Transition FX <sup>PRO</sup>

> Cinema-grade directional whip-pan speed ramp transition studio with shutter blur, whoosh audio, and 60fps WebM export.

<a href="https://vibefather.ai/motion/whip-pan-speed-ramp-transition-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/whip-pan-speed-ramp-transition-fx/0e4fcd06-6384-4b22-b94f-f6f38ecc0597/webp.e2b2e730b2.webp" width="100%" alt="Whip Pan Speed Ramp Transition FX — Directional Whip Pan Speed Ramp Motion FX built by Claude Opus 5.6"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/motion/whip-pan-speed-ramp-transition-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Whip Pan Speed Ramp Transition FX is a deterministic 60fps motion studio built for fashion lookbooks, launch trailers, and high-energy product reels. Centered on a pure full-viewport studio stage with zero surrounding chrome, the canvas cycles through three contrasting runway editorial scenes linked by physically modeled directional whip-pan speed ramps. Each transition accelerates along an asymmetric S-curve velocity profile, applying multi-sample directional shutter motion blur, subtle lens-punch zoom compression, and calibrated cyan-red chromatic edge shear at peak velocity before snapping cleanly into the incoming editorial composition. On initial load at timestamp zero, the primary lookbook frame renders immediately in high contrast with kinetic trailing edge echoes so first paint and still captures communicate motion authority right away. Every timing frame is driven deterministically through a global render hook for pixel-accurate scrubbing, offline 60fps WebM recording, and crisp 2x PNG snapshot exports directly in the browser without servers or watermarks. Optional Web Audio synthesis generates realistic bandpass-filtered directional whooshes and sub-bass arrival hits once enabled by the user. All interactive controls—including playback transport, timeline scrubbing, horizontal and vertical whip presets, shutter angle, ramp aggressiveness, live scene headline editing, palette swaps, aspect ratio framing, and copyable Web, HyperFrames, and Remotion code snippets—live inside a minimal floating bottom-right chrome pill that stays completely out of the way until opened.

| | |
|---|---|
| Asset kind | [60fps Motion & Video Effect](../README.md) |
| Style | High-Fashion Lookbook, Editorial, Dark |
| Effects | Page Transitions, Micro-interactions, Tactile Sound |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Claude Code |
| Access | Pro — brief, stack and variables are public; [full prompt & source with VibeFather Pro](https://vibefather.ai/motion/whip-pan-speed-ramp-transition-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/motion/whip-pan-speed-ramp-transition-fx?case=0e4fcd06-6384-4b22-b94f-f6f38ecc0597&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/whip-pan-speed-ramp-transition-fx/0e4fcd06-6384-4b22-b94f-f6f38ecc0597/shot_desktop.c74636070d.webp" width="100%" alt="Whip Pan Speed Ramp Transition FX — Runway fashion editorial, built by Claude Opus 5.6 in Claude Code"></a><br>
<b>Runway fashion editorial</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Claude Code · <a href="https://vibefather.ai/motion/whip-pan-speed-ramp-transition-fx?case=0e4fcd06-6384-4b22-b94f-f6f38ecc0597&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Editorial studio or label name | Maison Solis |
| `[SCENE_ONE_TITLE]` | Scene 1 display title | SILHOUETTE |
| `[SCENE_TWO_TITLE]` | Scene 2 display title | MONOLITH |
| `[SCENE_THREE_TITLE]` | Scene 3 display title | SCARLET CUT |
| `[ACCENT_COLOR]` | Primary editorial accent hex | #E63928 |

## How to use it

1. Open the [live 60fps stage](https://vibefather.ai/motion/whip-pan-speed-ramp-transition-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) to edit text, colors and speed, then export watermark-free 60fps WebM video or 2x PNG frames locally.
2. Get the full prompt, runnable source and HyperFrames / Remotion / Web snippets on the [motion page](https://vibefather.ai/motion/whip-pan-speed-ramp-transition-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) (VibeFather Pro).
3. Swap the `[VARIABLES]` and drop it into your product video or website.

## Make it yours

- A fashion label launching a seasonal lookbook: set [BRAND] to your house name, rewrite the three scene headlines around your collection, and swap [ACCENT_COLOR] for your house colour before exporting WebM reels.
- A product studio cutting a launch trailer: replace the runway scenes with three product shots, tighten ramp aggressiveness for a snappier cut, and export 2x PNG stills for social posts.
- A motion designer pitching to a client: keep the floating control pill closed during screen recording, adjust shutter angle and whip direction live, then hand over the Remotion snippet for the final edit.
- A creative director building a portfolio reel: use the vertical whip preset and a mobile aspect ratio, set [BRAND] to your studio, and export short 60fps WebM clips for each project page.

## FAQ

### Can I export the whip-pan transition as a video file straight from the browser?
Yes. The Whip Pan Speed Ramp Transition FX studio records offline 60fps WebM video and 2x PNG stills directly in the browser, with no server and no watermark. Playback transport and timeline scrubbing let you pick the exact frame range, and the export runs off the deterministic render hook so each frame lands where it should. The optional whoosh audio is synthesized in the browser via Web Audio and only plays once you enable it.

### How do I change the brand name and the three scene headlines in the lookbook?
The Whip Pan Speed Ramp Transition FX template exposes [BRAND], [SCENE_ONE_TITLE], [SCENE_TWO_TITLE], [SCENE_THREE_TITLE], [ACCENT_COLOR] and a credit line. Set [BRAND] to your label and swap the three uppercase headlines for your own scene names; the default set is SILHOUETTE, MONOLITH and SCARLET CUT. You can also edit scene headlines live inside the floating control pill, then copy the updated code snippet out.

### What do the shutter angle and ramp aggressiveness controls actually change?
Shutter angle sets how much directional motion blur is sampled across the whip-pan smear, so a wider angle gives a longer, softer streak. Ramp aggressiveness shapes the asymmetric S-curve velocity profile, which controls how hard the transition accelerates and how sharply it snaps into the incoming scene. Both sit in the floating bottom-right control pill alongside the horizontal and vertical whip presets, aspect ratio framing and palette swaps.

### Can I drop this whip-pan effect into Remotion or a HyperFrames pipeline?
The Whip Pan Speed Ramp Transition FX studio generates copyable Web, HyperFrames and Remotion code snippets from its control pill, so you can lift the same timing curve, shutter blur and chromatic edge shear into your own pipeline. The template itself is a single full-viewport stage built with React, TypeScript and Tailwind CSS, with all scene copy, palettes and snippet generators kept in one content file for swapping.

### What do I need to run this transition studio on my own machine?
Install the Whip Pan Speed Ramp Transition FX template with npx vibefather add whip-pan-speed-ramp-transition-fx, then run the build to produce static files. The project uses Vite, React, TypeScript and Tailwind CSS, bundles its fonts locally, and has no backend or external APIs. Because the output is static, it can be hosted from any subpath, and the 60fps stage renders on initial load at timestamp zero.

### How do I export 60fps video or code from Whip Pan Speed Ramp Transition FX?
Customize the text, palette, and timing directly in the live Whip Pan Speed Ramp Transition FX stage above to export watermark-free 60fps WebM video or crisp PNG frames locally. Developers can also copy the HyperFrames (HTML+GSAP), Remotion TSX, or Web snippets right below.

### Can my AI coding agent assemble Whip Pan Speed Ramp Transition FX into a full video automatically?
Yes. Connect VibeFather's remote MCP server or Agent Skill in Claude Code or Cursor, then ask your agent to pull whip-pan-speed-ramp-transition-fx and compose it with your other scenes in HyperFrames, Remotion, or a React web app.

### What is included with VibeFather Pro for Whip Pan Speed Ramp Transition FX?
The interactive preview and DESIGN.md palette are free to inspect. VibeFather Pro unlocks the full generation prompt, complete runnable source code, private shadcn Registry access, and commercial video/web distribution rights.

---

[← All assets](../../README.md) · [All motion effects](../README.md) · [Whip Pan Speed Ramp Transition FX on VibeFather](https://vibefather.ai/motion/whip-pan-speed-ramp-transition-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
