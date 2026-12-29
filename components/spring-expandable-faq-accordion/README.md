# Spring Expandable FAQ Accordion

> Warm archival SaaS FAQ accordion with spring height motion, rotating plus-minus geometry, live filter, and paper clicks.

<a href="https://vibefather.ai/components/spring-expandable-faq-accordion?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/spring-expandable-faq-accordion/b95a254a-b351-4fe4-ad49-43a654e7eda0/webp.03c8dcc50a.webp" width="100%" alt="Spring Expandable FAQ Accordion — Editorial Spring Expandable FAQ Accordion UI built by Claude Opus 5.6"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/components/spring-expandable-faq-accordion?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Spring Expandable FAQ Accordion is a warm archival standalone component designed for SaaS pricing sections, documentation hubs, and editorial product pages. Centered on a uniform warm archival paper studio canvas with zero surrounding navigation, marketing copy, or footer clutter, the matte ivory card opens immediately with its first question expanded so visitors see the editorial typographic rhythm and active terracotta left accent rule on load. Five thoughtful, realistic SaaS questions cover billing portability, workspace permissions, custom domains, audit exports, and SLA uptime without placeholder fluff or calendar dates. Opening or closing any row triggers silky spring-damped height interpolation paired with a crisp rotating geometric plus-to-minus hairline indicator, while a warm vertical accent bar glides into place along the active item's left edge. Nestled cleanly inside the card header are a compact inline live keyword filter with instant clear control and a synchronized Expand All / Collapse All toggle for effortless scanning. Every interaction pairs with subtle, gesture-gated Web Audio paper-click acoustics that stay quiet until the first click and respect system reduced-motion preferences. Built in React, TypeScript, and Tailwind CSS with self-hosted Fraunces, Inter, and JetBrains Mono fonts and zero external requests, it folds mute controls, single-vs-multi accordion physics presets, and a clean copyable shadcn and Tailwind React TypeScript component snippet inside a collapsed bottom-right corner capsule carrying data-vf-stage-chrome.

| | |
|---|---|
| Asset kind | [Standalone UI Component](../README.md) |
| Style | Minimal, Editorial, Warm |
| Effects | Micro-interactions, Tactile Sound |
| Stack | Vite 6 + React 19 + TypeScript + Tailwind CSS 4 + lucide-react + @tailwindcss/vite |
| shadcn CLI | `npx shadcn@latest add https://vibefather.ai/r/spring-expandable-faq-accordion.json` |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Claude Code |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/components/spring-expandable-faq-accordion?case=b95a254a-b351-4fe4-ad49-43a654e7eda0&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/spring-expandable-faq-accordion/b95a254a-b351-4fe4-ad49-43a654e7eda0/shot_desktop.b064488df8.webp" width="100%" alt="Spring Expandable FAQ Accordion — Editorial SaaS workspace, built by Claude Opus 5.6 in Claude Code"></a><br>
<b>Editorial SaaS workspace</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Claude Code · <a href="https://vibefather.ai/components/spring-expandable-faq-accordion?case=b95a254a-b351-4fe4-ad49-43a654e7eda0&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Fictional SaaS Product Name | Vellum Cloud |
| `[CARD_TITLE]` | Accordion Card Heading | Frequently Asked Questions |
| `[CARD_SUBTITLE]` | Card Header Subtitle | Pricing clarity, workspace permissions, and data portability |
| `[FILTER_PLACEHOLDER]` | Inline Filter Input Placeholder | Filter questions... |
| `[SUPPORT_EMAIL]` | Fictional Support Address | hello@vellumcloud.example |

## How to use it

1. Install directly with `npx shadcn@latest add https://vibefather.ai/r/spring-expandable-faq-accordion.json`, or copy [prompt.md](prompt.md) / run `npx vibefather add spring-expandable-faq-accordion`.
2. Replace the `[VARIABLES]` with your own brand, labels and palette.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent to adapt to React, Vue, Svelte or plain HTML. [DESIGN.md](DESIGN.md) holds the standalone tokens.

