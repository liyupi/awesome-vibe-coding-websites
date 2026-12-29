# Editorial Before-After Compare Slider

> Museum-grade 16:10 before-after compare slider with 3 bespoke artwork pairs, spring frosted divider, keyboard scrub, and ticks.

<a href="https://vibefather.ai/templates/editorial-before-after-compare-slider?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/editorial-before-after-compare-slider/92ceab45-a3fa-40cd-b7b4-4ef308f8d420/webp.3667ce15e7.webp" width="100%" alt="Editorial Before-After Compare Slider — Editorial Luxury Before-After Compare Slider built by Claude Opus 5.6"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/editorial-before-after-compare-slider?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

A Pure Studio Stage standalone comparison slider crafted for architectural studios, color grading pipelines, industrial design showcases, and luxury editorial portfolios. Centered on a uniform warm gallery alabaster canvas with generous breathing room and zero surrounding page chrome, the museum-framed 16:10 split viewport hosts three switchable, pixel-aligned bespoke vector and HTML5 Canvas artwork pairs: Wireframe Grid vs Rendered Pavilion, Log Flat vs Warm Film Grade, and Daylight vs Twilight Elevation. Dragging the crisp specular hairline divider—or tapping anywhere along the frame or fine-scrubbing with Left and Right arrow keys—drives a silky spring-damped frosted optical-glass grip knob across the canvas while translucent corner pills update live complementary split percentages in real time. Passing each five-percent increment triggers an ultra-subtle gesture-gated Web Audio vernier detent tick with a delicate center detent at 50%. Below the framed print sits a restrained archival plate switcher pairing refined editorial serif typography with tabular split telemetry. Sound mute, spring physics controls, and a decoupled copyable shadcn/Tailwind React TypeScript code drawer remain cleanly tucked inside a bottom-right floating corner pill tagged with data-vf-stage-chrome.

| | |
|---|---|
| Category | [Portfolios, Studios & Blogs](../../README.md#portfolios-studios--blogs) |
| Site type | UI Component, [Portfolio](../../types/portfolio.md) |
| Style | [Editorial](../../styles/editorial.md), [Minimal](../../styles/minimal.md), [Luxury](../../styles/luxury.md) |
| Effects | Drag & Physics, Micro-interactions, Tactile Sound |
| Stack | Vite 6 + React 19 + TypeScript + Tailwind CSS 4 + lucide-react + @tailwindcss/vite |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Claude Code |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/editorial-before-after-compare-slider?case=92ceab45-a3fa-40cd-b7b4-4ef308f8d420&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/editorial-before-after-compare-slider/92ceab45-a3fa-40cd-b7b4-4ef308f8d420/shot_desktop.893427592f.webp" width="100%" alt="Editorial Before-After Compare Slider — Atelier Solis Monograph Plates, built by Claude Opus 5.6 in Claude Code"></a><br>
<b>Atelier Solis Monograph Plates</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Claude Code · <a href="https://vibefather.ai/templates/editorial-before-after-compare-slider?case=92ceab45-a3fa-40cd-b7b4-4ef308f8d420&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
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

1. Copy [prompt.md](prompt.md), or run `npx vibefather add editorial-before-after-compare-slider` in your project.
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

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

### How do I build an editorial Before-After compare slider website template with AI?
Copy the prompt from this page or run npx vibefather add editorial-before-after-compare-slider, replace [BRAND], [PAIR_ONE_TITLE], [PAIR_TWO_TITLE] and [PAIR_THREE_TITLE] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the Editorial Before-After Compare Slider website template demo?
The Atelier Solis Monograph Plates case was built by Claude Opus 5.6 in Claude Code. Each build used the published prompt with nothing added.

### What tech stack and pages does the Editorial Before-After Compare Slider website template use?
Editorial Before-After Compare Slider is a single-page website template tailored for showcasing work and product launches, built with React and Tailwind CSS and drag & physics, micro-interactions and tactile sound. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the Editorial Before-After Compare Slider website template for a client or a business?
The Editorial Before-After Compare Slider website template prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the Editorial Before-After Compare Slider website template work on mobile?
Yes. Every Editorial Before-After Compare Slider build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More Portfolios, Studios & Blogs](../../README.md#portfolios-studios--blogs) · [Editorial Before-After Compare Slider on VibeFather](https://vibefather.ai/templates/editorial-before-after-compare-slider?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
