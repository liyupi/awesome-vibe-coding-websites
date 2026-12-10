# Engineering Tech Talk Slide Deck

> A dark 12-slide conference engineering talk deck with interactive architecture, code diffs, and live benchmarks.

<a href="https://vibefather.ai/templates/engineering-tech-talk-slide-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/engineering-tech-talk-slide-deck/f0ca5083-9f6d-4499-8124-49e3d3e38783/webp.b146ed654e.webp" width="100%" alt="Engineering Tech Talk Slide Deck — Dark Engineering Conference Talk Slide Deck built by GLM-5.4 and Gemini 4 Neon"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/engineering-tech-talk-slide-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文译文](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md)

Crafted for staff engineers, systems architects, and developer advocates delivering technical conference talks, this dark-mode 12-slide presentation deck makes distributed systems concepts tactile on stage and readable in the browser. Set on an obsidian background accented with terminal mint, electric cyan, and muted slate typography, it replaces static screenshot slides with live interactive diagrams and hand-styled syntax-highlighted code diffs. The talk follows a realistic engineering case study about scaling a high-throughput real-time event pipeline past one million messages per second while cutting tail latency. Speakers open with a stark title slide and scale bottleneck telemetry before stepping into an interactive SVG distributed architecture diagram where clicking any stage—from edge ingest and partition router to ring-buffer worker and columnar sink—highlights packet paths and displays live throughput and queue-depth specs. Dedicated engineering slides present side-by-side before-and-after p99 latency and throughput charts, two syntax-highlighted code diff walkthroughs with selectable line callouts explaining lock-free batching and backpressure, and a live toggleable benchmark slide comparing queue engines across payloads. Closing slides share candid post-mortem lessons learned, operational guardrails, and a developer Q&A slide complete with a code-drawn geometric QR card and repository links. Standard web deck controls include keyboard, spacebar, and touch-swipe navigation, a bottom progress bar, a G-key thumbnail overview grid, an N-key speaker notes drawer with a talk timer, F-key fullscreen mode, and a high-contrast print stylesheet. Replace the talk title, speaker handle, system name, and code snippets in one TypeScript data file to adapt the deck for your next conference.

