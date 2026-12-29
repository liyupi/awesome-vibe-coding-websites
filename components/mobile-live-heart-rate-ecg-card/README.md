# Mobile Live Heart-Rate ECG Card <sup>PRO</sup>

> Zero-chrome dark volt wearable live Canvas phosphor ECG sweep, pulsing BPM odometer, zone pills, and 6h sparkline.

<a href="https://vibefather.ai/components/mobile-live-heart-rate-ecg-card?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/mobile-live-heart-rate-ecg-card/1a452643-e487-4b7b-8160-4f4872fb9755/webp.dc2ed4dfe4.webp" width="100%" alt="Mobile Live Heart-Rate ECG Card — Dark Volt Live Canvas ECG Heart-Rate Widget built by Claude Opus 5.6"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/components/mobile-live-heart-rate-ecg-card?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Mobile Live Heart-Rate ECG Card is a standalone, zero-chrome biometric telemetry UI component engineered for wearable companion apps, athletic performance trackers, and high-precision dark fintech-volt interfaces. Centered cleanly on a matte obsidian studio canvas (#090B10) with zero outer navigation bars, marketing headings, page footers, or commercial watch or phone frames, the widget opens immediately in its live Rest monitoring state with a pre-populated high-DPI HTML5 Canvas phosphor ECG trace sweeping smoothly across a calibrated oscilloscope reticle grid. Real-time mathematical P-QRS-T waveform synthesis pairs a bright glowing phosphor cursor dot and exponential decay trail with an animated rolling tabular BPM odometer and systolic heart pulse locked to every R-peak spike. Tapping the interactive Rest, Brisk, and Peak heart-zone simulator pills smoothly ramps heart rate across 64, 118, and 166 BPM while morphing phosphor luminance between Electric Volt, Instrument Cyan, and Signal Coral and adapting HRV and recovery metrics dynamically. Directly beneath the simulator pills, an interactive 6-hour recovery SVG sparkline lets users scrub relative intervals from -6h to Now to inspect historical BPM points with zero calendar dates. A single compact floating Controls and Code pill anchored strictly at bottom-right with data-vf-stage-chrome lets developers fine-tune target BPM, toggle 25 or 50 mm/s sweep speeds, enable synthesized Web Audio R-peak pulse beeps, pause live capture, and copy self-contained React and TypeScript code.

| | |
|---|---|
| Asset kind | [Standalone UI Component](../README.md) |
| Style | Dark, Precision Dark SaaS, Electric Volt Dark Fintech |
| Effects | Generative / Canvas, Micro-interactions, Tactile Sound |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| shadcn CLI | `npx shadcn@latest add https://vibefather.ai/r/mobile-live-heart-rate-ecg-card.json` |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Claude Code |
| Access | Pro — brief, stack and variables are public; [full prompt & source with VibeFather Pro](https://vibefather.ai/components/mobile-live-heart-rate-ecg-card?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/components/mobile-live-heart-rate-ecg-card?case=1a452643-e487-4b7b-8160-4f4872fb9755&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/mobile-live-heart-rate-ecg-card/1a452643-e487-4b7b-8160-4f4872fb9755/shot_desktop.70d3a0a368.webp" width="100%" alt="Mobile Live Heart-Rate ECG Card — VeloPulse live resting ECG, built by Claude Opus 5.6 in Claude Code"></a><br>
<b>VeloPulse live resting ECG</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Claude Code · <a href="https://vibefather.ai/components/mobile-live-heart-rate-ecg-card?case=1a452643-e487-4b7b-8160-4f4872fb9755&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Fictional biometric wearable brand | VeloPulse |
| `[WIDGET_TITLE]` | ECG widget header title | Live ECG Monitor |
| `[DEFAULT_BPM]` | Default resting heart rate (BPM) | 64 |
| `[DEFAULT_HRV]` | Default resting HRV readout | 74 ms |
| `[RECOVERY_SCORE]` | Default readiness recovery percentage | 92% |

## How to use it

1. Install via your Pro `@vibefather` shadcn Registry or get the full prompt on the [component page](https://vibefather.ai/components/mobile-live-heart-rate-ecg-card?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto).
2. Replace the `[VARIABLES]` with your own brand, labels and palette.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent to adapt to React, Vue, Svelte or plain HTML. [DESIGN.md](DESIGN.md) holds the standalone tokens.

## Make it yours

- A wearable companion app: set the brand and widget title to your device, then replace the 6-hour recovery sparkline with your own overnight readiness points.
- A sports science dashboard: keep the Rest, Brisk and Peak pills but relabel them to your training zones and set the default BPM to each athlete's baseline.
- A health-tech design portfolio: use the card as a standalone showcase piece, adjusting the phosphor colors and sweep speed to match your case study.
- A clinic intake screen: hide the zone simulator, set a resting BPM and HRV for the patient, and leave the recovery score as a readiness summary.

## FAQ

### What does the Mobile Live Heart-Rate ECG Card actually show on screen?
The Mobile Live Heart-Rate ECG Card renders a single zero-chrome widget: a phosphor ECG trace on a calibrated oscilloscope grid, a rolling BPM odometer synced to a pulsing heart icon, a Rest, Brisk and Peak zone simulator, and a scrubbable 6-hour recovery sparkline. There is no navigation, marketing heading or footer, and no watch or phone frame around it, so the telemetry fills the canvas on its own.

### How do I change the resting heart rate, HRV and recovery numbers to my own values?
Set the brand, widget title, resting BPM, HRV and recovery score in the prompt's variables before you generate, or edit them in the content file afterwards. The default resting state is 64 BPM with 74 ms HRV and 92% recovery, and the Rest zone pill starts from that same BPM. If your numbers differ, rewrite the labels and copy that quote them so the header and telemetry pair stay consistent.

### Can I connect the ECG widget to a real heart-rate sensor or a live API?
The Mobile Live Heart-Rate ECG Card synthesizes its P-QRS-T waveform mathematically in the browser and ships with no backend, server code or external APIs. To drive it from a real device, replace the generated waveform source with your sensor stream and keep the canvas renderer, the R-peak callback that pulses the heart icon, and the BPM odometer intact. The zone pills and recovery sparkline can stay as demo controls until you wire them to real data.

### How do the Rest, Brisk and Peak zone pills and the 6-hour sparkline work?
Tapping the Rest, Brisk or Peak pill ramps the heart rate to 64, 118 or 166 BPM and shifts the phosphor color between Electric Volt, Instrument Cyan and Signal Coral while HRV and recovery metrics adapt. Beneath the pills, the recovery sparkline holds 25 relative points from -6h to Now, and you can scrub across them to inspect historical BPM values without any calendar dates appearing on screen.

### Does the ECG card make sound, and can I pause the sweep or change its speed?
Sound stays muted until a visitor turns it on, after which the card plays a gentle synthesized blip on each heartbeat and a subtle click when zones switch. The compact Controls and Code pill at the bottom right lets you set a target BPM, switch the sweep between 25 and 50 mm/s, pause live capture, and copy the self-contained React and TypeScript code. Visitors who prefer reduced motion get a static calibrated trace.

### How do I install or reuse the Mobile Live Heart-Rate ECG Card UI component in my project?
Run npx shadcn@latest add https://vibefather.ai/r/mobile-live-heart-rate-ecg-card.json for direct React + Tailwind integration, or copy the full Pro prompt (npx vibefather add mobile-live-heart-rate-ecg-card) and replace [BRAND], [WIDGET_TITLE], [DEFAULT_BPM] and [DEFAULT_HRV] inside Claude Code, Cursor, or Codex.

### Does Mobile Live Heart-Rate ECG Card work with Vue, Svelte, Ant Design, or non-shadcn apps?
Yes. Alongside React/Tailwind source and shadcn Registry JSON, Mobile Live Heart-Rate ECG Card includes a framework-agnostic prompt and Google Labs DESIGN.md tokens so any AI coding agent can adapt the exact physics, surfaces, and states to your stack.

### Is the Mobile Live Heart-Rate ECG Card component free or Pro?
You can play with the live Mobile Live Heart-Rate ECG Card demo and copy its DESIGN.md for free. The complete prompt, downloadable source code, private shadcn Registry access, and commercial client-delivery license come with VibeFather Pro.

---

[← All assets](../../README.md) · [All UI components](../README.md) · [Mobile Live Heart-Rate ECG Card on VibeFather](https://vibefather.ai/components/mobile-live-heart-rate-ecg-card?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
