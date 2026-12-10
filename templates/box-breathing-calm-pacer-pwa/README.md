# Box Breathing & Calm Pacer PWA <sup>PRO</sup>

> Zero-bezel daylight eucalyptus mobile breathwork PWA guiding Box, Physiological Sigh, and 4-7-8 cycles with Web Audio singing-bowl cues.

<a href="https://vibefather.ai/templates/box-breathing-calm-pacer-pwa?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/box-breathing-calm-pacer-pwa/bc66076e-043c-44d1-b889-160f91cabfc5/webp.98aec8decb.webp" width="100%" alt="Box Breathing &amp; Calm Pacer PWA — Breathwork &amp; Box Breathing Pacer PWA built by Gemini 4 Neon"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/box-breathing-calm-pacer-pwa?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文译文](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md)

A serene, zero-bezel daylight botanical mobile PWA crafted for mindful breathing, nervous-system down-regulation, and daily calm streaks. Styled in Morning Mist Paper, Deep Eucalyptus Ink, Calm Sage Ring, Warm Sand Hold, and Slate Exhale (strictly edge-to-edge on mobile with zero fake iPhone bezel, expanding cleanly to a tranquil centered canvas on desktop), it guides 4 evidence-backed protocols (`Box 4-4-4-4 Focus`, `Physiological Sigh 2+1-6`, `4-7-8 Evening Calm`, `Coherent 5.5s Resonance`) plus a **Custom Phase Ratio Builder**, animated by a silky **60fps Expanding Organic Breath Mandala SVG** with synchronized phase countdown, cycle tracker, optional native **Web Audio Tibetan Singing-Bowl Harmonic Chimes** on phase transitions (zero external audio files!), pre/post session calmness check-in, and a `localStorage` 14-day calm-minutes ledger.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) |
| Site type | [Mobile App](../../types/mobile-app.md) |
| Style | [Minimal](../../styles/minimal.md), [Tactile](../../styles/tactile.md), [Light](../../styles/light.md) |
| Effects | Tactile Sound, Local Storage, Canvas Animation |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/gemini.svg" width="13" height="13" alt=""> [Gemini 4 Neon](../../models/gemini-4-neon.md) in Antigravity |
| Access | Pro — brief, stack and variables are public; [full prompt with VibeFather Pro](https://vibefather.ai/templates/box-breathing-calm-pacer-pwa?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/box-breathing-calm-pacer-pwa?case=bc66076e-043c-44d1-b889-160f91cabfc5&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/box-breathing-calm-pacer-pwa/bc66076e-043c-44d1-b889-160f91cabfc5/shot_desktop.af13a96b09.webp" width="100%" alt="Box Breathing &amp; Calm Pacer PWA — StillLung — Mindful Breathwork &amp; Box Pacer PWA, built by Gemini 4 Neon in Antigravity"></a><br>
<b>StillLung — Mindful Breathwork &amp; Box Pacer PWA</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/gemini.svg" width="12" height="12" alt="">&nbsp;Gemini 4 Neon in Antigravity · <a href="https://vibefather.ai/templates/box-breathing-calm-pacer-pwa?case=bc66076e-043c-44d1-b889-160f91cabfc5&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Breathwork PWA name | StillLung |
| `[BRAND_SLUG]` | Lowercase domain handle | stilllung |
| `[DEFAULT_PROTOCOL]` | Default active breathing cadence | Box 4-4-4-4 · Focused Equilibrium |
| `[SESSION_GOAL]` | Daily session goal pill | 3–5 Min Daily Reset |
| `[CHIME_LABEL]` | Audio cue toggle description | Synthesized Singing-Bowl Cues |

## How to use it

1. Get the full prompt on the [template page](https://vibefather.ai/templates/box-breathing-calm-pacer-pwa?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) (VibeFather Pro), or read the public part in [prompt.md](prompt.md).
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A meditation teacher: set BRAND to your studio name and DEFAULT_PROTOCOL to Coherent 5.5s Resonance so beginners land on the gentlest cadence.
- A sleep-focused app: make 4-7-8 Evening Calm the default protocol, set SESSION_GOAL to a nightly wind-down target and soften the chime toggle label.
- An athlete recovery tool: keep the Custom Phase Ratio Builder as the main draw and rewrite the Journal copy around pre- and post-training resets.
- A workplace wellbeing pilot: set BRAND to the company program, use the pre and post session calmness check-in to show staff the effect of a three-minute break.

## FAQ

### What breathing protocols does the Box Breathing & Calm Pacer PWA template include?
The Box Breathing & Calm Pacer PWA template ships with four guided protocols: Box 4-4-4-4 Focus, Physiological Sigh 2+1-6, 4-7-8 Evening Calm and Coherent 5.5s Resonance. A Custom Phase Ratio Builder lets you set your own inhale, hold, exhale and hold timings. The active protocol label comes from the DEFAULT_PROTOCOL variable, set to Box 4-4-4-4 Focused Equilibrium by default.

### How do the singing-bowl chimes work without any audio files?
The Box Breathing & Calm Pacer PWA template synthesizes its chimes in the browser with the Web Audio API, layering a fundamental tone with a detuned overtone and a soft exponential decay. No external audio files are loaded, so nothing extra to host or license. The CHIME_LABEL variable names the toggle in the interface, defaulting to Synthesized Singing-Bowl Cues.

### Where does the breathing app store a user's practice history?
The Box Breathing & Calm Pacer PWA template keeps a 14-day calm-minutes ledger in the browser's localStorage, under a key prefixed by the BRAND_SLUG variable. There is no backend, no account and no server code, so practice data stays on the device. The Journal tab shows the heatmap, and changing BRAND_SLUG gives the app its own storage namespace.

### Can I use the Box Breathing & Calm Pacer PWA template for a client wellness app?
Commercial and client use of the Box Breathing & Calm Pacer PWA template requires Pro, because the template itself is a Pro template. Pro members see the full prompt and get the source code of the demos, which is what you need to rebrand it for a client. Free prompts and DESIGN.md files cover personal, non-commercial use only.

### What should I change first when rebranding the breathwork app?
Start with the variables: set BRAND to your app name, BRAND_SLUG to a lowercase handle for the storage key, DEFAULT_PROTOCOL to the cadence you want open on launch, SESSION_GOAL to your daily target pill and CHIME_LABEL to the wording of the sound toggle. Then rewrite the headlines and labels in the content file so the copy matches the new brand.

### How do I build a box breathing & calm pacer PWA website template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add box-breathing-calm-pacer-pwa, replace [BRAND], [BRAND_SLUG], [DEFAULT_PROTOCOL] and [SESSION_GOAL] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the Box Breathing & Calm Pacer PWA website template demo?
The StillLung — Mindful Breathwork & Box Pacer PWA case was built by Gemini 4 Neon in Antigravity. Each build used the published prompt with nothing added.

### What tech stack and pages does the Box Breathing & Calm Pacer PWA website template use?
Box Breathing & Calm Pacer PWA is a single-page website template tailored for habit tracker and health, built with Tailwind CSS, React and Vite and tactile sound, local storage and canvas animation. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the Box Breathing & Calm Pacer PWA website template free to use?
Box Breathing & Calm Pacer PWA is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the Box Breathing & Calm Pacer PWA website template work on mobile?
Yes. Every Box Breathing & Calm Pacer PWA build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) · [Box Breathing & Calm Pacer PWA on VibeFather](https://vibefather.ai/templates/box-breathing-calm-pacer-pwa?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
