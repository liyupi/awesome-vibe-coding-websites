# Baby Growth Parenting Log App

> Warm tactile infant feeding, sleep, diaper, and growth percentile PWA with live timers and local storage.

<a href="https://vibefather.ai/templates/baby-growth-parenting-log-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/baby-growth-parenting-log-app/373cd42b-349e-48b5-9d06-1066c900f792/webp.f1f52dc031.webp" width="100%" alt="Baby Growth Parenting Log App — Mobile-First Infant Feeding &amp; Growth PWA built by Claude Opus 5.6"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/baby-growth-parenting-log-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Baby Growth Parenting Log App is a responsive mobile-first web application designed for new parents, co-parents, and daytime caregivers who want a calm, one-handed workspace for daily infant routines. Instead of clinical spreadsheets or cramped phone-bezel mockups, the viewport itself acts as the full application: mobile viewports present a native-feeling four-tab bottom navigation bar with generous touch targets and slide-up entry sheets, while tablet and desktop screens expand into a left navigation rail alongside a spacious split-column studio. The visual language pairs a sunlit warm linen canvas with botanical sage green and terracotta-peach accents, combining editorial serif headings, clear geometric sans copy, and tabular monospace timer figures for effortless glanceability during early-morning or late-night feeds. Out of the box, the app ships pre-populated with realistic fictional entries covering nursing and bottle feeds, nap durations, diaper logs, caregiver handoff notes, an interactive SVG weight and length percentile curve chart with illustrative wellness bands, and filterable milestone journal cards. Every live timer tick, quick-log chip, measurement entry, and milestone toggle persists automatically to localStorage, accompanied by subtle gesture-gated Web Audio chimes with an immediate top-bar mute switch. Adapting the template for a different family setup, twin profile, or custom wellness brand requires updating only the five top-level variables and the centralized content file, preserving the tactile layout, responsive breakpoints, and code-drawn visual system without touching component logic.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) |
| Site type | [Mobile App](../../types/mobile-app.md), [Dashboard](../../types/dashboard.md) |
| Style | [Minimal](../../styles/minimal.md), [Bento Grid](../../styles/bento.md), [Playful](../../styles/playful.md) |
| Effects | Micro-interactions, Tactile Sound, Page Transitions |
| Stack | Vite 6 + React 19 + TypeScript + Tailwind CSS 4 + @tailwindcss/vite + lucide-react |
| Pages | 4 |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Claude Code |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/baby-growth-parenting-log-app?case=373cd42b-349e-48b5-9d06-1066c900f792&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/baby-growth-parenting-log-app/373cd42b-349e-48b5-9d06-1066c900f792/shot_desktop.48ba76a9f1.webp" width="100%" alt="Baby Growth Parenting Log App — Infant wellness log, built by Claude Opus 5.6 in Claude Code"></a><br>
<b>Infant wellness log</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Claude Code · <a href="https://vibefather.ai/templates/baby-growth-parenting-log-app?case=373cd42b-349e-48b5-9d06-1066c900f792&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | App brand name | Nestly Care |
| `[BABY_NAME]` | Child display name | Milo Lin |
| `[BABY_AGE_STAGE]` | Age and developmental stage | 5 months · 2 weeks |
| `[CAREGIVERS]` | Caregiver names | Hannah & Devon |
| `[UNITS]` | Default measurement unit system | Metric (ml, kg, cm) |

## How to use it

1. Copy [prompt.md](prompt.md), or run `npx vibefather add baby-growth-parenting-log-app` in your project.
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A twin household: duplicate the child profile into two badges, set the caregiver names to both parents and keep separate timers for each baby.
- A postpartum doula or night nanny service: set the brand to your practice, add your caregivers and use the printed handoff summary as a shift report.
- A family childcare provider: rename the brand, set the unit system to imperial and rewrite the milestone journal around firsts you track for enrolled infants.
- A pediatric wellness brand: keep the sage and terracotta palette, set the brand name and age stage, and replace the sample entries with your own illustrative demo data.

## FAQ

### Is the Baby Growth Parenting Log App template free to use?
The Baby Growth Parenting Log App template is free for personal, non-commercial use under CC BY-NC 4.0, which covers its prompt and DESIGN.md. Commercial or client work needs Pro, and the demo source code comes with Pro as well. The prompt is public on the page, so you can read the brief, stack and variables before you build.

### Where does the Baby Growth Parenting Log App store the feeding, sleep and diaper entries?
The Baby Growth Parenting Log App saves every live timer tick, quick-log chip, measurement and milestone toggle to localStorage in the browser, so there is no backend, no server code and no external API. Entries stay on the device that logged them, which means co-parents on separate phones do not sync automatically.

### Which variables do I change to make the Baby Growth Parenting Log App my own baby's log?
Set the five top-level variables: the brand name (default Nestly Care), the child name (default Milo Lin), the age and stage label, the caregiver names (default Hannah & Devon) and the default unit system. Editable copy and the fictional sample entries live in one content file, so you can rewrite the pre-populated feeds, naps and milestones without touching component logic.

### Does the Baby Growth Parenting Log App give medical advice or real percentile data?
The Baby Growth Parenting Log App is an illustrative personal wellness log, not medical advice. Its weight and length percentile curves use sample reference points with wellness bands for visual context only, and the sample entries are fictional. The template carries a disclaimer badge in the navigation rail; keep that language and check growth questions with your pediatrician rather than the chart.

### Can I print a caregiver handoff summary from the Baby Growth Parenting Log App?
The Baby Growth Parenting Log App includes a Caregiver Handoff Summary with a print stylesheet, so a parent can print or save a crisp one-page sitter briefing covering recent feeds, naps, diapers and handoff notes. Open the handoff modal and use your browser's print or save-as-PDF option; the sheet is styled to drop the app chrome and read cleanly on paper.

### How do I build a baby growth parenting log app template with AI?
Copy the prompt from this page or run npx vibefather add baby-growth-parenting-log-app, replace [BRAND], [BABY_NAME], [BABY_AGE_STAGE] and [CAREGIVERS] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the Baby Growth Parenting Log App template demo?
The Infant wellness log case was built by Claude Opus 5.6 in Claude Code. Each build used the published prompt with nothing added.

### What tech stack and pages does the Baby Growth Parenting Log App template use?
Baby Growth Parenting Log App is a 4-page website template tailored for data & metrics and health, built with React and Tailwind CSS and micro-interactions, tactile sound and page transitions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the Baby Growth Parenting Log App template for a client or a business?
The Baby Growth Parenting Log App template prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the Baby Growth Parenting Log App template work on mobile?
Yes. Every Baby Growth Parenting Log App build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) · [Baby Growth Parenting Log App on VibeFather](https://vibefather.ai/templates/baby-growth-parenting-log-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
