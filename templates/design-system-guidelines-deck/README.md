# Design System Guidelines Deck <sup>PRO</sup>

> Swiss 12-slide design system deck with click-to-copy color tokens, live type scale, and motion curves.

<a href="https://vibefather.ai/templates/design-system-guidelines-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/design-system-guidelines-deck/f81b34a3-6050-4b8b-a34c-6f161f877603/webp.83f5916901.webp" width="100%" alt="Design System Guidelines Deck — Swiss Interactive Design System Slide Deck built by GLM-5.4 and Gemini 4 Neon"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/design-system-guidelines-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Design System Guidelines Deck is an architectural Swiss-grid 12-slide 16:9 web presentation built for product design teams documenting and presenting a unified visual language. Instead of flat screenshots, every slide embeds live interactive UI specimens right inside the presentation canvas. Attendees can click any color token swatch to copy its hex value and inspect live WCAG AA/AAA contrast ratios, toggle weights and tracking across an interactive typography specimen scale, inspect a geometric spacing and border-radius ruler grid, test live component states (buttons, inputs, badges, and alerts) in real time, scrub animated SVG cubic-bezier motion curves, and compare side-by-side Do vs Don't layout rules. Complete presentation chrome includes keyboard arrows, Spacebar, Home/End, touch swipe, a G-key thumbnail overview grid, an N-key speaker notes drawer with live session timer, F-key fullscreen toggle, and crisp @media print landscape PDF styling. Grounded in pure Swiss white (#FFFFFF) and carbon (#141414) punctuated by signal vermilion (#E63946) and cool architectural gray (#E5E7EB), it self-hosts Space Grotesk, Inter, and JetBrains Mono. Customize the system name, version, lead designer, and brand manifesto in src/content.ts.

