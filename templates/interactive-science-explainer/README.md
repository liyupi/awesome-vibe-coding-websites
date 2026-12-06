# Interactive Science Explainer <sup>PRO</sup>

> A calm, science-magazine scrollytelling explainer with a live canvas wave, a phase slider and a quiz.

<a href="https://vibefather.ai/templates/interactive-science-explainer?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/interactive-science-explainer/902b156f-02c7-4aeb-9cfd-0ff439221dc0/webp.f4be39a826.webp" width="100%" alt="Interactive Science Explainer — Interactive Science Explainer Scrollytelling Template with Canvas Wave Simulation and Quiz built by MiniMax M4, Kimi K3.1 Pro and Claude Opus 5.5"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/interactive-science-explainer?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文译文](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md)

Quietwave is a single-page interactive explainer about how noise-cancelling headphones work, laid out like a feature in a printed science magazine. It opens with a large serif headline and a slowly drifting sound wave. Then it walks the reader through four chapters: what a sound wave is, how an opposite wave cancels it, what sits inside an earcup, and why some noise still gets through. It closes with a four-question quiz that gives instant feedback.

It suits science writers, teachers, museum and outreach teams, hardware startups explaining their technology, and anyone who wants to teach one idea well instead of listing features. Everything is drawn in code. The waves are Canvas 2D, the earcup cut-away and the frequency chart are inline SVG, and the site uses no photos, audio or microphone access, so there are no image licenses to track.

The design uses warm off-white paper, deep ink text, hairline rules, figure numbers and italic captions. Two accents carry meaning: teal is always the noise and coral is always the anti-noise. In the scrollytelling chapters a sticky figure changes state as each text step scrolls into view. The phase lab lets the reader drag the coral wave or a slider from 0° to 360° and watch the summed line flatten at 180°, with a live readout of how loud the result is. The earcup diagram builds up one part at a time, with numbered callouts and leader lines. In reduced-motion mode the waves stay still and the steps switch without animation, and every control still works.

To adapt it, change the publication name, the device, the noise source, the reader and the issue label. All copy lives in one content file, and the diagram keeps the same four-part sense, compute, play and check structure.

