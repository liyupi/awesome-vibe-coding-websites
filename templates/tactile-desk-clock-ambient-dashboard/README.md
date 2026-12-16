# Tactile Desk Clock Ambient Dashboard

> Mechanical split-flap & analog desk clock with Pomodoro timer, Web Audio chime, and world zones.

<a href="https://vibefather.ai/templates/tactile-desk-clock-ambient-dashboard?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/tactile-desk-clock-ambient-dashboard/afd0b280-8dfc-43b8-b0cf-933e824946c5/webp.82b4170807.webp" width="100%" alt="Tactile Desk Clock Ambient Dashboard — Mechanical Flip-Clock &amp; Ambient Focus Desk App built by Gemini 4 Neon"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/tactile-desk-clock-ambient-dashboard?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文译文](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md)

Tactile Desk Clock Ambient Dashboard is an industrial German-Swiss desktop timepiece and ambient focus companion crafted for designers, writers, and developers who keep a serene clock display open on a secondary monitor or tablet. Opening immediately into a clean, object-like hardware face above the fold, users toggle effortlessly between a Mechanical Split-Flap Flip Clock with crisp animated card halves and a Sweep-Second Swiss Analog Chronograph face. Three machined chassis themes—Warm Studio Ivory, Matte Anodized Obsidian, and Signal Amber—adapt the entire workspace mood, while a one-click Zen Fullscreen mode strips away controls for pure visual calm. Built directly into the timepiece is a tactile Pomodoro Deep-Work Countdown Timer (25, 50, or 15 minutes) paired with an optional pure Web Audio API mechanical escapement tick and warm brass bell chime that starts strictly on user gesture with an always-visible Mute toggle. Along the lower rail sit four customizable World City Time Zones and a restrained 3-item Today's Focus Queue persisted in localStorage so your single highest-leverage tasks stay quietly visible beside the clock. Built with Vite, React, TypeScript, Tailwind CSS, and self-hosted Space Grotesk and JetBrains Mono fonts, the entire desk companion runs offline with zero backend dependencies.

