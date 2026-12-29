# Editorial Before-After Compare Slider

> Museum-grade 16:10 before-after compare slider with 3 bespoke artwork pairs, spring frosted divider, keyboard scrub, and ticks.

<a href="https://vibefather.ai/components/editorial-before-after-compare-slider?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/editorial-before-after-compare-slider/92ceab45-a3fa-40cd-b7b4-4ef308f8d420/webp.3667ce15e7.webp" width="100%" alt="Editorial Before-After Compare Slider — Editorial Luxury Before-After Compare Slider built by Claude Opus 5.6"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/components/editorial-before-after-compare-slider?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

A Pure Studio Stage standalone comparison slider crafted for architectural studios, color grading pipelines, industrial design showcases, and luxury editorial portfolios. Centered on a uniform warm gallery alabaster canvas with generous breathing room and zero surrounding page chrome, the museum-framed 16:10 split viewport hosts three switchable, pixel-aligned bespoke vector and HTML5 Canvas artwork pairs: Wireframe Grid vs Rendered Pavilion, Log Flat vs Warm Film Grade, and Daylight vs Twilight Elevation. Dragging the crisp specular hairline divider—or tapping anywhere along the frame or fine-scrubbing with Left and Right arrow keys—drives a silky spring-damped frosted optical-glass grip knob across the canvas while translucent corner pills update live complementary split percentages in real time. Passing each five-percent increment triggers an ultra-subtle gesture-gated Web Audio vernier detent tick with a delicate center detent at 50%. Below the framed print sits a restrained archival plate switcher pairing refined editorial serif typography with tabular split telemetry. Sound mute, spring physics controls, and a decoupled copyable shadcn/Tailwind React TypeScript code drawer remain cleanly tucked inside a bottom-right floating corner pill tagged with data-vf-stage-chrome.

| | |
|---|---|
| Asset kind | [Standalone UI Component](../README.md) |
| Style | Editorial, Minimal, Luxury |
| Effects | Drag & Physics, Micro-interactions, Tactile Sound |
| Stack | Vite 6 + React 19 + TypeScript + Tailwind CSS 4 + lucide-react + @tailwindcss/vite |
| shadcn CLI | `npx shadcn@latest add https://vibefather.ai/r/editorial-before-after-compare-slider.json` |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Claude Code |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/components/editorial-before-after-compare-slider?case=92ceab45-a3fa-40cd-b7b4-4ef308f8d420&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/editorial-before-after-compare-slider/92ceab45-a3fa-40cd-b7b4-4ef308f8d420/shot_desktop.893427592f.webp" width="100%" alt="Editorial Before-After Compare Slider — Atelier Solis Monograph Plates, built by Claude Opus 5.6 in Claude Code"></a><br>
<b>Atelier Solis Monograph Plates</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Claude Code · <a href="https://vibefather.ai/components/editorial-before-after-compare-slider?case=92ceab45-a3fa-40cd-b7b4-4ef308f8d420&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Fictional editorial studio name for document title and exported TSX comments | Atelier Solis |
| `[PAIR_ONE_TITLE]` | Title of the first bespoke artwork comparison pair | Wireframe Grid vs Rendered Pavilion |
| `[PAIR_TWO_TITLE]` | Title of the second bespoke artwork comparison pair | Log Flat vs Warm Film Grade |
| `[PAIR_THREE_TITLE]` | Title of the third bespoke artwork comparison pair | Daylight vs Twilight Elevation |
| `[INITIAL_SPLIT]` | Initial divider split percentage on load (15 to 85) | 48 |

## How to use it

1. Install directly with `npx shadcn@latest add https://vibefather.ai/r/editorial-before-after-compare-slider.json`, or copy [prompt.md](prompt.md) / run `npx vibefather add editorial-before-after-compare-slider`.
2. Replace the `[VARIABLES]` with your own brand, labels and palette.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent to adapt to React, Vue, Svelte or plain HTML. [DESIGN.md](DESIGN.md) holds the standalone tokens.

