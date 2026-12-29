# Neo-Brutalist Tactile Task Card

> Warm cream neo-brutalist interactive task card with 2px ink borders, pressable offset shadow, priority cycler, and spring checklist.

<a href="https://vibefather.ai/templates/neo-brutalist-tactile-task-card?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/neo-brutalist-tactile-task-card/5a479e77-af4f-4bf2-9407-cbe7b737258b/webp.1cd02618ff.webp" width="100%" alt="Neo-Brutalist Tactile Task Card — Neo-Brutalist Interactive Task Card UI built by Claude Opus 5.6"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/neo-brutalist-tactile-task-card?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Neo-Brutalist Tactile Task Card is a pure-stage interactive UI component crafted for playful product teams, kanban workspaces, sprint trackers, and indie maker dashboards that trade generic soft shadows for crisp print-inspired graphic craft. Centered solo on a pure warm cream studio canvas (#FDFAF3) with zero permanent headers, sidebars, or footers, the card commands immediate visual clarity with razor-sharp 2px solid ink borders (#141414) and a physical hard-offset drop shadow that genuinely depresses into the page when pressed. Clicking the interactive priority badge cycles smoothly between Urgent in vivid vermilion, High in vivid signal yellow, and Normal in vivid emerald with a spring stamp detent and synchronized header stripe shift. Inside, a spring-animated checklist opens pre-populated with realistic sprint subtasks where checking off items sweeps a crisp horizontal ink strike-through across the label, pops an animated checkmark square in vivid emerald, smoothly advances the chunky tabular completion progress meter, and triggers an optional gesture-gated Web Audio tactile pop. A built-in inline add-subtask input lets visitors type and press Enter to append new subtasks right on the card with immediate spring bounce and progress recalculation. Optional studio paper finishes, shadow offset sliders, border weight toggles, and a one-click Copy TSX drawer stay folded inside a minimal bottom-right floating corner pill wrapped in data-vf-stage-chrome.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) |
| Site type | [SaaS](../../types/saas.md), [Dashboard](../../types/dashboard.md) |
| Style | [Brutalist](../../styles/brutalist.md), [Playful](../../styles/playful.md), [Minimal](../../styles/minimal.md) |
| Effects | Micro-interactions, Tactile Sound |
| Stack | Vite 6 + React 19 + TypeScript + Tailwind CSS 4 + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Claude Code |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/neo-brutalist-tactile-task-card?case=5a479e77-af4f-4bf2-9407-cbe7b737258b&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/neo-brutalist-tactile-task-card/5a479e77-af4f-4bf2-9407-cbe7b737258b/shot_desktop.eec508c339.webp" width="100%" alt="Neo-Brutalist Tactile Task Card — Design sprint task card, built by Claude Opus 5.6 in Claude Code"></a><br>
<b>Design sprint task card</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Claude Code · <a href="https://vibefather.ai/templates/neo-brutalist-tactile-task-card?case=5a479e77-af4f-4bf2-9407-cbe7b737258b&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Workspace / Studio Name | Kiteboard Studio |
| `[TICKET_CODE]` | Task Ticket Identifier | KT-042 |
| `[TASK_TITLE]` | Primary Task Headline | Ship tactile spring physics for checkout drawer |
| `[WORKSTREAM]` | Category / Workstream Tag | Core UI |
| `[ASSIGNEE]` | Fictional Owner Name | Maya Sato |

## How to use it

1. Copy [prompt.md](prompt.md), or run `npx vibefather add neo-brutalist-tactile-task-card` in your project.
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A design team running weekly sprints: set the brand to your studio, the ticket code to your issue tracker prefix and the assignee to the current owner.
- An indie maker shipping a product launch: retitle the task to your launch milestone and swap the workstream tag for the release area you are tracking.
- A creative agency pitching a client dashboard: use the acid mint finish, rename the subtasks to client deliverables and set the brand to the client name.
- A developer building a kanban component library: copy the TSX from the Code drawer and restyle the priority colors to match your own product palette.

## FAQ

### Is the Neo-Brutalist Tactile Task Card template free to use?
The Neo-Brutalist Tactile Task Card template is free. Its prompt and DESIGN.md are available for personal, non-commercial use under CC BY-NC 4.0. Commercial or client work, and the source code of the live demo, require Pro. The prompt shows the full brief, stack and variables publicly, so you can read it before deciding.

### How do I change the priority badge colors and the hard-offset shadow on the task card?
Set the priority colors and shadow depth through the card's design variables. The card ships with three priority states: Urgent in vermilion, High in signal yellow and Normal in emerald. The hard-offset shadow is controlled by the card shadow offset setting, defaulting to 6px, and the border weight setting, defaulting to 2px. Both can be adjusted from the floating Controls pill or in the design file.

### Can I add my own subtasks to the task card without editing code?
Yes. The Neo-Brutalist Tactile Task Card includes an inline add-subtask input on the card itself. Type a subtask and press Enter to append it with a spring bounce, and the completion progress meter recalculates immediately. The card opens pre-populated with five sprint subtasks, two completed and three active, which you can replace in the content file.

### Does the task card make sound, and can I turn it off?
The Neo-Brutalist Tactile Task Card synthesizes tactile pops with the Web Audio API, with no external audio files. Sounds play only after your first gesture and include a pitched pop when checking a subtask, a softer click when unchecking, a mechanical click when cycling priority and a short chime at full completion. An accessible sound toggle sits on the card footer and in the Controls pill.

### What paper finishes and studio styles can I switch the task card between?
The Neo-Brutalist Tactile Task Card offers four studio paper finishes: warm cream as the default, newsprint fog, acid mint and inkwell dark. Each finish changes the canvas, card surface and border treatment while keeping the 2px ink borders and hard-offset shadow. You can switch finishes from the bottom-right Controls pill, and the card respects reduced-motion preferences.

### How do I build a Neo-Brutalist tactile task card website template with AI?
Copy the prompt from this page or run npx vibefather add neo-brutalist-tactile-task-card, replace [BRAND], [TICKET_CODE], [TASK_TITLE] and [WORKSTREAM] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the Neo-Brutalist Tactile Task Card website template demo?
The Design sprint task card case was built by Claude Opus 5.6 in Claude Code. Each build used the published prompt with nothing added.

### What tech stack and pages does the Neo-Brutalist Tactile Task Card website template use?
Neo-Brutalist Tactile Task Card is a single-page website template tailored for showcasing work and product launches, built with React and Tailwind CSS and micro-interactions and tactile sound. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the Neo-Brutalist Tactile Task Card website template for a client or a business?
The Neo-Brutalist Tactile Task Card website template prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the Neo-Brutalist Tactile Task Card website template work on mobile?
Yes. Every Neo-Brutalist Tactile Task Card build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) · [Neo-Brutalist Tactile Task Card on VibeFather](https://vibefather.ai/templates/neo-brutalist-tactile-task-card?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