## Make it yours

- A SaaS pricing page: set the brand to your product, replace the five questions with billing, permissions, and export answers, and drop the card above your plan table.
- A documentation hub: retitle the card to common setup questions, rewrite the answers around install and configuration steps, and keep the inline filter for quick scanning.
- A developer tools launch: use the questions for API limits, custom domains, and support channels, and set the support email to your engineering inbox.
- An editorial product page: keep the warm archival card, swap in questions about your release process and data portability, and link the accordion below the feature copy.

## FAQ

### Is the Spring Expandable FAQ Accordion template free to use?
The Spring Expandable FAQ Accordion template is free. Its prompt and DESIGN.md are free for personal, non-commercial use under CC BY-NC 4.0, and the live demo is open to view. Commercial or client work, including the demo source code, needs a VibeFather Pro membership. The template has one page and no variables to fill in beyond the brand and copy defaults.

### What happens when a visitor opens or closes a question in the accordion?
Opening or closing a row in the Spring Expandable FAQ Accordion triggers spring-damped height interpolation, a rotating plus-to-minus hairline indicator, and a terracotta left accent rule that slides into place along the active item. The first question opens on load so the editorial rhythm is visible immediately. A subtle paper-click sound plays once the visitor has interacted, and reduced-motion preferences make the height change snap instead.

### Can visitors filter the FAQ questions and expand all answers at once?
Yes. The Spring Expandable FAQ Accordion card header holds a compact keyword filter that matches instantly against questions, answers, and tags, with a clear control when text is entered. An Expand All / Collapse All toggle sits beside it and stays in sync with the open rows. If a query matches nothing, an inline empty state offers a one-click Clear filter to restore all five questions.

### How do I change the FAQ questions, brand name, and support email in this template?
Set the brand name, card title, card subtitle, filter placeholder, and support email in the variables block of the prompt, then rewrite the five questions and answers in the content file. The default questions cover seat billing, workspace roles, data export, custom domains, and uptime support for a fictional SaaS product. Keep answers concrete and avoid placeholder text or calendar years.

### Does the accordion's paper-click sound play automatically, and can it be turned off?
The paper-click sound in the Spring Expandable FAQ Accordion is gesture-gated: it stays silent until the visitor's first click or key press, and it respects system reduced-motion settings. A mute toggle sits in the collapsed corner capsule at the bottom right, alongside controls for single versus multi expand mode, spring feel presets, and a copyable React and Tailwind CSS component snippet.

### How do I install or reuse the Spring Expandable FAQ Accordion UI component in my project?
Run npx shadcn@latest add https://vibefather.ai/r/spring-expandable-faq-accordion.json for direct React + Tailwind integration, or copy the prompt (npx vibefather add spring-expandable-faq-accordion) and replace [BRAND], [CARD_TITLE], [CARD_SUBTITLE] and [FILTER_PLACEHOLDER] inside Claude Code, Cursor, or Codex.

### Does Spring Expandable FAQ Accordion work with Vue, Svelte, Ant Design, or non-shadcn apps?
Yes. Alongside React/Tailwind source and shadcn Registry JSON, Spring Expandable FAQ Accordion includes a framework-agnostic prompt and Google Labs DESIGN.md tokens so any AI coding agent can adapt the exact physics, surfaces, and states to your stack.

### Can I use Spring Expandable FAQ Accordion in personal and commercial projects?
Spring Expandable FAQ Accordion's live demo, prompt, DESIGN.md, and shadcn Registry endpoint are free for personal non-commercial projects under CC BY-NC 4.0. Commercial apps and client delivery require VibeFather Pro.

---

[← All assets](../../README.md) · [All UI components](../README.md) · [Spring Expandable FAQ Accordion on VibeFather](https://vibefather.ai/components/spring-expandable-faq-accordion?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
