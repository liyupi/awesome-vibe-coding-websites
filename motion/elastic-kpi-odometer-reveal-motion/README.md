# Elastic KPI Odometer Reveal Motion

> Atomic 60fps mechanical KPI odometer and glowing sparkline studio with WebM, PNG, and code export.

<a href="https://vibefather.ai/motion/elastic-kpi-odometer-reveal-motion?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/elastic-kpi-odometer-reveal-motion/fc2df3f8-9d41-44da-9850-f263e54ae186/webp.a02d5e1935.webp" width="100%" alt="Elastic KPI Odometer Reveal Motion — 60fps KPI Odometer Counter Motion Studio built by Claude Opus 5.6"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/motion/elastic-kpi-odometer-reveal-motion?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Elastic KPI Odometer Reveal Motion is a standalone, single-effect 60fps motion studio built for turning headline numbers into tactile broadcast-ready animations right in the browser. Designed for founders, video editors, marketers, and product designers who assemble launch trailers, investor decks, or social clips, it replaces bloated timeline suites with one centered cinema stage that plays smoothly on load. Each numeral spins inside a recessed cylindrical odometer drum with staggered column momentum, subtle vertical motion blur, and tunable spring overshoot before locking cleanly onto your target metric, while a synchronized luminous cubic-Bezier sparkline traces across the card with an animated delta badge and ambient radial glow. Creators can switch instantaneously between 16:9 widescreen, 9:16 vertical, 1:1 square, and transparent alpha checkerboard aspect frames, scrub any moment along the deterministic zero-to-one timeline, and customize headline copy, prefix and suffix formatting, sparkline trajectories, jewel-tone palettes, easing profiles, and duration. Optional procedural mechanical wheel ticks and a subtle lock-in chime synthesized purely with the Web Audio API add physical feedback after user interaction and can be muted with one click. When the shot is dialed in, the studio exports a real 60fps WebM video clip or a crisp 2x transparent PNG frame completely offline, and generates clean copyable HTML plus GSAP, Remotion TSX, and React Motion snippets parameterized to your current settings. Adapt the template by editing the five top-level variables in the centralized content module to swap the studio brand, default KPI figure, growth delta, and caption for any revenue, infrastructure, or community milestone.

| | |
|---|---|
| Asset kind | [60fps Motion & Video Effect](../README.md) |
| Style | Dark, Minimal |
| Effects | Text Animation, Micro-interactions, Tactile Sound |
| Stack | Vite 6 + React 19 + TypeScript + Tailwind CSS 4 + lucide-react + @tailwindcss/vite |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Claude Code |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/motion/elastic-kpi-odometer-reveal-motion?case=fc2df3f8-9d41-44da-9850-f263e54ae186&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/elastic-kpi-odometer-reveal-motion/fc2df3f8-9d41-44da-9850-f263e54ae186/shot_desktop.03998522d7.webp" width="100%" alt="Elastic KPI Odometer Reveal Motion — SaaS revenue odometer, built by Claude Opus 5.6 in Claude Code"></a><br>
<b>SaaS revenue odometer</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Claude Code · <a href="https://vibefather.ai/motion/elastic-kpi-odometer-reveal-motion?case=fc2df3f8-9d41-44da-9850-f263e54ae186&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Studio brand name | Dialcraft |
| `[METRIC_LABEL]` | KPI headline label | Annual Recurring Revenue |
| `[METRIC_VALUE]` | Target KPI number | $4,820,500 |
| `[METRIC_DELTA]` | Growth delta pill | +38.4% velocity |
| `[SUBTITLE]` | Supporting caption | Net expansion across enterprise workspaces |

## How to use it

