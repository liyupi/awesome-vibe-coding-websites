# Hand-Drawn Sketch Poll Vote Card

> Organic SVG ink-border poll widget with animated diagonal marker crosshatch bars, checkmark doodles, and pen SFX.

<a href="https://vibefather.ai/templates/hand-drawn-sketch-poll-vote-card?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/hand-drawn-sketch-poll-vote-card/87280bd9-d0bd-4dde-ab46-3c53ad4bb95d/webp.ce0f360a61.webp" width="100%" alt="Hand-Drawn Sketch Poll Vote Card — Hand-Drawn Sketch Community Poll Card built by Claude Opus 5.6"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/hand-drawn-sketch-poll-vote-card?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Hand-Drawn Sketch Poll Vote Card is a warm standalone pure-stage UI component styled like an illustrator's notebook card. Centered on a uniform warm cream canvas with zero permanent navigation bars, headers, or marketing filler, the widget frames a community poll inside an organically wobbled multi-stroke SVG ink border and soft warm paper shadow. Asking which craft tool to ship next across four fictional creative tools, clicking any option animates a hand-drawn diagonal marker and crosshatch SVG fill bar with jittered pen strokes, rolls live tabular vote percentages upward smoothly, sketches a celebratory hand-drawn checkmark doodle with tiny ink sparkles beside the chosen answer, and plays a gentle felt-tip pen scratch sound synthesized via the Web Audio API. Users can freely switch their vote between options or click Reset to experience the fresh unvoted sketchbook state. Built with React and Tailwind CSS using self-hosted handwritten fonts and zero raster textures, the card works effortlessly across desktop and 390px mobile viewports and folds its mute toggle, paper-finish and hatch-style controls, and copyable React TypeScript code drawer into a collapsed bottom-right corner pill tagged with data-vf-stage-chrome.

| | |
|---|---|
| Category | [Games, 3D & Interactive Toys](../../README.md#games-3d--interactive-toys) |
| Site type | [Interactive Toy](../../types/toy.md), [Blog](../../types/blog.md) |
| Style | [Hand-drawn](../../styles/hand-drawn.md), [Warm](../../styles/warm.md), [Playful](../../styles/playful.md) |
| Effects | Micro-interactions, Tactile Sound |
| Stack | Vite 6 + React 19 + TypeScript + Tailwind CSS 4 + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Claude Code |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/hand-drawn-sketch-poll-vote-card?case=87280bd9-d0bd-4dde-ab46-3c53ad4bb95d&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/hand-drawn-sketch-poll-vote-card/87280bd9-d0bd-4dde-ab46-3c53ad4bb95d/shot_desktop.448c8cbf93.webp" width="100%" alt="Hand-Drawn Sketch Poll Vote Card — Craft tool vote, built by Claude Opus 5.6 in Claude Code"></a><br>
<b>Craft tool vote</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Claude Code · <a href="https://vibefather.ai/templates/hand-drawn-sketch-poll-vote-card?case=87280bd9-d0bd-4dde-ab46-3c53ad4bb95d&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Fictional Creative Community Name | Paperclip Guild |
| `[POLL_BADGE]` | Hand-Lettered Top Stamp | COMMUNITY POLL |
| `[POLL_QUESTION]` | Community Poll Question | Which craft tool should we ship next? |
| `[OPTION_ONE]` | First Fictional Poll Option | Spring Curve Sketchpad |
| `[RESET_LABEL]` | Reset Vote Link Label | Reset vote |

## How to use it

1. Copy [prompt.md](prompt.md), or run `npx vibefather add hand-drawn-sketch-poll-vote-card` in your project.
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- An indie newsletter writer: set [POLL_BADGE] to Reader Poll, [POLL_QUESTION] to next issue topic, and rewrite the four options as your own story ideas.
- A design studio running a community survey: change [BRAND] to your studio name and swap the four craft-tool options for your shortlisted project names and starting tallies.
- A maker community picking a workshop: set [POLL_QUESTION] to which class to run next and replace the option labels and marker colors with your session names.
- A product team testing feature priorities: keep the crosshatch bars, rewrite the four options as candidate features and set [RESET_LABEL] to Clear choice.

## FAQ

### How do I change the poll question and the four answer options in this template?
The Hand-Drawn Sketch Poll Vote Card keeps all copy in one content file. Set [BRAND] to your community name, [POLL_BADGE] to the small stamp above the headline, [POLL_QUESTION] to your actual question, [OPTION_ONE] to your first choice and [RESET_LABEL] to your reset link wording. The other three options live in the same file alongside their starting vote counts and marker colors, so you can rewrite each label and tally without touching the card layout.

### Where does the pen scratch sound come from, and can visitors mute it?
The Hand-Drawn Sketch Poll Vote Card synthesizes its felt-tip pen scratch in the browser with the Web Audio API, so there are no audio files to host. Sound only starts after a visitor's first click, and a mute toggle sits in the collapsed corner pill at the bottom right. The same corner controls also switch the paper finish between cream, kraft and chalkboard, and flip the vote bars between crosshatch and broad marker styles.

### Is there a free hand-drawn poll widget I can build with AI?
Yes. The Hand-Drawn Sketch Poll Vote Card is a free VibeFather template, and its published prompt and DESIGN.md are free for personal, non-commercial use. You can paste the prompt into Claude Code, Codex, Cursor, GitHub Copilot, Windsurf or Gemini CLI and get a working React and Tailwind CSS poll card. Commercial or client projects need Pro, which also includes the demo source code.

### Can I embed this sketch poll card on a blog post or newsletter page instead of using it as a standalone page?
The Hand-Drawn Sketch Poll Vote Card is built as a single centered card on a plain cream canvas with no header, navigation or footer, so it drops into an existing page as a self-contained widget. The mute toggle, paper-finish controls and code drawer sit in one corner pill, and the card itself is kept separate from those controls, which makes it simpler to place inside a blog post or community page.

### How do the vote bars, percentages and checkmark animate when someone votes?
Clicking an option in the Hand-Drawn Sketch Poll Vote Card draws a jittered diagonal marker and crosshatch fill bar to the new percentage, counts the tabular vote numbers up smoothly, sketches a hand-drawn checkmark with tiny ink sparkles beside the chosen answer, and plays a soft pen scratch. Visitors can switch their vote to another option at any time, and clicking Reset vote clears the selection to show the unvoted sketchbook state.

### How do I build a Hand-Drawn sketch poll vote card website template with AI?
Copy the prompt from this page or run npx vibefather add hand-drawn-sketch-poll-vote-card, replace [BRAND], [POLL_BADGE], [POLL_QUESTION] and [OPTION_ONE] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the Hand-Drawn Sketch Poll Vote Card website template demo?
The Craft tool vote case was built by Claude Opus 5.6 in Claude Code. Each build used the published prompt with nothing added.

### What tech stack and pages does the Hand-Drawn Sketch Poll Vote Card website template use?
Hand-Drawn Sketch Poll Vote Card is a single-page website template tailored for fun & play and showcasing work, built with React and Tailwind CSS and micro-interactions and tactile sound. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the Hand-Drawn Sketch Poll Vote Card website template for a client or a business?
The Hand-Drawn Sketch Poll Vote Card website template prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the Hand-Drawn Sketch Poll Vote Card website template work on mobile?
Yes. Every Hand-Drawn Sketch Poll Vote Card build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More Games, 3D & Interactive Toys](../../README.md#games-3d--interactive-toys) · [Hand-Drawn Sketch Poll Vote Card on VibeFather](https://vibefather.ai/templates/hand-drawn-sketch-poll-vote-card?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
