# Pendulum Wave Polyrhythm Audio Lab <sup>PRO</sup>

> Hypnotic 60fps Canvas 15-pendulum physics wave instrument triggering live Web Audio marimba and kalimba plucks across 5 musical scales.

<a href="https://vibefather.ai/templates/pendulum-wave-polyrhythm-audio-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/pendulum-wave-polyrhythm-audio-lab/7c479e04-3b63-4774-8913-df1fdcc7249a/webp.fd1765fda4.webp" width="100%" alt="Pendulum Wave Polyrhythm Audio Lab — Pendulum Wave Physics &amp; Web Audio Lab built by GPT-6.3 Astra and Gemini 4 Neon"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/pendulum-wave-polyrhythm-audio-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

A hypnotic horological physics & generative music instrument uniting a 60fps HTML5 Canvas pendulum-wave simulation with native Web Audio API pitched percussion synthesis. Styled in Obsidian Brass Chamber, Burnished Gold Bobs, Harmonic Cyan Trails, and Ivory Scale Markers, it simulates 8 to 20 mathematically tuned uncoupled pendulums whose frequencies increment linearly (`N, N+1, N+2...` oscillations per cycle) so travelling sine waves, counter-rotating double helices, triple braids, and unison alignments emerge naturally in real time. Each time a gleaming brass pendulum bob crosses the glowing center meridian line, it triggers a lush velocity-sensitive Web Audio marimba, thumb-kalimba, or glass-celesta note tuned across 5 musical scales (`Major Pentatonic`, `Lydian Dream`, `Japanese Hirajoshi`, `Minor 9th`, `Harmonic Overtone`), complete with an interactive **Cycle Phase Scrubber (`0%–100%`)**, click-to-mute individual pendulums, adjustable Trail Persistence & Reverb Shimmer, and `localStorage` Saved Compositions.

