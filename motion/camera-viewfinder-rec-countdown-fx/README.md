# Camera Viewfinder REC Countdown FX <sup>PRO</sup>

> 60fps cinema optical viewfinder HUD and 3-2-1 rack-focus REC countdown studio with Web Audio shutter and WebM export.

<a href="https://vibefather.ai/motion/camera-viewfinder-rec-countdown-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/camera-viewfinder-rec-countdown-fx/821d78a7-31f6-4c90-9ef8-25990b513fdd/webp.705d3017bf.webp" width="100%" alt="Camera Viewfinder REC Countdown FX — 60fps Cinema Viewfinder HUD &amp; REC Opener built by Claude Opus 5.6"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/motion/camera-viewfinder-rec-countdown-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Camera Viewfinder REC Countdown FX is a full-viewport 60fps cinema monitor and optical viewfinder studio built for motion designers, video editors, indie filmmakers, and product teams creating punchy title openers and launch teasers. Rendered deterministically on HTML5 Canvas 2D with a pure renderAt(t) timeline, every frame combines matte obsidian optics, crisp white reticle hairlines, safe-area framing guides, a tracking emerald autofocus lock box, a blinking crimson REC tally indicator, live SMPTE clip timecode, an animated EV exposure needle, stereo VU meters, and procedural organic film grain. Across its six-second loop, the sequence calibrates framing brackets, locks focus onto the center reticle, runs a dramatic 3-2-1 rack-focus countdown with synthetic optical blur pulses, snaps through a twin-blade mechanical shutter blackout with procedural Web Audio sound synthesis, and resolves cleanly into a customizable cinema title card. An unobtrusive floating playback bar lets you scrub to any frame, toggle audio, or replay on demand, while compact corner controls open drawers to edit the main title, subtitle, optical brand slate, lens focal readout, shutter angle, ISO, aspect mask, LUT color tint, and film grain. Export any paused frame as a crisp 2x PNG or record a full watermark-free 60fps WebM clip directly in the browser with zero external servers. A built-in code drawer generates ready-to-copy Web Canvas, HyperFrames, and Remotion snippets synchronized with your live parameter settings so you can drop the opener straight into web sites or programmatic video pipelines.

