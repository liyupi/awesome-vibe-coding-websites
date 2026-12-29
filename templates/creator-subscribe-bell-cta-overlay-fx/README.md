# Creator Subscribe Bell CTA Overlay FX

> 60fps frosted-glass subscribe pill, ringing bell physics, and odometer counter studio with WebM & PNG export.

<a href="https://vibefather.ai/templates/creator-subscribe-bell-cta-overlay-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/creator-subscribe-bell-cta-overlay-fx/e98bc048-5ac2-42e6-ba6d-7bdf8203facd/webp.1f13cef19f.webp" width="100%" alt="Creator Subscribe Bell CTA Overlay FX — 60fps Subscribe &amp; Bell CTA Motion Overlay built by Claude Opus 5.6"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/creator-subscribe-bell-cta-overlay-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Creator Subscribe Bell CTA Overlay FX is a standalone 60fps motion graphics studio built for video creators, educators, documentary producers, and motion designers who want a sharp lower-third call-to-action without relying on proprietary desktop editors or trademarked platform marks. Centered on a full-viewport studio canvas, a deterministic timeline engine drives every frame through a pure render function: a frosted-glass creator card rises with a specular sheen sweep, a sleek vector cursor glides along a cubic Bezier curve to depress the Subscribe pill, a seeded radial confetti burst erupts as the button morphs into Subscribed with a hand-drawn checkmark, and a mechanical tabular odometer rolls the subscriber tally upward by one. Immediately afterward, a notification bell expands into view, triggers a damped-pendulum physics swing with clapper lag and concentric acoustic ripple rings, and finishes with an interactive appreciation counter pulse. Three surface presets—Frosted Glass, Matte Obsidian, and Clean Porcelain—pair with Studio Solid, Transparent Alpha checkerboard, and Chroma Green backdrops so editors can preview alpha edges before exporting. Every click, chime, and pop is synthesized locally through the Web Audio API with an instant mute toggle. A minimal corner dock keeps playback scrubbing, live channel customization, 60fps WebM and 2x PNG local export, and copyable Web, HyperFrames, and Remotion integration snippets neatly out of the way. Swap the brand name, handle, counts, and accent color to match any creator identity in seconds.

