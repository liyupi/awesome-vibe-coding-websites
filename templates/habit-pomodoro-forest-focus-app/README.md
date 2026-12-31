# Habit Pomodoro Botanical Focus App

> Dial a tactile botanical Pomodoro timer, grow procedural plants, and curate an isometric focus conservatory.

<a href="https://vibefather.ai/templates/habit-pomodoro-forest-focus-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/habit-pomodoro-forest-focus-app/c0ac3854-b430-48c9-9dfd-f43accbe2c5b/webp.ab594a80e0.webp" width="100%" alt="Habit Pomodoro Botanical Focus App — Tactile Botanical Focus &amp; Habit App built by GPT-6.3 Astra"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/habit-pomodoro-forest-focus-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Habit Pomodoro Botanical Focus App is a responsive, mobile-first focus studio and habit conservatory designed for students, writers, developers, and independent creators who prefer calm visual progression over harsh countdown clocks. Rather than wrapping the interface inside a decorative device frame, the entire viewport acts as a sunlit warm-paper workspace that adapts fluidly from a thumb-friendly mobile bottom tab bar to a spacious desktop navigation rail and split conservatory stage. At the center of the experience sits a tactile circular Pomodoro dial spanning 15 to 90 minutes paired with a real-time procedural SVG and Canvas botanical engine. Choosing among four distinct species—Monstera Deliciosa, Golden Ginkgo, Hinoki Bonsai, and Velvet Moss Fern—lets users watch a seed sprout, unfurl foliage, and bloom as their session advances, with an optional accelerated preview mode to test the full growth arc immediately. Subtle focus soundscapes including greenhouse rain, pentatonic wind chimes, leaf rustle, and mechanical dial detents are synthesized locally through the Web Audio API with zero external audio downloads and a clear mute control in the top bar. Completed sessions populate an interactive isometric greenhouse terrace, update a dateless rolling cadence streak grid and focus-tag breakdown ring, and record reflections in a searchable field journal backed by localStorage. A built-in canvas studio renders watermark-free 2x PNG garden cards offline for sharing milestones. Every label, species description, default goal, and starter session lives inside one clean content module so builders can customize the brand, plant lineup, or focus tags in minutes.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../categories/saas-ai-apps.md) |
| Site type | [Mobile App](../../types/mobile-app.md) |
| Style | [Warm Paper](../../styles/warm-paper.md), [Tactile](../../styles/tactile.md), [Minimal](../../styles/minimal.md) |
| Effects | Micro-interactions, Generative / Canvas, Tactile Sound |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 4 |
| Built with | <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="13" height="13" alt=""></picture> [GPT-6.3 Astra](../../models/gpt-6-3-astra.md) in Codex |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/habit-pomodoro-forest-focus-app?case=c0ac3854-b430-48c9-9dfd-f43accbe2c5b&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/habit-pomodoro-forest-focus-app/c0ac3854-b430-48c9-9dfd-f43accbe2c5b/shot_desktop.6239a0415b.webp" width="100%" alt="Habit Pomodoro Botanical Focus App — Botanical focus studio, built by GPT-6.3 Astra in Codex"></a><br>
<b>Botanical focus studio</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="12" height="12" alt=""></picture>&nbsp;GPT-6.3 Astra in Codex · <a href="https://vibefather.ai/templates/habit-pomodoro-forest-focus-app?case=c0ac3854-b430-48c9-9dfd-f43accbe2c5b&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | App name | Canopy Focus |
| `[BRAND_SLUG]` | Storage and export slug | canopy-focus |
| `[TAGLINE]` | Short sanctuary motto | Grow calm deep work, one rooted session at a time |
| `[DAILY_GOAL_MINUTES]` | Default daily focus goal (minutes) | 120 |
| `[DEFAULT_SPECIES]` | Starter botanical species | Monstera Deliciosa |

## How to use it

1. Copy [prompt.md](prompt.md), or run `npx vibefather add habit-pomodoro-forest-focus-app` in your project.
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A student study group: set [BRAND] to your club name, raise [DAILY_GOAL_MINUTES] for exam weeks and swap the focus tags for subject names like Biology or Calculus.
- A writing studio: change [TAGLINE] to your editorial motto, set [DEFAULT_SPECIES] to Golden Ginkgo and use the field journal for daily word-count reflections.
- A therapy or wellness practice: rename the focus tags to breathing, journaling and rest, and point the garden card presets at your practice name for client check-ins.
- An indie maker shipping a side project: set [BRAND_SLUG] to your product slug, keep the isometric conservatory as a progress log and share exported garden cards on your build updates.

## FAQ

### Is the Habit Pomodoro Botanical Focus App template free to use?
The Habit Pomodoro Botanical Focus App template is free, and its prompt and DESIGN.md are licensed for personal, non-commercial use. Commercial or client work requires Pro. The live demo built from the prompt by GPT-6.3 Astra in Codex is openly viewable, and the template shows the brief, stack and published prompt so you can judge the fit before you commit.

### Where does the Pomodoro app keep my focus sessions and conservatory data?
The Habit Pomodoro Botanical Focus App stores completed sessions, the isometric conservatory, rolling streak rows and field journal notes in the browser's localStorage under a key built from the brand slug. There is no backend, server code or external API, so data stays on the device and a clean reset helper clears it when you want a fresh start.

### How do I change the plant species, dial range or daily focus goal in the template?
Every species entry, focus tag, starter conservatory specimen, starter journal log and garden card preset lives in one content module, so you edit the brand name, slug, tagline, daily goal in minutes and default species there and the whole app updates. The circular dial covers sessions from 15 to 90 minutes, and the four species are Monstera Deliciosa, Golden Ginkgo, Hinoki Bonsai and Velvet Moss Fern.

### Does the focus timer app need audio files or a backend to play rain and chimes?
The Habit Pomodoro Botanical Focus App synthesizes greenhouse rain, pentatonic wind chimes, leaf rustle and mechanical dial detents locally through the Web Audio API, so there are no audio downloads. The audio context is created only after a user gesture, and a sound toggle sits in the top bar. The build outputs static files, so any static host serves it.

### What can the built-in garden card studio export?
The Habit Pomodoro Botanical Focus App includes a canvas studio that renders watermark-free 2x PNG garden cards offline for sharing focus milestones. Card presets and the tagline used on the default card live in the same content module, so you can adjust the wording and brand name before exporting. The four views are Focus, Conservatory, Rhythm and Garden Card.

### How do I build a habit pomodoro botanical focus app template with AI?
Copy the prompt from this page or run npx vibefather add habit-pomodoro-forest-focus-app, replace [BRAND], [BRAND_SLUG], [TAGLINE] and [DAILY_GOAL_MINUTES] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the Habit Pomodoro Botanical Focus App template demo?
The Botanical focus studio case was built by GPT-6.3 Astra in Codex. Each build used the published prompt with nothing added.

### What tech stack and pages does the Habit Pomodoro Botanical Focus App template use?
Habit Pomodoro Botanical Focus App is a 4-page website template tailored for data & metrics and fun & play, built with React and Tailwind CSS and micro-interactions, generative / canvas and tactile sound. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the Habit Pomodoro Botanical Focus App template for a client or a business?
The Habit Pomodoro Botanical Focus App template prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the Habit Pomodoro Botanical Focus App template work on mobile?
Yes. Every Habit Pomodoro Botanical Focus App build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All assets](../../README.md) · [More SaaS, AI & App Sites](../../categories/saas-ai-apps.md) · [Habit Pomodoro Botanical Focus App on VibeFather](https://vibefather.ai/templates/habit-pomodoro-forest-focus-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