| | |
|---|---|
| Category | [More Landing Pages](../../README.md#more-landing-pages) |
| Site type | [Tactile UI](../../types/tactile-ui.md) |
| Style | [Dark](../../styles/dark.md), [Tactile](../../styles/tactile.md), [Minimal](../../styles/minimal.md) |
| Effects | Tactile Sound, Canvas Animation, Micro-interactions |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 1 |
| Built with | <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="13" height="13" alt=""></picture> [GPT-6.3 Astra](../../models/gpt-6-3-astra.md) in Codex, <img src="https://vibefather.ai/icons/tools/gemini.svg" width="13" height="13" alt=""> [Gemini 4 Neon](../../models/gemini-4-neon.md) in Antigravity |
| Access | Pro — brief, stack and variables are public; [full prompt with VibeFather Pro](https://vibefather.ai/templates/pendulum-wave-polyrhythm-audio-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/pendulum-wave-polyrhythm-audio-lab?case=7c479e04-3b63-4774-8913-df1fdcc7249a&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/pendulum-wave-polyrhythm-audio-lab/7c479e04-3b63-4774-8913-df1fdcc7249a/shot_desktop.3bbffdd392.webp" width="100%" alt="Pendulum Wave Polyrhythm Audio Lab — PhaseChime — Polyrhythmic Pendulum &amp; Kalimba Lab, built by GPT-6.3 Astra in Codex"></a><br>
<b>PhaseChime — Polyrhythmic Pendulum &amp; Kalimba Lab</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="12" height="12" alt=""></picture>&nbsp;GPT-6.3 Astra in Codex · <a href="https://vibefather.ai/templates/pendulum-wave-polyrhythm-audio-lab?case=7c479e04-3b63-4774-8913-df1fdcc7249a&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/pendulum-wave-polyrhythm-audio-lab?case=b4a3d28f-511c-4ee1-a220-dcbdba3a2380&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/pendulum-wave-polyrhythm-audio-lab/b4a3d28f-511c-4ee1-a220-dcbdba3a2380/shot_desktop.d5baf78952.webp" width="100%" alt="Pendulum Wave Polyrhythm Audio Lab — HarmonicArc — Pendulum Wave &amp; Web Audio Instrument, built by Gemini 4 Neon in Antigravity"></a><br>
<b>HarmonicArc — Pendulum Wave &amp; Web Audio Instrument</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/gemini.svg" width="12" height="12" alt="">&nbsp;Gemini 4 Neon in Antigravity · <a href="https://vibefather.ai/templates/pendulum-wave-polyrhythm-audio-lab?case=b4a3d28f-511c-4ee1-a220-dcbdba3a2380&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Pendulum instrument name | HarmonicArc |
| `[BRAND_SLUG]` | Lowercase domain handle | harmonicarc |
| `[DEFAULT_SCALE]` | Initial musical scale preset | Major Pentatonic · 15 Brass Bobs |
| `[CYCLE_SPEC]` | Default harmonic cycle note | 60s Unison Cycle · Wood Marimba |
| `[PHYSICS_BADGE]` | Physics engine spec pill | Exact Linear-Harmonic Phase Math · Web Audio |

## How to use it

1. Get the full prompt on the [template page](https://vibefather.ai/templates/pendulum-wave-polyrhythm-audio-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) (VibeFather Pro), or read the public part in [prompt.md](prompt.md).
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A music educator: set BRAND to your studio name, DEFAULT_SCALE to Major Pentatonic, and use the phase scrubber to show students how polyrhythms line up at 25% and 50%.
- A meditation or sound-bath creator: set BRAND to your practice, DEFAULT_SCALE to Lydian Dream, and tune Trail Persistence and Reverb Shimmer for a slower, softer chamber feel.
- A generative-art portfolio: set PHYSICS_BADGE to your own credit line, keep the Top-Down Phase Spiral view as the centerpiece, and save your best compositions as presets.
- A physics classroom demo: set BRAND to your course name and CYCLE_SPEC to your cycle length, then mute individual pendulums to isolate travelling waves and unison alignments.

## FAQ

### How do I make a generative music website with AI that plays sound from pendulum physics?
Start with the Pendulum Wave Polyrhythm Audio Lab prompt on VibeFather and give it to an AI coding agent such as Claude Code, Codex, Cursor or Windsurf. The prompt specifies a 60fps Canvas pendulum wave whose zero-crossings trigger Web Audio marimba, kalimba and celesta notes across five scales. Set BRAND, DEFAULT_SCALE and CYCLE_SPEC to your own values, then run the build and open the static output.

### What can visitors actually do in the Pendulum Wave Polyrhythm Audio Lab?
Visitors press Play to start the pendulum wave and hear each bob crossing the center meridian trigger a pitched note. They can scrub the Cycle Phase Scrubber from 0% to 100%, jump to the 25% Quad Wave, 33% Triple Braid or 50% Double Helix alignment, switch between Wood Marimba, Thumb Kalimba and Glass Celesta, mute individual pendulums, and adjust Trail Persistence and Reverb Shimmer.

### How do I change the musical scales and pendulum count in this audio lab template?
The Pendulum Wave Polyrhythm Audio Lab ships with five scales: Major Pentatonic, Lydian Dream, Japanese Hirajoshi, Minor 9th and Harmonic Overtone. DEFAULT_SCALE sets the initial tuning, and CYCLE_SPEC carries the default cycle note shown in the interface. The prompt describes a simulation of 8 to 20 pendulums whose frequencies increment linearly, so the count and cycle length are set where the pendulum array is built.

### Can I use the Pendulum Wave Polyrhythm Audio Lab for a client project or a commercial release?
The Pendulum Wave Polyrhythm Audio Lab is a Pro template. Commercial and client use needs Pro, which also gives you the full prompt, the publicly shown brief, stack and variables, and the source code of the demos. Free templates' prompts and every DESIGN.md are free for personal, non-commercial use under CC BY-NC 4.0. Every site is in English.

### How do I save and reload favorite pendulum compositions?
The Pendulum Wave Polyrhythm Audio Lab stores saved compositions in the browser with localStorage, prefixed by BRAND_SLUG. Visitors build a pattern with the scale, timbre, pendulum toggles and phase settings, then save it as a preset. Because storage is local to the browser, presets do not travel between devices or visitors, and clearing site data removes them.

### How do I build a pendulum wave polyrhythm audio lab website template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add pendulum-wave-polyrhythm-audio-lab, replace [BRAND], [BRAND_SLUG], [DEFAULT_SCALE] and [CYCLE_SPEC] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the Pendulum Wave Polyrhythm Audio Lab website template demo?
The PhaseChime — Polyrhythmic Pendulum & Kalimba Lab case was built by GPT-6.3 Astra in Codex; the HarmonicArc — Pendulum Wave & Web Audio Instrument case was built by Gemini 4 Neon in Antigravity. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the Pendulum Wave Polyrhythm Audio Lab website template use?
Pendulum Wave Polyrhythm Audio Lab is a single-page website template tailored for music tool and interactive demo, built with React, Tailwind CSS and Vite and tactile sound, canvas animation and micro-interactions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the Pendulum Wave Polyrhythm Audio Lab website template free to use?
Pendulum Wave Polyrhythm Audio Lab is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the Pendulum Wave Polyrhythm Audio Lab website template work on mobile?
Yes. Every Pendulum Wave Polyrhythm Audio Lab build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More More Landing Pages](../../README.md#more-landing-pages) · [Pendulum Wave Polyrhythm Audio Lab on VibeFather](https://vibefather.ai/templates/pendulum-wave-polyrhythm-audio-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