| | |
|---|---|
| Category | [Interactive Explainers & Slides](../../README.md#interactive-explainers--slides) |
| Site type | [Slide Deck](../../types/slides.md), [Docs](../../types/docs.md) |
| Style | [Terminal](../../styles/terminal.md), [Dark](../../styles/dark.md) |
| Effects | Page Transitions, Micro-interactions |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 1 |
| Built with | <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/zcode.svg"><img src="https://vibefather.ai/icons/tools/zcode.svg" width="13" height="13" alt=""></picture> [GLM-5.4](../../models/glm-5-4.md) in ZCode, <img src="https://vibefather.ai/icons/tools/gemini.svg" width="13" height="13" alt=""> [Gemini 4 Neon](../../models/gemini-4-neon.md) in Antigravity |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/engineering-tech-talk-slide-deck?case=f0ca5083-9f6d-4499-8124-49e3d3e38783&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/engineering-tech-talk-slide-deck/f0ca5083-9f6d-4499-8124-49e3d3e38783/shot_desktop.f3d7cafe4c.webp" width="100%" alt="Engineering Tech Talk Slide Deck — Distributed SQL query engine talk, built by GLM-5.4 in ZCode"></a><br>
<b>Distributed SQL query engine talk</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/zcode.svg"><img src="https://vibefather.ai/icons/tools/zcode.svg" width="12" height="12" alt=""></picture>&nbsp;GLM-5.4 in ZCode · <a href="https://vibefather.ai/templates/engineering-tech-talk-slide-deck?case=f0ca5083-9f6d-4499-8124-49e3d3e38783&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/engineering-tech-talk-slide-deck?case=6ea57c54-a834-4597-852a-15465159b0f5&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/engineering-tech-talk-slide-deck/6ea57c54-a834-4597-852a-15465159b0f5/shot_desktop.7b5537298e.webp" width="100%" alt="Engineering Tech Talk Slide Deck — Real-time event pipeline talk, built by Gemini 4 Neon in Antigravity"></a><br>
<b>Real-time event pipeline talk</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/gemini.svg" width="12" height="12" alt="">&nbsp;Gemini 4 Neon in Antigravity · <a href="https://vibefather.ai/templates/engineering-tech-talk-slide-deck?case=6ea57c54-a834-4597-852a-15465159b0f5&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | System or platform name | FluxPipe |
| `[TALK_TITLE]` | Conference talk title | Scaling Real-Time Event Pipelines to 1.4M msg/sec |
| `[SPEAKER_NAME]` | Speaker name | Marcus Chen |
| `[SPEAKER_ROLE]` | Speaker title | Staff Systems Engineer |
| `[HANDLE]` | Speaker handle / domain | @mchen.systems |

## How to use it

1. Copy [prompt.md](prompt.md), or run `npx vibefather add engineering-tech-talk-slide-deck` in your project.
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A staff engineer at a payments company: set BRAND to your ledger service, swap the pipeline stages for authorization, capture and settlement, and replace the code diffs with your own idempotency fix.
- A developer advocate running a conference workshop: keep the 12-slide structure, change TALK_TITLE and SPEAKER_ROLE, and rewrite the benchmark toggles to compare your SDK versions.
- An SRE team presenting a post-incident review: use the root cause and post-mortem slides for your outage timeline, and turn the architecture diagram stages into your own service map.
- A platform team pitching an internal migration: set BRAND to your new queue, use the before-and-after charts for old versus new latency, and link the Q&A QR card to your design doc.

## FAQ

### What slides are included in the Engineering Tech Talk Slide Deck template?
The Engineering Tech Talk Slide Deck template is a 12-slide deck: a title slide with a telemetry preview card, scale and bottleneck stats, root cause anatomy, an interactive distributed architecture diagram, before-and-after p99 latency and throughput charts, two code diff walkthroughs with line callouts, a toggleable benchmark slide, post-mortem lessons, operational guardrails, and a Q&A slide with a geometric QR card. The deck is built for a 35-minute systems track talk.

### How do I customize the talk title, speaker name and system name in this deck?
Change the BRAND, HANDLE, TALK_TITLE, SPEAKER_NAME and SPEAKER_ROLE variables in the TypeScript data file that holds all talk copy. The default values are FluxPipe, @mchen.systems, Scaling Real-Time Event Pipelines to 1.4M msg/sec, Marcus Chen and Staff Systems Engineer. Replacing those variables updates the cover, closing slides and Q&A slide. You should also rewrite the case-study copy, code snippets and benchmark numbers to match your own system.

### How do I use the speaker notes, timer and presentation controls during a live talk?
The Engineering Tech Talk Slide Deck template includes standard web deck controls: keyboard arrows and spacebar advance slides, touch swipe works on mobile, and a bottom progress bar shows the current slide index. Press G for a thumbnail overview grid, N for the speaker notes drawer with a talk timer, and F for fullscreen. A print stylesheet produces a high-contrast PDF with one slide per landscape page.

### Can I present the Engineering Tech Talk Slide Deck template directly in a browser at a conference?
Yes. The Engineering Tech Talk Slide Deck template builds to static files with no backend or external APIs, so it runs from any static host or a local build opened in a browser. The 16:9 stage is centered on desktop with a dark obsidian canvas, and the interactive SVG architecture diagram, code diffs and benchmark toggles are all clickable during the talk. Keep a print PDF as a backup if conference Wi-Fi is unreliable.

### What should I change first to adapt this deck for my own engineering case study?
Start with the five variables in the talk data file, then replace the production bottleneck numbers on the stats slide and the three root cause panels with your own incident. Update the five architecture stages in the interactive diagram, the before-and-after latency and throughput charts, and the two code diff walkthroughs so the line callouts point to your real optimizations. The benchmark slide and post-mortem lessons are the last copy to rewrite.

### How do I build an engineering tech talk slide deck template with AI?
Copy the prompt from this page or run npx vibefather add engineering-tech-talk-slide-deck, replace [BRAND], [TALK_TITLE], [SPEAKER_NAME] and [SPEAKER_ROLE] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the Engineering Tech Talk Slide Deck template demo?
The Distributed SQL query engine talk case was built by GLM-5.4 in ZCode; the Real-time event pipeline talk case was built by Gemini 4 Neon in Antigravity. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the Engineering Tech Talk Slide Deck template use?
Engineering Tech Talk Slide Deck is a single-page website template tailored for teaching & explaining and showcasing work, built with Tailwind CSS and React and page transitions and micro-interactions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the Engineering Tech Talk Slide Deck template for a client or a business?
The Engineering Tech Talk Slide Deck template prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the Engineering Tech Talk Slide Deck template work on mobile?
Yes. Every Engineering Tech Talk Slide Deck build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More Interactive Explainers & Slides](../../README.md#interactive-explainers--slides) · [Engineering Tech Talk Slide Deck on VibeFather](https://vibefather.ai/templates/engineering-tech-talk-slide-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