## Make it yours

- An architecture studio: set [BRAND] to your practice name and rename the three plate titles to your own rendering, grading and lighting comparisons.
- A colorist or photographer: replace the Log Flat vs Warm Film Grade artwork with your own graded frames and keep the percentage readout pills for clients.
- An industrial designer: rebuild the three pairs as sketch versus final product renders and set [INITIAL_SPLIT] to a split that shows the change clearly.
- A product launch page: embed the slider inside a landing page, point the plate titles at before and after redesigns, and keep the frame border and serif captions.

## FAQ

### Is the Editorial Before-After Compare Slider free to use, and what can I do with the prompt?
The Editorial Before-After Compare Slider is a free template on VibeFather. Its prompt and the DESIGN.md are free for personal, non-commercial use under CC BY-NC 4.0, so you can build and experiment with it yourself. Commercial or client work needs Pro, and the source code of the live demos comes with Pro as well.

### What artwork pairs come with the compare slider, and can I swap in my own images?
The Editorial Before-After Compare Slider ships with three pixel-aligned pairs: Wireframe Grid vs Rendered Pavilion, Log Flat vs Warm Film Grade, and Daylight vs Twilight Elevation. Each pair is drawn as vector and HTML5 Canvas artwork with matching silhouettes, so scrubbing reads as one transformation. To use your own work, replace the artwork in the comparison component and rename the plate titles in the content file.

### How does the divider behave when I drag it, click the frame or use the keyboard?
Dragging the frosted glass knob or anywhere on the 16:10 frame glides the divider with spring-damped motion, and the corner pills update complementary split percentages that always total 100. Clicking jumps the divider to that point. With the handle focused, Left and Right arrows step one percent, Shift plus arrow steps five, Home and End jump to the edges, and Space runs a gentle automated sweep.

### What are the vernier tick sounds, and can I turn them off?
The Editorial Before-After Compare Slider synthesizes its ticks with the Web Audio API, so there are no audio files to host. A soft detent sounds each time the divider crosses a five percent increment, with a warmer tick at the exact center, and a quiet click plays when you switch plates. Sound starts only after a direct gesture, and the Mute toggle in the bottom-right corner pill turns it off.

### Can I copy the slider code into my own React project?
Yes. The Code drawer in the bottom-right corner pill exports a self-contained React and TypeScript snippet of the comparison slider with Tailwind CSS styling and a one-click Copy TSX button. The slider, artwork pairs and audio logic are kept separate from the corner chrome, so the exported piece drops into an existing project without the stage controls.

### How do I install or reuse the Editorial Before-After Compare Slider UI component in my project?
Run npx shadcn@latest add https://vibefather.ai/r/editorial-before-after-compare-slider.json for direct React + Tailwind integration, or copy the prompt (npx vibefather add editorial-before-after-compare-slider) and replace [BRAND], [PAIR_ONE_TITLE], [PAIR_TWO_TITLE] and [PAIR_THREE_TITLE] inside Claude Code, Cursor, or Codex.

### Does Editorial Before-After Compare Slider work with Vue, Svelte, Ant Design, or non-shadcn apps?
Yes. Alongside React/Tailwind source and shadcn Registry JSON, Editorial Before-After Compare Slider includes a framework-agnostic prompt and Google Labs DESIGN.md tokens so any AI coding agent can adapt the exact physics, surfaces, and states to your stack.

### Can I use Editorial Before-After Compare Slider in personal and commercial projects?
Editorial Before-After Compare Slider's live demo, prompt, DESIGN.md, and shadcn Registry endpoint are free for personal non-commercial projects under CC BY-NC 4.0. Commercial apps and client delivery require VibeFather Pro.

---

[← All assets](../../README.md) · [All UI components](../README.md) · [Editorial Before-After Compare Slider on VibeFather](https://vibefather.ai/components/editorial-before-after-compare-slider?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
