# Viral Word Pop Caption FX

> High-retention kinetic karaoke captions with elastic spring word pops, vibrant highlight pills, and 60fps WebM export.

<a href="https://vibefather.ai/motion/viral-word-pop-caption-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/viral-word-pop-caption-fx/e1e48424-f4c4-4bac-a984-8fbda501ab26/webp.cf73b35c2c.webp" width="100%" alt="Viral Word Pop Caption FX — Kinetic Word Pop Karaoke Caption Motion FX built by Claude Opus 5.6"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/motion/viral-word-pop-caption-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Viral Word Pop Caption FX is a deterministic 60fps short-form kinetic caption engine designed for creators, founders, and editors building high-retention Reels, Shorts, YouTube hooks, and product launch clips. Set on a pure full-viewport tonal-expressive studio stage with zero distracting chrome, the Canvas 2D typography renderer delivers punchy word-by-word karaoke choreography: each active word launches upward with calibrated elastic spring overshoot inside a subtly tilted, vibrant highlight pill, backed by thick ink contour strokes, crisp hard-offset shadows, and subtle rhythmic beat pulses that guarantee instant legibility over any footage. Right at timestamp zero, the opening three-word hook sits at peak highlight impact so still thumbnails and first paint look immediately electric on both widescreen desktop and vertical 390px mobile viewports. Dynamic canvas text measurement and automatic line wrapping ensure heavy display glyphs and highlight pills never overlap or clip on narrow screens. Creators can switch seamlessly between 16:9 widescreen, 9:16 vertical reel, and 1:1 square framing as well as Tonal Studio, Transparent Alpha Grid, Chroma Green, and Light Editorial backdrops for drop-in NLE compositing. Playback transport, timeline scrubbing, live editable transcript input, caption style presets, BPM pacing, palette controls, optional Web Audio tactile pop clicks, offline 60fps WebM and 2x PNG export, and copyable Web, HyperFrames, and Remotion code all fold neatly into a floating bottom-right pill.

| | |
|---|---|
| Asset kind | [60fps Motion & Video Effect](../README.md) |
| Style | Dynamic Tonal Pill UI, Playful, Dark |
| Effects | Text Animation, Micro-interactions, Tactile Sound |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Claude Code |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/motion/viral-word-pop-caption-fx?case=e1e48424-f4c4-4bac-a984-8fbda501ab26&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/viral-word-pop-caption-fx/e1e48424-f4c4-4bac-a984-8fbda501ab26/shot_desktop.9df7d2ae7f.webp" width="100%" alt="Viral Word Pop Caption FX — Product launch viral hook, built by Claude Opus 5.6 in Claude Code"></a><br>
<b>Product launch viral hook</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Claude Code · <a href="https://vibefather.ai/motion/viral-word-pop-caption-fx?case=e1e48424-f4c4-4bac-a984-8fbda501ab26&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Creator or channel name | Kinetix Audio |
| `[TRANSCRIPT]` | Pipe-separated caption phrases | SHIP YOUR LAUNCH \| FASTER THAN LIGHT \| SIXTY FRAMES PURE \| ZERO TIMELINE PAIN |
| `[HIGHLIGHT_COLOR]` | Active word highlight pill hex | #C8FF2E |
| `[SECONDARY_ACCENT]` | Tonal aura secondary accent hex | #FF3D7F |

## How to use it

