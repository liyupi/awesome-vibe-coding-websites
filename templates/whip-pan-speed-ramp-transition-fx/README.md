# Whip Pan Speed Ramp Transition FX <sup>PRO</sup>

> Cinema-grade directional whip-pan speed ramp transition studio with shutter blur, whoosh audio, and 60fps WebM export.

<a href="https://vibefather.ai/templates/whip-pan-speed-ramp-transition-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/whip-pan-speed-ramp-transition-fx/0e4fcd06-6384-4b22-b94f-f6f38ecc0597/webp.e2b2e730b2.webp" width="100%" alt="Whip Pan Speed Ramp Transition FX — Directional Whip Pan Speed Ramp Motion FX built by Claude Opus 5.6"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/whip-pan-speed-ramp-transition-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Whip Pan Speed Ramp Transition FX is a deterministic 60fps motion studio built for fashion lookbooks, launch trailers, and high-energy product reels. Centered on a pure full-viewport studio stage with zero surrounding chrome, the canvas cycles through three contrasting runway editorial scenes linked by physically modeled directional whip-pan speed ramps. Each transition accelerates along an asymmetric S-curve velocity profile, applying multi-sample directional shutter motion blur, subtle lens-punch zoom compression, and calibrated cyan-red chromatic edge shear at peak velocity before snapping cleanly into the incoming editorial composition. On initial load at timestamp zero, the primary lookbook frame renders immediately in high contrast with kinetic trailing edge echoes so first paint and still captures communicate motion authority right away. Every timing frame is driven deterministically through a global render hook for pixel-accurate scrubbing, offline 60fps WebM recording, and crisp 2x PNG snapshot exports directly in the browser without servers or watermarks. Optional Web Audio synthesis generates realistic bandpass-filtered directional whooshes and sub-bass arrival hits once enabled by the user. All interactive controls—including playback transport, timeline scrubbing, horizontal and vertical whip presets, shutter angle, ramp aggressiveness, live scene headline editing, palette swaps, aspect ratio framing, and copyable Web, HyperFrames, and Remotion code snippets—live inside a minimal floating bottom-right chrome pill that stays completely out of the way until opened.

| | |
|---|---|
| Category | [Landing Pages & Product Launches](../../README.md#landing-pages--product-launches) |
| Site type | [Visual Generator](../../types/visual-asset.md) |
| Style | [High-Fashion Lookbook](../../styles/runway-lookbook.md), [Editorial](../../styles/editorial.md), [Dark](../../styles/dark.md) |
| Effects | Page Transitions, Micro-interactions, Tactile Sound |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Claude Code |
| Access | Pro — brief, stack and variables are public; [full prompt with VibeFather Pro](https://vibefather.ai/templates/whip-pan-speed-ramp-transition-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/whip-pan-speed-ramp-transition-fx?case=0e4fcd06-6384-4b22-b94f-f6f38ecc0597&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/whip-pan-speed-ramp-transition-fx/0e4fcd06-6384-4b22-b94f-f6f38ecc0597/shot_desktop.c74636070d.webp" width="100%" alt="Whip Pan Speed Ramp Transition FX — Runway fashion editorial, built by Claude Opus 5.6 in Claude Code"></a><br>
<b>Runway fashion editorial</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Claude Code · <a href="https://vibefather.ai/templates/whip-pan-speed-ramp-transition-fx?case=0e4fcd06-6384-4b22-b94f-f6f38ecc0597&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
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

1. Get the full prompt on the [template page](https://vibefather.ai/templates/whip-pan-speed-ramp-transition-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) (VibeFather Pro), or read the public part in [prompt.md](prompt.md).
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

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

### How do I build a whip pan speed ramp transition FX website template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add whip-pan-speed-ramp-transition-fx, replace [BRAND], [SCENE_ONE_TITLE], [SCENE_TWO_TITLE] and [SCENE_THREE_TITLE] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the Whip Pan Speed Ramp Transition FX website template demo?
The Runway fashion editorial case was built by Claude Opus 5.6 in Claude Code. Each build used the published prompt with nothing added.

### What tech stack and pages does the Whip Pan Speed Ramp Transition FX website template use?
Whip Pan Speed Ramp Transition FX is a single-page website template tailored for product launches and showcasing work, built with React and Tailwind CSS and page transitions, micro-interactions and tactile sound. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the Whip Pan Speed Ramp Transition FX website template free to use?
Whip Pan Speed Ramp Transition FX is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the Whip Pan Speed Ramp Transition FX website template work on mobile?
Yes. Every Whip Pan Speed Ramp Transition FX build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More Landing Pages & Product Launches](../../README.md#landing-pages--product-launches) · [Whip Pan Speed Ramp Transition FX on VibeFather](https://vibefather.ai/templates/whip-pan-speed-ramp-transition-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