| | |
|---|---|
| Category | [Interactive Explainers & Slides](../../README.md#interactive-explainers--slides) |
| Site type | [Interactive Explainer](../../types/explainer.md) |
| Style | [Editorial](../../styles/editorial.md), [Minimal](../../styles/minimal.md) |
| Effects | Scroll Animation, Drag & Physics, Micro-interactions |
| Stack | Vite 5 + vanilla TypeScript + Plain CSS |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/minimax.svg" width="13" height="13" alt=""> [MiniMax M4](../../models/minimax-m4.md) in MiniMax Code, <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/kimi.svg"><img src="https://vibefather.ai/icons/tools/kimi.svg" width="13" height="13" alt=""></picture> [Kimi K3.1 Pro](../../models/kimi-k3-1-pro.md) in Kimi Code, <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.5](../../models/claude-opus-5-5.md) in Claude Code |
| Access | Pro — brief, stack and variables are public; [full prompt with VibeFather Pro](https://vibefather.ai/templates/interactive-science-explainer?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/interactive-science-explainer?case=902b156f-02c7-4aeb-9cfd-0ff439221dc0&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/interactive-science-explainer/902b156f-02c7-4aeb-9cfd-0ff439221dc0/shot_desktop.a47242fb55.webp" width="100%" alt="Interactive Science Explainer — Noise-cancelling headphones, built by MiniMax M4 in MiniMax Code"></a><br>
<b>Noise-cancelling headphones</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/minimax.svg" width="12" height="12" alt="">&nbsp;MiniMax M4 in MiniMax Code · <a href="https://vibefather.ai/templates/interactive-science-explainer?case=902b156f-02c7-4aeb-9cfd-0ff439221dc0&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/interactive-science-explainer?case=c4364403-d9b2-46c8-9198-b407b1151482&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/interactive-science-explainer/c4364403-d9b2-46c8-9198-b407b1151482/shot_desktop.47580af3c6.webp" width="100%" alt="Interactive Science Explainer — Noise-cancelling headphones, built by Kimi K3.1 Pro in Kimi Code"></a><br>
<b>Noise-cancelling headphones</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/kimi.svg"><img src="https://vibefather.ai/icons/tools/kimi.svg" width="12" height="12" alt=""></picture>&nbsp;Kimi K3.1 Pro in Kimi Code · <a href="https://vibefather.ai/templates/interactive-science-explainer?case=c4364403-d9b2-46c8-9198-b407b1151482&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/interactive-science-explainer?case=ba1f1e05-30e6-4ecf-9d7a-c4b6ae82366a&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/quietwave/ba1f1e05-30e6-4ecf-9d7a-c4b6ae82366a/shot_desktop.831f245214.webp" width="100%" alt="Interactive Science Explainer — Noise-cancelling headphones, built by Claude Opus 5.5 in Claude Code"></a><br>
<b>Noise-cancelling headphones</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.5 in Claude Code · <a href="https://vibefather.ai/templates/interactive-science-explainer?case=ba1f1e05-30e6-4ecf-9d7a-c4b6ae82366a&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/interactive-science-explainer?case=1ef9a114-6fc0-4ff1-a3ef-f51c59c67d63&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/quietwave/1ef9a114-6fc0-4ff1-a3ef-f51c59c67d63/shot_desktop.43b02e4a7b.webp" width="100%" alt="Interactive Science Explainer — Industrial hearing protection, built by Claude Opus 5.5 in Claude Code"></a><br>
<b>Industrial hearing protection</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.5 in Claude Code · <a href="https://vibefather.ai/templates/interactive-science-explainer?case=1ef9a114-6fc0-4ff1-a3ef-f51c59c67d63&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Publication name | Kestrel Review |
| `[DEVICE]` | Device being explained (plural noun phrase) | noise-cancelling headphones |
| `[NOISE_SOURCE]` | Steady noise being cancelled | the low hum of a jet cabin |
| `[READER]` | Who the piece is for | curious commuters |
| `[ISSUE_LABEL]` | Issue / section label | Issue 14 · Acoustics |

## How to use it

1. Get the full prompt on the [template page](https://vibefather.ai/templates/interactive-science-explainer?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) (VibeFather Pro), or read the public part in [prompt.md](prompt.md).
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A university acoustics lab: set BRAND to your department, DEVICE to the instrument you study and NOISE_SOURCE to the interference you suppress, then rewrite the four chapters around your own measurement.
- A museum sound exhibit: set READER to gallery visitors, keep the phase lab as the hands-on station and swap the quiz questions for ones about the objects on display.
- An industrial safety team: set DEVICE to hearing protection and NOISE_SOURCE to machinery noise, then redraw the earcup callouts for your own product and keep the frequency chart.
- A hardware startup: set BRAND to your company and ISSUE_LABEL to your launch, then rewrite the earcup chapter so the numbered callouts name the parts of your device.

## FAQ

### How do I change the Interactive Science Explainer to explain a different device and noise source?
The Interactive Science Explainer template keeps every visible string in one content file, with five variables at the top: BRAND, DEVICE, NOISE_SOURCE, READER and ISSUE_LABEL. Set DEVICE to the product you are explaining and NOISE_SOURCE to the steady sound it cancels, then rewrite the chapter copy so it reads naturally for that pair. Keep the four-part structure, the step count and the four-question quiz.

### What sections and interactive figures does the Interactive Science Explainer include?
The Interactive Science Explainer template is a single page with a hero and four chapters. Chapter one is a sticky Canvas 2D pressure wave that changes state as you scroll. Chapter two is a phase lab where a coral anti-noise wave flattens the summed line at 180 degrees. Chapter three is an inline SVG earcup cut-away with numbered callouts, and chapter four is a frequency bar chart. A four-question quiz with instant feedback closes the page.

### Can I use the Interactive Science Explainer for a client project or a paid course?
Commercial and client use of the Interactive Science Explainer template needs Pro. Free templates' prompts and every DESIGN.md are free for personal, non-commercial use under CC BY-NC 4.0. This is a Pro template, so the brief, stack and variables are public and the full prompt and the demo source code come with Pro membership.

### Does the Interactive Science Explainer need audio, video or microphone access to work?
No. The Interactive Science Explainer template draws everything in code: the waves are Canvas 2D, and the earcup cut-away and frequency chart are inline SVG. There is no audio, no microphone access and no photography, so there are no image licenses to track and nothing to load from a third party. That also makes the page quiet to load and easy to host as static files.

### How does the phase slider and the quiz work for readers who prefer reduced motion?
The Interactive Science Explainer template respects the reduced-motion setting. In reduced-motion mode the waves stay still and the scrollytelling steps switch without animation, but every control still works, including the coral wave drag and the 0 to 360 degree phase slider with its live loudness readout. The four-question quiz gives instant feedback either way.

### How do I build an interactive science explainer with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add interactive-science-explainer, replace [BRAND], [DEVICE], [NOISE_SOURCE] and [READER] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the Interactive Science Explainer demo?
The Noise-cancelling headphones case was built by MiniMax M4 in MiniMax Code; the Noise-cancelling headphones case was built by Kimi K3.1 Pro in Kimi Code; the Noise-cancelling headphones case was built by Claude Opus 5.5 in Claude Code; the Industrial hearing protection case was built by Claude Opus 5.5 in Claude Code. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the Interactive Science Explainer template use?
Interactive Science Explainer is a single-page site built with Plain HTML, with scroll animation, drag & physics and micro-interactions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the Interactive Science Explainer template free to use?
Interactive Science Explainer is a Pro template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the Interactive Science Explainer template work on mobile?
Yes. Every Interactive Science Explainer build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More Interactive Explainers & Slides](../../README.md#interactive-explainers--slides) · [Interactive Science Explainer on VibeFather](https://vibefather.ai/templates/interactive-science-explainer?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