1. Open the [live 60fps stage](https://vibefather.ai/motion/viral-word-pop-caption-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) to edit text, colors and speed, then export watermark-free 60fps WebM video or 2x PNG frames locally.
2. Copy [prompt.md](prompt.md) (or run `npx vibefather add viral-word-pop-caption-fx`) and grab ready-to-use HyperFrames, Remotion and Web snippets on the [motion page](https://vibefather.ai/motion/viral-word-pop-caption-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto).
3. Swap the `[VARIABLES]` and drop it into your product video or website.

## Make it yours

- A podcast editor: set [TRANSCRIPT] to your sharpest quote lines, keep the 9:16 Vertical Reel framing and export WebM to drop over the host footage.
- A startup founder launching a product: replace the default phrases with your launch hook, set [BRAND] to the company name and export a 2x PNG as the thumbnail.
- A fitness coach posting daily clips: raise the BPM toward the top of the range for faster word pops and switch to Chroma Key Green for keying.
- A motion designer building a caption pack: use Transparent Alpha Grid, export WebM overlays and copy the Remotion code to reuse the same spring pops in other edits.

## FAQ

### How do I put my own script into the Viral Word Pop Caption FX template?
The Viral Word Pop Caption FX template reads its captions from a transcript setting made of pipe-separated phrases. Each phrase holds two to four punchy words, so you can paste your hook, product name or call to action and the engine times every word automatically across the five-point-six second loop. The default transcript is set by the [TRANSCRIPT] variable, and the same text can be edited live inside the floating control drawer.

### Can I export the kinetic captions as a video file or PNG for my editor?
The Viral Word Pop Caption FX template exports an offline 60fps WebM clip and a 2x PNG still straight from the browser, with no upload or account needed. Switch the backdrop to Transparent Alpha Grid for a clean overlay with true alpha, or to Chroma Key Green for keying in your editor. The 2x PNG is useful as a thumbnail, since the opening phrase is already at peak highlight impact.

### What aspect ratios and backdrops does the caption studio support?
The Viral Word Pop Caption FX template frames captions in Full Viewport, 9:16 Vertical Reel, 16:9 Widescreen and 1:1 Square modes, each centered with a subtle guide frame. Backdrops include Tonal Studio, Transparent Alpha Grid, Chroma Key Green and Warm Light Paper. Switching framing or backdrop from the bottom-right drawer keeps the same transcript, pacing and highlight colours, so one script can be exported for Reels, Shorts and square posts.

### How do I change the highlight colour and pacing of the word pops?
Two variables control the look: [HIGHLIGHT_COLOR] sets the active word pill, defaulting to Electric Lime Pop, and [SECONDARY_ACCENT] sets the coral-magenta aura, alternate emphasis and burst ticks. Pacing is set by a BPM control ranging from 90 to 165, which spreads the transcript words evenly across the loop. The drawer also exposes caption style presets and an optional Web Audio pop click for tactile feedback.

### Is the Viral Word Pop Caption FX prompt free to use, and can I copy the animation code?
The Viral Word Pop Caption FX prompt and its DESIGN.md are free for personal, non-commercial use under CC BY-NC 4.0, while commercial and client work needs Pro. The studio also generates copyable Web, HyperFrames and Remotion code for the caption block, so you can drop the same word-pop motion into your own project. The [BRAND] variable sets the creator name shown in the code export metadata and document title.

### How do I export 60fps video or code from Viral Word Pop Caption FX?
Customize the text, palette, and timing directly in the live Viral Word Pop Caption FX stage above to export watermark-free 60fps WebM video or crisp PNG frames locally. Developers can also copy the HyperFrames (HTML+GSAP), Remotion TSX, or Web snippets right below.

### Can my AI coding agent assemble Viral Word Pop Caption FX into a full video automatically?
Yes. Connect VibeFather's remote MCP server or Agent Skill in Claude Code or Cursor, then ask your agent to pull viral-word-pop-caption-fx and compose it with your other scenes in HyperFrames, Remotion, or a React web app.

### Can I use Viral Word Pop Caption FX in YouTube videos, product demos, or commercial apps?
Viral Word Pop Caption FX is free to preview, customize, and use in personal non-commercial projects under CC BY-NC 4.0. Commercial campaigns, client videos, and commercial software products are covered by VibeFather Pro.

---

[← All assets](../../README.md) · [All motion effects](../README.md) · [Viral Word Pop Caption FX on VibeFather](https://vibefather.ai/motion/viral-word-pop-caption-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
