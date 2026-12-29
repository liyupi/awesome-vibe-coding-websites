# Morphing Card to Modal Expander

> Shared-element FLIP card-to-modal expander with spring physics, tabs, and frosted daylight blur.

<a href="https://vibefather.ai/templates/morphing-card-to-modal-expander?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/morphing-card-to-modal-expander/86604790-1e11-4c5b-94c7-cfa42f4d79cc/webp.bb65c30a2f.webp" width="100%" alt="Morphing Card to Modal Expander — Shared-Element Morphing Card Modal Component built by Claude Opus 5.6"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/morphing-card-to-modal-expander?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Morphing Card to Modal Expander is a zero-chrome shared-element UI component staged on a calm frosted-daylight studio backdrop for turning compact preview cards into spatial detail modals without context loss. Built with Vite, React, TypeScript, Tailwind CSS, and Motion, the component centers a crisp three-card architectural showcase strip styled with razor-thin borders and bespoke code-drawn daylight vector illustrations. Selecting any card smoothly interpolates its exact bounding box, corner radius, artwork banner, category eyebrow, and title into a centered detail modal over a softly blurred daylight scrim, then reverses the spring trajectory cleanly back into its grid slot on Escape, close button click, or backdrop dismissal. Inside the expanded view, a spring-animated segmented tab bar switches between an overview with metric tiles and bookmarking, a structured specifications table, and an interactive readiness checklist that tracks completion live. An optional Web Audio micro-sound engine adds subtle tactile ticks on card expansion, tab switching, and checklist toggles once activated by a user gesture, while prefers-reduced-motion gracefully replaces spring travel with crisp crossfades. A compact floating pill tucked in the bottom-right corner provides live Controls for spring presets, stiffness, damping, backdrop blur, and a 0.4x slow-motion trajectory inspector alongside a copyable TSX code drawer. All three cards, technical metrics, and checklists live in one clean content module for quick reuse in product catalogs, calm workspaces, and design portfolios.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) |
| Site type | UI Component, [SaaS](../../types/saas.md) |
| Style | [Calm Modular Workspace](../../styles/calm-workspace.md), [Minimal](../../styles/minimal.md), [Frosted Daylight Product](../../styles/frosted-daylight.md) |
| Effects | Micro-interactions, Page Transitions |
| Stack | Vite 6 + React 19 + TypeScript + Tailwind CSS 4 + motion + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Claude Code |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/morphing-card-to-modal-expander?case=86604790-1e11-4c5b-94c7-cfa42f4d79cc&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/morphing-card-to-modal-expander/86604790-1e11-4c5b-94c7-cfa42f4d79cc/shot_desktop.0c751032ba.webp" width="100%" alt="Morphing Card to Modal Expander — Calm studio objects, built by Claude Opus 5.6 in Claude Code"></a><br>
<b>Calm studio objects</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Claude Code · <a href="https://vibefather.ai/templates/morphing-card-to-modal-expander?case=86604790-1e11-4c5b-94c7-cfa42f4d79cc&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Studio or workspace brand name | Linden Studio |
| `[COLLECTION_LABEL]` | Card strip collection name | Workspace Modules |
| `[ACCENT_COLOR]` | Primary daylight accent hex | #2563EB |
| `[CARD_DOMAIN]` | Showcase card subject matter | Calm Studio Objects & Acoustic Fixtures |

## How to use it

1. Copy [prompt.md](prompt.md), or run `npx vibefather add morphing-card-to-modal-expander` in your project.
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A product catalog for an audio hardware maker: set [BRAND] and [COLLECTION_LABEL] to your range, then rebuild the three cards with your own specs, metrics and checklists.
- A design portfolio for an independent studio: point [CARD_DOMAIN] at your case studies and swap the spec table for project facts, roles and outcomes.
- A calm SaaS workspace for a furniture brand: keep the frosted daylight backdrop, set [ACCENT_COLOR] to your brand color and replace the card artwork with your product diagrams.
- A launch page for a hardware startup: set [BRAND] to the product name and turn the readiness checklist into pre-order or shipping milestones.

## FAQ

### How do I change the cards, specs and checklist inside the Morphing Card to Modal Expander?
All three showcase cards, their specification rows and readiness checklists live in one content module, so you edit that single file rather than the components. Replace the card titles, eyebrow labels, summary lines and footer metrics, then rewrite the spec table rows and checklist items to match. The code-drawn vector artwork stays as it is; the [CARD_DOMAIN] value tells you what subject the default copy was written for.

### Is there a free shared-element card-to-modal expander I can build with AI?
The Morphing Card to Modal Expander on VibeFather is free to use, and its prompt is free for personal, non-commercial work under CC BY-NC 4.0. You can hand the prompt to an AI coding agent and get the full expander: three cards, the spring morph into a detail modal, tabs, the live checklist and the floating Controls pill. Commercial or client projects need Pro, which also covers the demo source code.

### How do I add the expander to my own React project with the VibeFather CLI?
Run npx vibefather add morphing-card-to-modal-expander, which pulls the component into your project. It expects React, Tailwind CSS and Motion, plus lucide-react for the icons, so install those first if they are missing. Then set your own [BRAND], [COLLECTION_LABEL], [ACCENT_COLOR] and [CARD_DOMAIN] values and rewrite the card copy in the content module before shipping.

### Can I tune the spring physics and backdrop blur without editing any code?
The Morphing Card to Modal Expander ships a floating Controls pill in the bottom-right corner with live spring presets, stiffness, damping and backdrop blur intensity. There is also a 0.4x slow-motion toggle so you can watch the bounding-box interpolation frame by frame, and a copyable TSX drawer. Use the controls to find values you like, then move those numbers into the default settings.

### What happens to the animation for visitors who prefer reduced motion?
The Morphing Card to Modal Expander respects the prefers-reduced-motion setting through Motion's reduced-motion configuration. When a visitor has that preference turned on, the spring travel between card and modal is replaced by short, crisp opacity transitions, and the tab pill and checklist updates stop sliding. The layout, content and controls stay fully usable, so nothing is lost for those visitors.

### How do I build a morphing card to modal expander website template with AI?
Copy the prompt from this page or run npx vibefather add morphing-card-to-modal-expander, replace [BRAND], [COLLECTION_LABEL], [ACCENT_COLOR] and [CARD_DOMAIN] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the Morphing Card to Modal Expander website template demo?
The Calm studio objects case was built by Claude Opus 5.6 in Claude Code. Each build used the published prompt with nothing added.

### What tech stack and pages does the Morphing Card to Modal Expander website template use?
Morphing Card to Modal Expander is a single-page website template tailored for showcasing work and product launches, built with React, Tailwind CSS and Motion and micro-interactions and page transitions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the Morphing Card to Modal Expander website template for a client or a business?
The Morphing Card to Modal Expander website template prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the Morphing Card to Modal Expander website template work on mobile?
Yes. Every Morphing Card to Modal Expander build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) · [Morphing Card to Modal Expander on VibeFather](https://vibefather.ai/templates/morphing-card-to-modal-expander?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
