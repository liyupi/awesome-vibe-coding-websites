# Kanban Sprint Velocity Studio <sup>PRO</sup>

> Keyboard-first dark glass Kanban board with live burndown, cycle-time scatter plots, and WIP guardrails.

<a href="https://vibefather.ai/templates/browser-kanban-sprint-velocity-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/browser-kanban-sprint-velocity-studio/f9331536-97c7-425b-b33b-6d0fb63b172d/webp.c8fd3166d8.webp" width="100%" alt="Kanban Sprint Velocity Studio — Dark Glass Kanban &amp; Sprint Analytics App built by GPT-6.3 Astra"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/browser-kanban-sprint-velocity-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Kanban Sprint Velocity Studio is an obsidian frosted-glass engineering sprint workspace built to run entirely in the browser with zero backend setup. Designed for technical founders, engineering managers, and fast-moving product teams, it unites keyboard-first issue execution with real-time flow analytics inside one viewport-locked cockpit. Above the four drag-and-drop workflow columns—Backlog, In Progress, Review, and Shipped—sits a live telemetry strip combining sprint completion metrics, an interactive SVG Sprint Burndown curve, and a clickable Cycle-Time scatter plot with P50 and P85 percentile reference lines. Whenever you drag a ticket between columns, nudge it with keyboard shortcuts, edit story points, or create an issue from the instant Cmd+K command palette, both charts and all work-in-progress guardrails recalculate immediately. Each active column enforces an editable WIP limit that visually alerts the team the moment parallel work exceeds threshold, encouraging steady throughput over stalled queues. Clicking any card or scatter point slides open a frosted-glass issue inspector for editing descriptions, priorities, assignees, subsystem tags, cycle durations, and sub-checklists. Every change persists locally to browser storage, and one-click exporters generate clean CSV tables, full JSON workspace snapshots, or ready-to-share Markdown sprint standup summaries. All default cycles, fictional teammates, issues, and filter presets reside in a single content module so teams can rebrand the board and customize workflows in minutes.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../categories/saas-ai-apps.md) |
| Site type | [SaaS](../../types/saas.md), [Dashboard](../../types/dashboard.md) |
| Style | [Dark](../../styles/dark.md), [Minimal](../../styles/minimal.md), [Glass](../../styles/glass.md) |
| Effects | Drag & Physics, Micro-interactions |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 1 |
| Built with | <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="13" height="13" alt=""></picture> [GPT-6.3 Astra](../../models/gpt-6-3-astra.md) in Codex |
| Access | Pro — brief, stack and variables are public; [full prompt & source with VibeFather Pro](https://vibefather.ai/templates/browser-kanban-sprint-velocity-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/browser-kanban-sprint-velocity-studio?case=f9331536-97c7-425b-b33b-6d0fb63b172d&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/browser-kanban-sprint-velocity-studio/f9331536-97c7-425b-b33b-6d0fb63b172d/shot_desktop.64a54ffbbd.webp" width="100%" alt="Kanban Sprint Velocity Studio — Core Runtime Sprint, built by GPT-6.3 Astra in Codex"></a><br>
<b>Core Runtime Sprint</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="12" height="12" alt=""></picture>&nbsp;GPT-6.3 Astra in Codex · <a href="https://vibefather.ai/templates/browser-kanban-sprint-velocity-studio?case=f9331536-97c7-425b-b33b-6d0fb63b172d&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Workspace brand name | VelocityBoard |
| `[TEAM_NAME]` | Engineering team name | Core Runtime Eng |
| `[CYCLE_LABEL]` | Active sprint cycle title | Cycle 14 · Edge Kernel |
| `[ISSUE_PREFIX]` | Ticket ID prefix | VB |
| `[ACCENT_COLOR]` | Primary luminous telemetry accent hex | #22D3EE |

## How to use it

1. Get the full prompt on the [template page](https://vibefather.ai/templates/browser-kanban-sprint-velocity-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) (VibeFather Pro), or read the public part in [prompt.md](prompt.md).
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- An engineering lead running a two-week cycle: set the brand to your team, replace the fictional tickets with your real backlog and rename the cycle label to match your sprint.
- A startup founder tracking a launch: keep four columns, lower the WIP limits, and use the Markdown standup export as the daily update for a small product squad.
- A staff developer teaching flow metrics: load sample tickets, move cards while the burndown and cycle-time scatter plot update, and walk the team through P50 and P85 reference lines.
- A consultancy running client projects: set the issue prefix per client, rename subsystem tags to your workstreams, and hand the JSON snapshot to the client at the end of each cycle.

## FAQ

### Where does the Kanban Sprint Velocity Studio board store its data, and can I connect it to a real issue tracker?
Kanban Sprint Velocity Studio keeps every ticket, column order, WIP limit and filter in browser storage, so the workspace survives a reload with no backend or account. The template ships with no external API calls, so connecting it to a tracker such as GitHub or Jira means writing your own sync layer on top of the JSON workspace snapshot export.

### How do the burndown and cycle-time charts update when I move a ticket?
The Sprint Burndown curve and the Cycle-Time scatter plot recalculate the moment a card changes column, whether you drag it, nudge it with the keyboard shortcuts or edit its story points in the issue inspector. The scatter plot draws P50 and P85 percentile reference lines, and the telemetry strip above the columns refreshes its completion metrics at the same time.

### What happens when a column goes over its WIP limit?
Each active column in Kanban Sprint Velocity Studio carries an editable WIP limit, and the column raises a visual alert as soon as the number of cards in it passes that threshold. The limit is a guardrail rather than a hard block, so you can still move work in, but the board makes the overloaded queue obvious while you decide what to finish first.

### Which keyboard shortcuts does the Kanban Sprint Velocity Studio board support?
Kanban Sprint Velocity Studio opens a command palette with Cmd or Ctrl plus K, creates an issue with C, moves between cards with J and K, shifts the selected card across columns with H and L, opens the issue inspector with Enter, closes overlays with Escape and shows the shortcut guide with a question mark. Keystrokes are ignored while you are typing in an input.

### Can I export a sprint standup summary from the Kanban Sprint Velocity Studio board?
Kanban Sprint Velocity Studio exports in three formats: a CSV table of issues, a full JSON workspace snapshot and a Markdown sprint standup summary you can paste into a team channel or doc. Export filenames use your brand name, and the Markdown summary includes the team name and active cycle label, so renaming the workspace changes what the file says.

### How do I build a kanban sprint velocity studio website template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add browser-kanban-sprint-velocity-studio, replace [BRAND], [TEAM_NAME], [CYCLE_LABEL] and [ISSUE_PREFIX] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the Kanban Sprint Velocity Studio website template demo?
The Core Runtime Sprint case was built by GPT-6.3 Astra in Codex. Each build used the published prompt with nothing added.

### What tech stack and pages does the Kanban Sprint Velocity Studio website template use?
Kanban Sprint Velocity Studio is a single-page website template tailored for data & metrics and product launches, built with React and Tailwind CSS and drag & physics and micro-interactions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the Kanban Sprint Velocity Studio website template free to use?
Kanban Sprint Velocity Studio is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the Kanban Sprint Velocity Studio website template work on mobile?
Yes. Every Kanban Sprint Velocity Studio build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All assets](../../README.md) · [More SaaS, AI & App Sites](../../categories/saas-ai-apps.md) · [Kanban Sprint Velocity Studio on VibeFather](https://vibefather.ai/templates/browser-kanban-sprint-velocity-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