| | |
|---|---|
| Category | [Interactive Explainers & Slides](../../README.md#interactive-explainers--slides) |
| Site type | [Slide Deck](../../types/slides.md) |
| Style | [Swiss](../../styles/swiss.md), [Minimal](../../styles/minimal.md) |
| Effects | Micro-interactions, Page Transitions |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 1 |
| Built with | <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/zcode.svg"><img src="https://vibefather.ai/icons/tools/zcode.svg" width="13" height="13" alt=""></picture> [GLM-5.4](../../models/glm-5-4.md) in ZCode, <img src="https://vibefather.ai/icons/tools/gemini.svg" width="13" height="13" alt=""> [Gemini 4 Neon](../../models/gemini-4-neon.md) in Antigravity |
| Access | Pro — brief, stack and variables are public; [full prompt with VibeFather Pro](https://vibefather.ai/templates/design-system-guidelines-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/design-system-guidelines-deck?case=f81b34a3-6050-4b8b-a34c-6f161f877603&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/design-system-guidelines-deck/f81b34a3-6050-4b8b-a34c-6f161f877603/shot_desktop.4e1ef2eb2d.webp" width="100%" alt="Design System Guidelines Deck — Industrial hardware brand guidelines, built by GLM-5.4 in ZCode"></a><br>
<b>Industrial hardware brand guidelines</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/zcode.svg"><img src="https://vibefather.ai/icons/tools/zcode.svg" width="12" height="12" alt=""></picture>&nbsp;GLM-5.4 in ZCode · <a href="https://vibefather.ai/templates/design-system-guidelines-deck?case=f81b34a3-6050-4b8b-a34c-6f161f877603&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/design-system-guidelines-deck?case=6857661f-2409-4d03-b4ef-32d95d34467c&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/design-system-guidelines-deck/6857661f-2409-4d03-b4ef-32d95d34467c/shot_desktop.cc92029d95.webp" width="100%" alt="Design System Guidelines Deck — Swiss UI design system handbook, built by Gemini 4 Neon in Antigravity"></a><br>
<b>Swiss UI design system handbook</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/gemini.svg" width="12" height="12" alt="">&nbsp;Gemini 4 Neon in Antigravity · <a href="https://vibefather.ai/templates/design-system-guidelines-deck?case=6857661f-2409-4d03-b4ef-32d95d34467c&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Design system name | Forma Grid |
| `[SYSTEM_VERSION]` | Spec version badge | v2.4 · Core Foundations |
| `[LEAD_AUTHOR]` | Author credit | Nadia Kowalski, Principal Systems Designer |
| `[MANIFESTO]` | Guiding principle | Precision in geometry, warmth in restraint. |
| `[TOKEN_PREFIX]` | CSS variable prefix | --fg- |

## How to use it

1. Get the full prompt on the [template page](https://vibefather.ai/templates/design-system-guidelines-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) (VibeFather Pro), or read the public part in [prompt.md](prompt.md).
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A product design team at a software company: set BRAND to your system name, TOKEN_PREFIX to your CSS prefix, and replace the sample component states with your own buttons, inputs and alerts.
- A freelance brand designer delivering guidelines to a client: write the MANIFESTO as the client's principle, set LEAD_AUTHOR to your name, and print the deck to landscape PDF as the handoff document.
- A frontend platform team running a design review: keep the Do versus Don't slides, swap the motion curves for your easing set, and use the speaker notes drawer to script each critique.
- An industrial hardware brand: point the color tokens at your paint and material palette, replace the type scale with your label faces, and rewrite the spacing rulers for physical dimensions.

## FAQ

### What can people actually click or interact with inside the Design System Guidelines Deck slides?
The Design System Guidelines Deck embeds live specimens instead of screenshots. Viewers click a color token swatch to copy its hex value and read its WCAG AA/AAA contrast ratios, toggle weights and tracking on the type scale, inspect the spacing and radius ruler grid, test button, input, badge and alert states, scrub animated SVG cubic-bezier motion curves, and compare Do versus Don't layout rules.

### How do I present the Design System Guidelines Deck to a room or over a screen share?
The Design System Guidelines Deck includes full presentation chrome. Move between the 12 slides with the arrow keys, Spacebar, Home and End, or swipe on touch screens. Press G for the thumbnail overview grid, N for speaker notes with a live session timer, and F for fullscreen. Print styling exports the deck as a landscape PDF.

### Can I change the design system name, version and author on the deck?
Yes. The Design System Guidelines Deck exposes five variables in one content file: BRAND for the system name, SYSTEM_VERSION for the spec badge on the cover, LEAD_AUTHOR for the presenter credit, MANIFESTO for the guiding principle, and TOKEN_PREFIX for the CSS variable prefix shown on token cards. The prompt asks you to rewrite every headline and label to match your values.

### Is the Design System Guidelines Deck good for teaching a design system to engineers?
The Design System Guidelines Deck suits design and frontend teams walking through UI foundations together. Because component states, type scale, spacing rulers and motion curves respond live, an audience can inspect the exact behavior being described rather than trusting a static image. The N-key speaker notes drawer and live session timer help a presenter keep a review or workshop on track.

### What do I need before I can use the Design System Guidelines Deck prompt?
The Design System Guidelines Deck is a Pro template. Pro members see the full prompt and get the source code of the demos, then run the prompt in an AI coding agent such as Claude Code, Codex, Cursor, Windsurf or Gemini CLI. You also need your own tokens, type scale and component rules ready to drop into the BRAND, MANIFESTO, LEAD_AUTHOR, TOKEN_PREFIX and SYSTEM_VERSION variables.

### How do I build a design system guidelines deck template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add design-system-guidelines-deck, replace [BRAND], [SYSTEM_VERSION], [LEAD_AUTHOR] and [MANIFESTO] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the Design System Guidelines Deck template demo?
The Industrial hardware brand guidelines case was built by GLM-5.4 in ZCode; the Swiss UI design system handbook case was built by Gemini 4 Neon in Antigravity. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the Design System Guidelines Deck template use?
Design System Guidelines Deck is a single-page website template tailored for showcasing work and teaching & explaining, built with React and Tailwind CSS and micro-interactions and page transitions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the Design System Guidelines Deck template free to use?
Design System Guidelines Deck is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the Design System Guidelines Deck template work on mobile?
Yes. Every Design System Guidelines Deck build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More Interactive Explainers & Slides](../../README.md#interactive-explainers--slides) · [Design System Guidelines Deck on VibeFather](https://vibefather.ai/templates/design-system-guidelines-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