| | |
|---|---|
| Category | [Games, 3D & Interactive Toys](../../README.md#games-3d--interactive-toys) |
| Site type | [Personal Site](../../types/personal.md), [Interactive Toy](../../types/toy.md) |
| Style | [Swiss](../../styles/swiss.md), [Minimal](../../styles/minimal.md), [Retro](../../styles/retro.md) |
| Effects | Tactile Sound, Micro-interactions |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/gemini.svg" width="13" height="13" alt=""> [Gemini 4 Neon](../../models/gemini-4-neon.md) in Antigravity |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/tactile-desk-clock-ambient-dashboard?case=afd0b280-8dfc-43b8-b0cf-933e824946c5&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/tactile-desk-clock-ambient-dashboard/afd0b280-8dfc-43b8-b0cf-933e824946c5/shot_desktop.01b2da2781.webp" width="100%" alt="Tactile Desk Clock Ambient Dashboard — Chrono 04 — Studio Flip &amp; Focus Clock, built by Gemini 4 Neon in Antigravity"></a><br>
<b>Chrono 04 — Studio Flip &amp; Focus Clock</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/gemini.svg" width="12" height="12" alt="">&nbsp;Gemini 4 Neon in Antigravity · <a href="https://vibefather.ai/templates/tactile-desk-clock-ambient-dashboard?case=afd0b280-8dfc-43b8-b0cf-933e824946c5&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Instrument brand name | Chrono 04 |
| `[MODEL_MARK]` | Chassis silkscreen mark | CH-04 AMBIENT TIMEPIECE |
| `[DEFAULT_FACE]` | Startup clock face | Mechanical Split-Flap |
| `[DEFAULT_CITY_GROUP]` | World clock cities | San Francisco · London · Zurich · Tokyo |

## How to use it

1. Copy [prompt.md](prompt.md), or run `npx vibefather add tactile-desk-clock-ambient-dashboard` in your project.
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A writer's daily focus page: set the brand to your name, keep the 50 minute Deep Work preset, and list your three writing tasks in the Focus Queue each morning.
- A design studio's second-monitor display: use the Signal Yellow chassis, set the city group to your client cities, and stamp your own mark on the bezel.
- A remote team's shared tablet: set the world zones to teammates' cities and use the Pomodoro timer for standup or co-working blocks.
- A personal branding site: rename the brand to your handle, choose the Analog Dial as the startup face, and keep Zen Fullscreen as the default view.

## FAQ

### What does the Tactile Desk Clock Ambient Dashboard include besides the clock?
The Tactile Desk Clock Ambient Dashboard combines a split-flap flip clock and a Swiss analog chronograph face with a Pomodoro timer offering 25, 50 and 15 minute presets, a synthesized Web Audio tick and brass bell chime, four world city time zones with day and night indicators, and a three-item Today's Focus Queue saved in localStorage. Everything runs offline in one page.

### How do I change the clock face, chassis finish and time format?
The Tactile Desk Clock Ambient Dashboard switches faces through the Face Switcher in the top control bar, toggling between Flip Clock and Analog Dial. The same bar holds the 12h and 24h toggle, three Chassis Finish dots for Warm Ivory, Matte Obsidian and Signal Yellow, the audio Mute control and the Zen Focus Fullscreen button. Zen Mode fades the chrome until you hover or press Esc.

### Can I customize the brand name and world city time zones in this template?
Yes. The Tactile Desk Clock Ambient Dashboard exposes a brand name variable defaulting to Chrono 04, a chassis silkscreen mark defaulting to CH-04 AMBIENT TIMEPIECE, a startup face variable and a city group variable defaulting to San Francisco, London, Zurich and Tokyo. Edit these in the content file and rewrite the headings and labels to match your own instrument.

### Does the clock chime or tick automatically when the page loads?
No. The Tactile Desk Clock Ambient Dashboard initializes audio strictly inside user click handlers, so nothing plays on load. The mechanical escapement tick and the warm brass bell chime are synthesized locally with the Web Audio API, with no external audio files, and an always-visible Mute toggle sits in the top control bar so you can silence both.

### How do I add the Tactile Desk Clock Ambient Dashboard to a project?
Run npx vibefather add tactile-desk-clock-ambient-dashboard to pull the template into your project, then install dependencies and start the Vite dev server. The Tactile Desk Clock Ambient Dashboard is free to use with its prompt for personal, non-commercial work under CC BY-NC 4.0, while commercial or client use requires a VibeFather Pro license.

### How do I build a tactile desk clock ambient dashboard template with AI?
Copy the prompt from this page or run npx vibefather add tactile-desk-clock-ambient-dashboard, replace [BRAND], [MODEL_MARK], [DEFAULT_FACE] and [DEFAULT_CITY_GROUP] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the Tactile Desk Clock Ambient Dashboard template demo?
The Chrono 04 — Studio Flip & Focus Clock case was built by Gemini 4 Neon in Antigravity. Each build used the published prompt with nothing added.

### What tech stack and pages does the Tactile Desk Clock Ambient Dashboard template use?
Tactile Desk Clock Ambient Dashboard is a single-page website template tailored for fun & play and personal branding, built with Tailwind CSS and React and tactile sound and micro-interactions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the Tactile Desk Clock Ambient Dashboard template for a client or a business?
The Tactile Desk Clock Ambient Dashboard template prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the Tactile Desk Clock Ambient Dashboard template work on mobile?
Yes. Every Tactile Desk Clock Ambient Dashboard build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More Games, 3D & Interactive Toys](../../README.md#games-3d--interactive-toys) · [Tactile Desk Clock Ambient Dashboard on VibeFather](https://vibefather.ai/templates/tactile-desk-clock-ambient-dashboard?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