| | |
|---|---|
| Category | [Landing Pages & Product Launches](../../README.md#landing-pages--product-launches) |
| Site type | [Visual Generator](../../types/visual-asset.md) |
| Style | [Glass](../../styles/glass.md), [Minimal](../../styles/minimal.md), [Dynamic Tonal Pill UI](../../styles/tonal-expressive.md) |
| Effects | Micro-interactions, Cursor Effects, Tactile Sound |
| Stack | Vite 5 + React 18 + TypeScript + Canvas 2D + Tailwind CSS 3.4 + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Claude Code |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/creator-subscribe-bell-cta-overlay-fx?case=e98bc048-5ac2-42e6-ba6d-7bdf8203facd&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/creator-subscribe-bell-cta-overlay-fx/e98bc048-5ac2-42e6-ba6d-7bdf8203facd/shot_desktop.7744802730.webp" width="100%" alt="Creator Subscribe Bell CTA Overlay FX — Design studio channel, built by Claude Opus 5.6 in Claude Code"></a><br>
<b>Design studio channel</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Claude Code · <a href="https://vibefather.ai/templates/creator-subscribe-bell-cta-overlay-fx?case=e98bc048-5ac2-42e6-ba6d-7bdf8203facd&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Creator or channel name | Atelier Kova |
| `[HANDLE]` | Creator handle | @atelierkova |
| `[SUBSCRIBERS]` | Starting subscriber count | 248919 |
| `[LIKES]` | Starting appreciation count | 14208 |
| `[ACCENT_HEX]` | Primary CTA accent hex | #FF4D5A |

## How to use it

1. Copy [prompt.md](prompt.md), or run `npx vibefather add creator-subscribe-bell-cta-overlay-fx` in your project.
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A documentary producer: set [BRAND] to your studio name, [HANDLE] to your channel, and export the Chroma Green backdrop for keying in your edit.
- An educator running a course channel: raise [SUBSCRIBERS] and [LIKES] to your real counts and set [ACCENT_HEX] to your school color.
- A podcast producer: use the Frosted Glass surface preset with Clean Porcelain if your footage is dark, and keep the appreciation pill for episode likes.
- A motion designer delivering client work: swap [BRAND] and [HANDLE] per client, then copy the Remotion snippet so their team can re-render it.

## FAQ

### Can I export the subscribe and bell animation as a transparent video for my video editor?
The Creator Subscribe Bell CTA Overlay FX exports a 60fps WebM through the browser's MediaRecorder, and the Transparent Alpha backdrop shows a checkerboard so you can check the alpha edges before you export. Chroma Green #00B140 is the other keying option. The 2x PNG snapshot renders at 3840x2160 and honors transparency when Alpha is selected, so you can grab a single frame as a still.

### How do I change the channel name, handle and subscriber count in the overlay?
The Creator Subscribe Bell CTA Overlay FX takes five variables: [BRAND] sets the creator name and derives the geometric monogram avatar, [HANDLE] appears beside the rolling counter, [SUBSCRIBERS] is the starting tally that rolls up by one on the click beat, [LIKES] is the starting appreciation count, and [ACCENT_HEX] drives the Subscribe fill, press ripple and confetti. Change them in the live corner dock or in the content file.

### Does the overlay make sound, and can I mute it?
The Creator Subscribe Bell CTA Overlay FX synthesizes its own foley locally with the Web Audio API, so there are no audio files to manage. A click plays on the Subscribe press, a dual-harmonic chime on the bell, and a soft pop on the appreciation counter. Audio unlocks only after you interact with the page, and the corner dock has an instant mute toggle.

### Is the Creator Subscribe Bell CTA Overlay FX free to use?
The Creator Subscribe Bell CTA Overlay FX is a free template on VibeFather. Its prompt and DESIGN.md are free for personal, non-commercial use under CC BY-NC 4.0. Commercial or client work needs Pro, which also unlocks the full prompt and the source code of the demos. The template ships as one page and includes no platform logos or watermarks.

### Can I drop the exported animation into Remotion or another video pipeline?
The Creator Subscribe Bell CTA Overlay FX includes copyable Web, HyperFrames and Remotion integration snippets in the corner dock. The motion is a pure deterministic timeline driven by time in seconds, so live playback, scrubbing and export produce identical frames. That makes the 6-second, 360-frame sequence safe to reproduce frame by frame inside a Remotion composition or a HyperFrames render.

### How do I build a creator subscribe bell CTA overlay FX website template with AI?
Copy the prompt from this page or run npx vibefather add creator-subscribe-bell-cta-overlay-fx, replace [BRAND], [HANDLE], [SUBSCRIBERS] and [LIKES] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the Creator Subscribe Bell CTA Overlay FX website template demo?
The Design studio channel case was built by Claude Opus 5.6 in Claude Code. Each build used the published prompt with nothing added.

### What tech stack and pages does the Creator Subscribe Bell CTA Overlay FX website template use?
Creator Subscribe Bell CTA Overlay FX is a single-page website template tailored for personal branding and product launches, built with React and Tailwind CSS and micro-interactions, cursor effects and tactile sound. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the Creator Subscribe Bell CTA Overlay FX website template for a client or a business?
The Creator Subscribe Bell CTA Overlay FX website template prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the Creator Subscribe Bell CTA Overlay FX website template work on mobile?
Yes. Every Creator Subscribe Bell CTA Overlay FX build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More Landing Pages & Product Launches](../../README.md#landing-pages--product-launches) · [Creator Subscribe Bell CTA Overlay FX on VibeFather](https://vibefather.ai/templates/creator-subscribe-bell-cta-overlay-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
