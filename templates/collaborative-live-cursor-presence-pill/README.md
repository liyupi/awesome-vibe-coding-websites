# Collaborative Live Cursor Presence Pill

> Calm multiplayer presence island with live teammate avatars, spring-interpolated cursors, typing bubbles, and spotlight follow.

<a href="https://vibefather.ai/templates/collaborative-live-cursor-presence-pill?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/collaborative-live-cursor-presence-pill/3dd9dc8e-44a4-483f-9682-0fb5e78d774d/webp.ea0810d05d.webp" width="100%" alt="Collaborative Live Cursor Presence Pill — Multiplayer Live Cursor Presence Pill UI built by Claude Opus 5.6"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/collaborative-live-cursor-presence-pill?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Collaborative Live Cursor Presence Pill is a standalone, tactile multiplayer UI component crafted for modern document editors, canvas workspaces, and shared product dashboards. Centered cleanly on a calm warm-porcelain studio stage with zero surrounding app chrome, the component opens directly in its signature active state at realistic reusable proportions. Above, a refined floating presence island clusters four active collaborator avatars with live emerald breathing indicators, interactive status hover cards, an overflow roster chip, and a one-click Spotlight Follow control. Directly beneath, a compact interactive mini-canvas card brings multiplayer presence to life as named collaborator cursors glide smoothly via spring interpolation across three schematic workspace nodes, complete with a live floating typing bubble and active block selection outlines. Clicking any teammate's avatar in the presence island engages Spotlight Follow mode, locking a soft color-matched focus ring around their badge, framing their cursor with a gentle camera-tracking halo, and displaying a compact follow-status pill that releases cleanly on click or Escape. Visitors can also participate directly by hovering or clicking inside the mini canvas to drop an ephemeral reaction ping or live sticky note with an optional procedural Web Audio pop. A minimal floating pill pinned to the bottom-right corner provides simulation pause, sound mute, and a slide-over drawer with clean copyable React and Tailwind TSX.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) |
| Site type | [SaaS](../../types/saas.md), [Docs](../../types/docs.md) |
| Style | [Calm Modular Workspace](../../styles/calm-workspace.md), [Minimal](../../styles/minimal.md) |
| Effects | Cursor Effects, Micro-interactions, Tactile Sound |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Claude Code |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/collaborative-live-cursor-presence-pill?case=3dd9dc8e-44a4-483f-9682-0fb5e78d774d&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/collaborative-live-cursor-presence-pill/3dd9dc8e-44a4-483f-9682-0fb5e78d774d/shot_desktop.6a3b1a8214.webp" width="100%" alt="Collaborative Live Cursor Presence Pill — Multiplayer product canvas, built by Claude Opus 5.6 in Claude Code"></a><br>
<b>Multiplayer product canvas</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Claude Code · <a href="https://vibefather.ai/templates/collaborative-live-cursor-presence-pill?case=3dd9dc8e-44a4-483f-9682-0fb5e78d774d&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Workspace product name | Canopy Board |
| `[WORKSPACE_DOC]` | Active document title | Sprint Architecture Map |
| `[TEAM_LABEL]` | Collaborator group name | Product Core |
| `[ACCENT_HEX]` | Primary workspace accent | #2563EB |

## How to use it

1. Copy [prompt.md](prompt.md), or run `npx vibefather add collaborative-live-cursor-presence-pill` in your project.
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- For a design-system team: set [BRAND] to your library name, rename the three canvas blocks to your component groups, and swap the collaborator roles for your squad.
- For a whiteboard startup: point [WORKSPACE_DOC] at your board template name and change the typing phrases to match your product's vocabulary and tone.
- For an indie maker's launch page: set [ACCENT_HEX] to your brand color and replace the roster with real teammates so the presence island doubles as a team credits strip.
- For a developer tools company: rename the schematic blocks to API endpoints or build stages and keep the ping and sticky note interactions as a live demo of your collaboration features.

## FAQ

### What variables can I change in the Collaborative Live Cursor Presence Pill template?
The Collaborative Live Cursor Presence Pill template exposes five variables: [BRAND] for the workspace product name shown in the mini-canvas document pill, [WORKSPACE_DOC] for the active document title in the card header, [TEAM_LABEL] for the collaborator group name in the overflow roster popover, [ACCENT_HEX] for the spotlight badge and focus highlight color, and [CREDIT] for the small footer link. Change them in the content file and rewrite any copy that references the old values.

### How does Spotlight Follow work and how do I exit it?
Clicking any teammate avatar in the presence island, or the Spotlight toggle pill, locks Spotlight Follow onto that person. Their avatar gets a color-matched ring, the presence pill morphs to show a following status with a close control, and their cursor gains a camera-tracking halo over the mini canvas. Clicking the close control or pressing Escape releases the follow mode.

### Can visitors interact with the mini canvas, and is there sound?
Yes. Hovering or clicking inside the mini canvas drops an ephemeral reaction ping or live sticky note, and a floating pill in the bottom-right corner pauses the cursor simulation, mutes sound, and opens a drawer with copyable React and Tailwind TSX. The Web Audio pop sounds stay silent until the first user interaction, and the mute control silences them at any time.

### Is there a free multiplayer cursor presence component I can use in my own project?
The Collaborative Live Cursor Presence Pill template is free to view and its prompt and DESIGN.md are free for personal, non-commercial use under CC BY-NC 4.0. Commercial or client work needs Pro, which also provides the full prompt and the demo source code. The component is built with React, TypeScript and Tailwind CSS and has no backend or external network dependencies.

### How do I install the Collaborative Live Cursor Presence Pill into my project?
Run npx vibefather add collaborative-live-cursor-presence-pill to pull the template into your project. The build outputs static files, so it serves from any subpath without a server. The cursor choreography, teammate profiles, typing phrases and canvas blocks are centralized in one content file, so you can swap the collaborators and copy without touching the animation logic.

### How do I build a collaborative live cursor presence pill website template with AI?
Copy the prompt from this page or run npx vibefather add collaborative-live-cursor-presence-pill, replace [BRAND], [WORKSPACE_DOC], [TEAM_LABEL] and [ACCENT_HEX] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the Collaborative Live Cursor Presence Pill website template demo?
The Multiplayer product canvas case was built by Claude Opus 5.6 in Claude Code. Each build used the published prompt with nothing added.

### What tech stack and pages does the Collaborative Live Cursor Presence Pill website template use?
Collaborative Live Cursor Presence Pill is a single-page website template tailored for product launches and showcasing work, built with React and Tailwind CSS and cursor effects, micro-interactions and tactile sound. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the Collaborative Live Cursor Presence Pill website template for a client or a business?
The Collaborative Live Cursor Presence Pill website template prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the Collaborative Live Cursor Presence Pill website template work on mobile?
Yes. Every Collaborative Live Cursor Presence Pill build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) · [Collaborative Live Cursor Presence Pill on VibeFather](https://vibefather.ai/templates/collaborative-live-cursor-presence-pill?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
