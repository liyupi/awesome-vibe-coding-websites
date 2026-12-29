# Conditional Form & Funnel Builder <sup>PRO</sup>

> Interactive multi-step form and funnel builder with visual branching logic graph, playable preview, analytics and HTML/TSX export.

<a href="https://vibefather.ai/templates/conditional-form-funnel-builder?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/conditional-form-funnel-builder/8cd304d2-5170-4eea-b1cf-41975aa658fe/webp.031d0d01ab.webp" width="100%" alt="Conditional Form &amp; Funnel Builder — Branching Logic Form &amp; Quiz Funnel Studio built by MiniMax M4"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/conditional-form-funnel-builder?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

A crisp, high-conversion browser studio for building interactive multi-step forms, lead qualification quizzes, and quote calculators with real conditional branching. Unites four synchronized workspace views: (1) Build — a tactile 3-pane editor with 12 field block types (Short Text, Email, Single Choice, Multi-Select, Opinion Scale 1–5, NPS 0–10, Slider, Statement, Contact Card, Calculated Score, Ending Screen), drag/reorder step outline, validation rules, and 5 visual respondent themes; (2) Logic Graph — an interactive SVG branching flow canvas where draggable step nodes connect via curved conditional jump rules (`if Team Size >= 50 → Jump to Enterprise Fast-Track`) that genuinely execute at runtime; (3) Live Preview — a fully playable Desktop or Mobile respondent experience supporting keyboard shortcuts (`A/B/C`, `Enter`), live lead-score calculation, and real branching submissions into local state; and (4) Funnel Analytics — step-by-step completion and drop-off bars plus a filterable mock response table. Ships with four flagship funnel templates and true offline export to standalone single-file `.html`, React `.tsx` component, JSON Schema, and `.csv` responses.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../categories/saas-ai-apps.md) |
| Site type | [SaaS](../../types/saas.md), [Dashboard](../../types/dashboard.md) |
| Style | [Minimal](../../styles/minimal.md), [Editorial](../../styles/editorial.md) |
| Effects | Drag & Physics, Micro-interactions, Page Transitions |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/minimax.svg" width="13" height="13" alt=""> [MiniMax M4](../../models/minimax-m4.md) in MiniMax Code |
| Access | Pro — brief, stack and variables are public; [full prompt & source with VibeFather Pro](https://vibefather.ai/templates/conditional-form-funnel-builder?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/conditional-form-funnel-builder?case=8cd304d2-5170-4eea-b1cf-41975aa658fe&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/conditional-form-funnel-builder/8cd304d2-5170-4eea-b1cf-41975aa658fe/shot_desktop.29467c5fef.webp" width="100%" alt="Conditional Form &amp; Funnel Builder — FlowForm — Enterprise Demo Qualifier, built by MiniMax M4 in MiniMax Code"></a><br>
<b>FlowForm — Enterprise Demo Qualifier</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/minimax.svg" width="12" height="12" alt="">&nbsp;MiniMax M4 in MiniMax Code · <a href="https://vibefather.ai/templates/conditional-form-funnel-builder?case=8cd304d2-5170-4eea-b1cf-41975aa658fe&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Form studio brand name | FlowForm |
| `[FUNNEL_NAME]` | Default funnel template name | Enterprise Demo Qualifier |
| `[THEME_NAME]` | Default visual theme label | Editorial Ivory |
| `[COMPLETION_KPI]` | Summary conversion pill | 74.2% Completion |

## How to use it

1. Get the full prompt on the [template page](https://vibefather.ai/templates/conditional-form-funnel-builder?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) (VibeFather Pro), or read the public part in [prompt.md](prompt.md).
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A B2B SaaS growth team: set BRAND to your product, keep the Enterprise Demo Qualifier funnel and rewrite the scoring rules so team size and role route leads to sales or self-serve.
- An agency quoting custom projects: use the Custom Agency Quote Calculator, map Calculated Score fields to your rate card and send the exported HTML form to prospects.
- A product research team: start from the Product-Market Fit Survey, set NPS and Opinion Scale steps, then read drop-off bars in Insights to find weak questions.
- A conference program lead: load the Conference Speaker Application, adjust Single Choice tracks and Ending Screen copy, and export the CSV of responses for review.

## FAQ

### How does the conditional branching in the Conditional Form & Funnel Builder actually work?
The Conditional Form & Funnel Builder runs ordered logic rules such as equals, includes, gte, lte and always to pick the next step and update a running score or quote total. You create those rules on the Logic Graph by connecting step nodes with curved conditional edges, and the same engine drives the Logic Graph view, the Play Preview runner and the exported standalone HTML form, so a branch you test in preview behaves the same after export.

### Can I export the funnel as a working HTML form or a React component?
Yes. The Conditional Form & Funnel Builder includes an Export Studio that generates a self-contained single-file HTML form with embedded CSS and JavaScript branching logic, a React and Tailwind TSX component, a JSON Schema definition and a CSV of responses. The export is offline, so the HTML file runs as a working form without the builder or a backend, and the TSX component can be dropped into a React project.

### What kinds of funnels can I build with the Conditional Form & Funnel Builder?
The Conditional Form & Funnel Builder ships with four complete funnel templates: Enterprise Demo Qualifier, Product-Market Fit Survey, Custom Agency Quote Calculator and Conference Speaker Application. Each has seven to nine steps, real branching paths, scoring weights and seeded mock responses. You can also start from the twelve field block types, which include Single Choice, Multi-Select, Opinion Scale, NPS, Slider, Calculated Score and Ending Screen.

### How do I change the brand, funnel name and respondent theme in the Conditional Form & Funnel Builder?
The Conditional Form & Funnel Builder uses four variables: BRAND for the studio name, FUNNEL_NAME for the default funnel title, THEME_NAME for the starting respondent theme and COMPLETION_KPI for the conversion pill. Set them in the prompt before you generate, or edit the content file afterward. Five respondent themes are included, Editorial Ivory, Obsidian Dark, Forest Studio, Warm Sand and Cobalt Crisp, and you can switch the active theme in the builder.

### Can I use the Conditional Form & Funnel Builder for client work or a commercial lead funnel?
The Conditional Form & Funnel Builder is a Pro template. Its brief, stack and variables are public, the full prompt and the demo source code come with Pro, and Pro also covers commercial and client use. Free templates' prompts and every DESIGN.md are licensed for personal, non-commercial use only, so a paid lead funnel or an agency build for a client needs Pro.

### How do I build a conditional form & funnel builder website template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add conditional-form-funnel-builder, replace [BRAND], [FUNNEL_NAME], [THEME_NAME] and [COMPLETION_KPI] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the Conditional Form & Funnel Builder website template demo?
The FlowForm — Enterprise Demo Qualifier case was built by MiniMax M4 in MiniMax Code. Each build used the published prompt with nothing added.

### What tech stack and pages does the Conditional Form & Funnel Builder website template use?
Conditional Form & Funnel Builder is a single-page website template tailored for lead generation and waitlists & signups, built with React and Tailwind CSS and drag & physics, micro-interactions and page transitions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the Conditional Form & Funnel Builder website template free to use?
Conditional Form & Funnel Builder is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the Conditional Form & Funnel Builder website template work on mobile?
Yes. Every Conditional Form & Funnel Builder build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All assets](../../README.md) · [More SaaS, AI & App Sites](../../categories/saas-ai-apps.md) · [Conditional Form & Funnel Builder on VibeFather](https://vibefather.ai/templates/conditional-form-funnel-builder?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
