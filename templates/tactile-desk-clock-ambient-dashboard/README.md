# Tactile Desk Clock Ambient Dashboard

> Mechanical split-flap & analog desk clock with Pomodoro timer, Web Audio chime, and world zones.

<a href="https://vibefather.ai/templates/tactile-desk-clock-ambient-dashboard?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/tactile-desk-clock-ambient-dashboard/08deb368-9c26-4724-bf0d-160731bbca0d/webp.e5501f5ac2.webp" width="100%" alt="Tactile Desk Clock Ambient Dashboard — Mechanical Flip-Clock &amp; Ambient Focus Desk App built by GPT-6.3 Astra and Gemini 4 Neon"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/tactile-desk-clock-ambient-dashboard?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Tactile Desk Clock Ambient Dashboard is an industrial German-Swiss desktop timepiece and ambient focus companion crafted for designers, writers, and developers who keep a serene clock display open on a secondary monitor or tablet. Opening immediately into a clean, object-like hardware face above the fold, users toggle effortlessly between a Mechanical Split-Flap Flip Clock with crisp animated card halves and a Sweep-Second Swiss Analog Chronograph face. Three machined chassis themes—Warm Studio Ivory, Matte Anodized Obsidian, and Signal Amber—adapt the entire workspace mood, while a one-click Zen Fullscreen mode strips away controls for pure visual calm. Built directly into the timepiece is a tactile Pomodoro Deep-Work Countdown Timer (25, 50, or 15 minutes) paired with an optional pure Web Audio API mechanical escapement tick and warm brass bell chime that starts strictly on user gesture with an always-visible Mute toggle. Along the lower rail sit four customizable World City Time Zones and a restrained 3-item Today's Focus Queue persisted in localStorage so your single highest-leverage tasks stay quietly visible beside the clock. Built with Vite, React, TypeScript, Tailwind CSS, and self-hosted Space Grotesk and JetBrains Mono fonts, the entire desk companion runs offline with zero backend dependencies.

| | |
|---|---|
| Category | [Games, 3D & Interactive Toys](../../README.md#games-3d--interactive-toys) |
| Site type | [Interactive Toy](../../types/toy.md), [Personal Site](../../types/personal.md) |
| Style | [Swiss](../../styles/swiss.md), [Minimal](../../styles/minimal.md), [Retro](../../styles/retro.md) |
| Effects | Micro-interactions, Tactile Sound |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 1 |
| Built with | <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="13" height="13" alt=""></picture> [GPT-6.3 Astra](../../models/gpt-6-3-astra.md) in Codex, <img src="https://vibefather.ai/icons/tools/gemini.svg" width="13" height="13" alt=""> [Gemini 4 Neon](../../models/gemini-4-neon.md) in Antigravity |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/tactile-desk-clock-ambient-dashboard?case=08deb368-9c26-4724-bf0d-160731bbca0d&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/tactile-desk-clock-ambient-dashboard/08deb368-9c26-4724-bf0d-160731bbca0d/shot_desktop.47cf73959c.webp" width="100%" alt="Tactile Desk Clock Ambient Dashboard — Taktwerk — Swiss Desk Chronograph, built by GPT-6.3 Astra in Codex"></a><br>
<b>Taktwerk — Swiss Desk Chronograph</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="12" height="12" alt=""></picture>&nbsp;GPT-6.3 Astra in Codex · <a href="https://vibefather.ai/templates/tactile-desk-clock-ambient-dashboard?case=08deb368-9c26-4724-bf0d-160731bbca0d&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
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

- A freelance designer's focus station: set BRAND to your studio name and swap the three focus tasks for the day's client deliverables.
- A writer's desk companion: keep the Analog Dial as DEFAULT_FACE and set DEFAULT_CITY_GROUP to your publisher's cities for deadline awareness.
- A remote team's shared ambient screen: label MODEL_MARK with your team name and set the four world zones to where teammates work.
- A hardware or product studio's lobby display: use the Signal Yellow chassis and put the current build or launch name in the focus queue.

## FAQ

### How do I change the brand name, clock face and world cities in the Tactile Desk Clock Ambient Dashboard?
The Tactile Desk Clock Ambient Dashboard is driven by four variables. Set BRAND to your instrument name, MODEL_MARK to the short silkscreen badge on the bezel, DEFAULT_FACE to either Mechanical Split-Flap or the Analog Dial, and DEFAULT_CITY_GROUP to the four world zones you want in the lower rail. Replace the default copy in the content file so headlines and labels match your values.

### Does the Tactile Desk Clock Ambient Dashboard play sound automatically, and can I turn the tick and chime off?
The Tactile Desk Clock Ambient Dashboard does not autoplay audio. Its mechanical escapement tick and brass bell chime are synthesized in the browser with the Web Audio API and start only after you click, so nothing fires on page load. A Mute toggle stays visible at all times, and you can silence the tick and chime while keeping the Pomodoro timer running.

### Can I use the Tactile Desk Clock Ambient Dashboard offline on a tablet or second monitor?
Yes. The Tactile Desk Clock Ambient Dashboard is a static Vite and React build with no backend, no external APIs and self-hosted fonts, so it runs entirely in the browser. Build it once, open the page on a tablet or secondary monitor, and the split-flap or analog face, Pomodoro timer, world city strip and focus queue keep working without a network connection.

### How does the Pomodoro timer and Today's Focus Queue work in the Tactile Desk Clock Ambient Dashboard?
The Pomodoro bay in the Tactile Desk Clock Ambient Dashboard offers three presets: 25m Focus, 50m Deep Work and 15m Rest, with Start, Pause and Reset buttons and a circular progress arc. The Today's Focus Queue holds three tasks beside the clock; you add, check off and clear completed items, and they persist in localStorage so they stay visible across reloads.

### Is the Tactile Desk Clock Ambient Dashboard template free, and which AI tools can build it?
The Tactile Desk Clock Ambient Dashboard is a free template. Its prompt and DESIGN.md are free for personal, non-commercial use under CC BY-NC 4.0, while commercial or client work needs a VibeFather Pro license. The published demos were built by Gemini 4 Neon in Antigravity and GPT-6.3 Astra in Codex, and you can also paste the prompt into Claude Code, Cursor, Windsurf or GitHub Copilot.

### How do I build a tactile desk clock ambient dashboard template with AI?
Copy the prompt from this page or run npx vibefather add tactile-desk-clock-ambient-dashboard, replace [BRAND], [MODEL_MARK], [DEFAULT_FACE] and [DEFAULT_CITY_GROUP] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the Tactile Desk Clock Ambient Dashboard template demo?
The Taktwerk — Swiss Desk Chronograph case was built by GPT-6.3 Astra in Codex; the Chrono 04 — Studio Flip & Focus Clock case was built by Gemini 4 Neon in Antigravity. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the Tactile Desk Clock Ambient Dashboard template use?
Tactile Desk Clock Ambient Dashboard is a single-page website template tailored for fun & play and personal branding, built with React and Tailwind CSS and micro-interactions and tactile sound. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the Tactile Desk Clock Ambient Dashboard template for a client or a business?
The Tactile Desk Clock Ambient Dashboard template prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the Tactile Desk Clock Ambient Dashboard template work on mobile?
Yes. Every Tactile Desk Clock Ambient Dashboard build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More Games, 3D & Interactive Toys](../../README.md#games-3d--interactive-toys) · [Tactile Desk Clock Ambient Dashboard on VibeFather](https://vibefather.ai/templates/tactile-desk-clock-ambient-dashboard?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
