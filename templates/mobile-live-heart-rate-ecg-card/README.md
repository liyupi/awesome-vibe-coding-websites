# Mobile Live Heart-Rate ECG Card <sup>PRO</sup>

> Zero-chrome dark volt wearable live Canvas phosphor ECG sweep, pulsing BPM odometer, zone pills, and 6h sparkline.

<a href="https://vibefather.ai/templates/mobile-live-heart-rate-ecg-card?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/mobile-live-heart-rate-ecg-card/1a452643-e487-4b7b-8160-4f4872fb9755/webp.dc2ed4dfe4.webp" width="100%" alt="Mobile Live Heart-Rate ECG Card — Dark Volt Live Canvas ECG Heart-Rate Widget built by Claude Opus 5.6"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/mobile-live-heart-rate-ecg-card?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Mobile Live Heart-Rate ECG Card is a standalone, zero-chrome biometric telemetry UI component engineered for wearable companion apps, athletic performance trackers, and high-precision dark fintech-volt interfaces. Centered cleanly on a matte obsidian studio canvas (#090B10) with zero outer navigation bars, marketing headings, page footers, or commercial watch or phone frames, the widget opens immediately in its live Rest monitoring state with a pre-populated high-DPI HTML5 Canvas phosphor ECG trace sweeping smoothly across a calibrated oscilloscope reticle grid. Real-time mathematical P-QRS-T waveform synthesis pairs a bright glowing phosphor cursor dot and exponential decay trail with an animated rolling tabular BPM odometer and systolic heart pulse locked to every R-peak spike. Tapping the interactive Rest, Brisk, and Peak heart-zone simulator pills smoothly ramps heart rate across 64, 118, and 166 BPM while morphing phosphor luminance between Electric Volt, Instrument Cyan, and Signal Coral and adapting HRV and recovery metrics dynamically. Directly beneath the simulator pills, an interactive 6-hour recovery SVG sparkline lets users scrub relative intervals from -6h to Now to inspect historical BPM points with zero calendar dates. A single compact floating Controls and Code pill anchored strictly at bottom-right with data-vf-stage-chrome lets developers fine-tune target BPM, toggle 25 or 50 mm/s sweep speeds, enable synthesized Web Audio R-peak pulse beeps, pause live capture, and copy self-contained React and TypeScript code.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) |
| Site type | Component, [Mobile App](../../types/mobile-app.md) |
| Style | [Dark](../../styles/dark.md), [Precision Dark SaaS](../../styles/precision-dark-saas.md), [Electric Volt Dark Fintech](../../styles/volt-fintech.md) |
| Effects | Generative / Canvas, Micro-interactions, Tactile Sound |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Claude Code |
| Access | Pro — brief, stack and variables are public; [full prompt with VibeFather Pro](https://vibefather.ai/templates/mobile-live-heart-rate-ecg-card?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/mobile-live-heart-rate-ecg-card?case=1a452643-e487-4b7b-8160-4f4872fb9755&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/mobile-live-heart-rate-ecg-card/1a452643-e487-4b7b-8160-4f4872fb9755/shot_desktop.70d3a0a368.webp" width="100%" alt="Mobile Live Heart-Rate ECG Card — VeloPulse live resting ECG, built by Claude Opus 5.6 in Claude Code"></a><br>
<b>VeloPulse live resting ECG</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Claude Code · <a href="https://vibefather.ai/templates/mobile-live-heart-rate-ecg-card?case=1a452643-e487-4b7b-8160-4f4872fb9755&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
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

1. Get the full prompt on the [template page](https://vibefather.ai/templates/mobile-live-heart-rate-ecg-card?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) (VibeFather Pro), or read the public part in [prompt.md](prompt.md).
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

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

### How do I build a mobile live Heart-Rate ECG card website template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add mobile-live-heart-rate-ecg-card, replace [BRAND], [WIDGET_TITLE], [DEFAULT_BPM] and [DEFAULT_HRV] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the Mobile Live Heart-Rate ECG Card website template demo?
The VeloPulse live resting ECG case was built by Claude Opus 5.6 in Claude Code. Each build used the published prompt with nothing added.

### What tech stack and pages does the Mobile Live Heart-Rate ECG Card website template use?
Mobile Live Heart-Rate ECG Card is a single-page website template tailored for data & metrics and showcasing work, built with React and Tailwind CSS and generative / canvas, micro-interactions and tactile sound. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the Mobile Live Heart-Rate ECG Card website template free to use?
Mobile Live Heart-Rate ECG Card is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the Mobile Live Heart-Rate ECG Card website template work on mobile?
Yes. Every Mobile Live Heart-Rate ECG Card build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) · [Mobile Live Heart-Rate ECG Card on VibeFather](https://vibefather.ai/templates/mobile-live-heart-rate-ecg-card?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