| | |
|---|---|
| Asset kind | [60fps Motion & Video Effect](../README.md) |
| Style | Industrial, Monochrome, Dark |
| Effects | Generative / Canvas, Tactile Sound, Text Animation |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Claude Code |
| Access | Pro — brief, stack and variables are public; [full prompt & source with VibeFather Pro](https://vibefather.ai/motion/camera-viewfinder-rec-countdown-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/motion/camera-viewfinder-rec-countdown-fx?case=821d78a7-31f6-4c90-9ef8-25990b513fdd&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/camera-viewfinder-rec-countdown-fx/821d78a7-31f6-4c90-9ef8-25990b513fdd/shot_desktop.5d5ff6b641.webp" width="100%" alt="Camera Viewfinder REC Countdown FX — Cinema reel opener, built by Claude Opus 5.6 in Claude Code"></a><br>
<b>Cinema reel opener</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Claude Code · <a href="https://vibefather.ai/motion/camera-viewfinder-rec-countdown-fx?case=821d78a7-31f6-4c90-9ef8-25990b513fdd&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Optical slate brand | KESTREL OPTICS |
| `[TITLE_TEXT]` | Reveal title | FIRST LIGHT |
| `[SUBTITLE_TEXT]` | Reveal subtitle | REEL 04 · DIRECTOR CUT |
| `[LENS_READOUT]` | Lens telemetry readout | 50MM T1.4 ANAMORPHIC |
| `[CLIP_ID]` | Reel clip identifier | A004_C019 |

## How to use it

1. Open the [live 60fps stage](https://vibefather.ai/motion/camera-viewfinder-rec-countdown-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) to edit text, colors and speed, then export watermark-free 60fps WebM video or 2x PNG frames locally.
2. Get the full prompt, runnable source and HyperFrames / Remotion / Web snippets on the [motion page](https://vibefather.ai/motion/camera-viewfinder-rec-countdown-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) (VibeFather Pro).
3. Swap the `[VARIABLES]` and drop it into your product video or website.

## Make it yours

- A motion design studio: set [BRAND] to your house name, [TITLE_TEXT] to the reel title and [CLIP_ID] to your project code, then export a WebM opener for client reels.
- An indie filmmaker: change [LENS_READOUT] and [SUBTITLE_TEXT] to your film's format and cut, adjust the aspect mask and grain, and record a 60fps title card for trailers.
- A product marketing team: set [TITLE_TEXT] to the launch name and [BRAND] to the product line, then paste the Remotion snippet into your programmatic video pipeline.
- A creative developer portfolio: use the Web Canvas snippet as a full-viewport intro, with [BRAND] as your name and [SUBTITLE_TEXT] listing your discipline.

## FAQ

### How do I change the title and subtitle in the Camera Viewfinder REC Countdown FX title card?
The Camera Viewfinder REC Countdown FX template reads its reveal text from two variables: [TITLE_TEXT], the bold headline that appears after the 3-2-1 countdown and shutter blackout, and [SUBTITLE_TEXT], the monospaced line beneath it. You can edit both live from the corner drawers, and the WebM export, 2x PNG and generated code snippets all pick up the new values.

### Can I export the viewfinder countdown as a video clip without an editing suite?
Yes. The Camera Viewfinder REC Countdown FX template records a full 60fps WebM clip directly in the browser with no external servers, and you can pause on any frame and export it as a 2x PNG. The mechanical shutter sound is synthesized with Web Audio, so it plays during the live preview but is not baked into the recorded video file.

### How do I add the camera viewfinder countdown to a launch teaser in Remotion or HyperFrames?
The Camera Viewfinder REC Countdown FX template includes a code drawer that generates ready-to-copy Web Canvas, HyperFrames and Remotion snippets synchronized with your current settings. Set your [BRAND], [TITLE_TEXT], [LENS_READOUT] and [CLIP_ID] first, then copy the snippet for your pipeline so the opener matches the preview frame for frame.

### What can I customize in the camera HUD besides the title text?
The Camera Viewfinder REC Countdown FX template exposes the optical brand slate, lens focal readout, clip ID, shutter angle, ISO, aspect mask, LUT color tint and film grain. Changing these rewrites the viewfinder defaults and the generated code snippets, so the emerald autofocus box, crimson REC tally, timecode and VU meters stay consistent across preview, PNG and WebM export.

### Can I use the Camera Viewfinder REC Countdown FX template for a client video project?
Commercial and client work needs a VibeFather Pro membership, and the Camera Viewfinder REC Countdown FX template is a Pro template: its brief, stack and variables are public, the full prompt and demo source code come with Pro. Free templates and every DESIGN.md are free for personal, non-commercial use under CC BY-NC 4.0.

### How do I export 60fps video or code from Camera Viewfinder REC Countdown FX?
Customize the text, palette, and timing directly in the live Camera Viewfinder REC Countdown FX stage above to export watermark-free 60fps WebM video or crisp PNG frames locally. Developers can also copy the HyperFrames (HTML+GSAP), Remotion TSX, or Web snippets right below.

### Can my AI coding agent assemble Camera Viewfinder REC Countdown FX into a full video automatically?
Yes. Connect VibeFather's remote MCP server or Agent Skill in Claude Code or Cursor, then ask your agent to pull camera-viewfinder-rec-countdown-fx and compose it with your other scenes in HyperFrames, Remotion, or a React web app.

### What is included with VibeFather Pro for Camera Viewfinder REC Countdown FX?
The interactive preview and DESIGN.md palette are free to inspect. VibeFather Pro unlocks the full generation prompt, complete runnable source code, private shadcn Registry access, and commercial video/web distribution rights.

---

[← All assets](../../README.md) · [All motion effects](../README.md) · [Camera Viewfinder REC Countdown FX on VibeFather](https://vibefather.ai/motion/camera-viewfinder-rec-countdown-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