1. Open the [live 60fps stage](https://vibefather.ai/motion/elastic-kpi-odometer-reveal-motion?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) to edit text, colors and speed, then export watermark-free 60fps WebM video or 2x PNG frames locally.
2. Copy [prompt.md](prompt.md) (or run `npx vibefather add elastic-kpi-odometer-reveal-motion`) and grab ready-to-use HyperFrames, Remotion and Web snippets on the [motion page](https://vibefather.ai/motion/elastic-kpi-odometer-reveal-motion?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto).
3. Swap the `[VARIABLES]` and drop it into your product video or website.

## Make it yours

- Investor deck teaser: set METRIC_VALUE to your ARR and METRIC_DELTA to net retention, then export a 16:9 WebM for the opening slide.
- Social launch clip: switch to the 9:16 frame, shorten the cycle duration and export a vertical WebM for a product milestone post.
- Infrastructure status card: point METRIC_LABEL at uptime or requests served, swap the sparkline trajectory and capture a 2x transparent PNG for docs.
- Community milestone banner: set BRAND to your community name, METRIC_VALUE to member count and SUBTITLE to the growth note, then copy the React Motion snippet.

## FAQ

### Can I export the KPI odometer reveal as a video clip or a transparent image?
Elastic KPI Odometer Reveal Motion exports a 60fps WebM video clip and a 2x transparent PNG frame, both rendered offline in the browser from the same deterministic canvas path as the live preview. The top bar carries the Export WebM button with a recording progress percentage and the PNG 2x capture button, so you can drop the result into a launch trailer, a deck or a social clip without a separate timeline tool.

### How do I change the number, label and growth delta the odometer rolls to?
Edit the five top-level variables in the content module: BRAND sets the studio name and page title, METRIC_LABEL is the caption above the card, METRIC_VALUE is the target figure with its currency symbol and commas, METRIC_DELTA is the growth pill beside the headline, and SUBTITLE is the footer line under the sparkline. Changing them updates the stage defaults and the generated code snippets together, so you can re-target any revenue, infrastructure or community milestone.

### What does the odometer and sparkline animation actually do?
Each numeral spins inside a recessed cylindrical drum with staggered column momentum, vertical motion blur and tunable spring overshoot before locking on your target metric, while a luminous cubic-Bezier sparkline traces left to right with an amber leading comet dot and an animated delta badge. You control duration, easing profiles, sparkline trajectories, jewel-tone palettes and overshoot in the inspector, and can scrub any moment of the timeline.

### Can I copy the motion as code for GSAP, Remotion or React?
The Code drawer generates clean copyable HTML plus GSAP, Remotion TSX and React Motion snippets parameterized to whatever settings are live on the stage. The snippets come from the same values you see in the preview, so a clip dialed in for a 9:16 vertical frame can be handed to a video editor or a developer without re-describing the spring physics, palette or sparkline curve.

### Does the odometer studio have sound, and does it respect reduced motion?
Procedural mechanical wheel ticks and a subtle lock-in chime are synthesized with the Web Audio API, start only after you click the Sound toggle, and can be muted with one click. Under prefers-reduced-motion the auto-loop pauses on the settled hero frame so every number and the full sparkline are legible at once, while manual scrubbing and Replay still work.

### How do I export 60fps video or code from Elastic KPI Odometer Reveal Motion?
Customize the text, palette, and timing directly in the live Elastic KPI Odometer Reveal Motion stage above to export watermark-free 60fps WebM video or crisp PNG frames locally. Developers can also copy the HyperFrames (HTML+GSAP), Remotion TSX, or Web snippets right below.

### Can my AI coding agent assemble Elastic KPI Odometer Reveal Motion into a full video automatically?
Yes. Connect VibeFather's remote MCP server or Agent Skill in Claude Code or Cursor, then ask your agent to pull elastic-kpi-odometer-reveal-motion and compose it with your other scenes in HyperFrames, Remotion, or a React web app.

### Can I use Elastic KPI Odometer Reveal Motion in YouTube videos, product demos, or commercial apps?
Elastic KPI Odometer Reveal Motion is free to preview, customize, and use in personal non-commercial projects under CC BY-NC 4.0. Commercial campaigns, client videos, and commercial software products are covered by VibeFather Pro.

---

[← All assets](../../README.md) · [All motion effects](../README.md) · [Elastic KPI Odometer Reveal Motion on VibeFather](https://vibefather.ai/motion/elastic-kpi-odometer-reveal-motion?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
