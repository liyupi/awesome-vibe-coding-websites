# Navigation Bars & Command Kit

> 10 flagship web navigation & command-bar components: magnetic pill nav, mega-menu, ⌘K palette, collapsible sidebar rail & TSX copy.

<a href="https://vibefather.ai/templates/navigation-bars-command-kit?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/navigation-bars-command-kit/cfca6c73-632f-4655-b092-e1da3fa74c8b/webp.5df2a8d38f.webp" width="100%" alt="Navigation Bars &amp; Command Kit — 10 Interactive Navigation Bar &amp; Command Palette Components built by Claude Opus 5.6"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/navigation-bars-command-kit?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

An interactive specimen book of 10 modern navigation components engineered for SaaS apps, developer docs, and editorial websites. Play with a Magnetic Sliding-Pill Top Nav, Structured Multi-Column Mega-Menu, Keyboard-First ⌘K Command Palette, Collapsible Icon-to-Label Sidebar Rail, Dynamic Breadcrumb Path Bar, Floating Mobile Tab Dock, Contextual Floating Action Bar, Segmented Workspace Switcher, Docs Table-of-Contents Scroll Spy, and Split Minimal Editorial Header — each with Light/Dark preview and 1-click React/Tailwind copy.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) |
| Site type | [UI Kit](../../types/ui-kit.md), [SaaS](../../types/saas.md) |
| Style | [Minimal](../../styles/minimal.md), [Clean](../../styles/clean.md), [Swiss](../../styles/swiss.md) |
| Effects | Micro-interactions, Cursor Effects |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Cursor |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/navigation-bars-command-kit?case=cfca6c73-632f-4655-b092-e1da3fa74c8b&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/navigation-bars-command-kit/cfca6c73-632f-4655-b092-e1da3fa74c8b/shot_desktop.f839de33e7.webp" width="100%" alt="Navigation Bars &amp; Command Kit — NavCraft — 10 Web Navigation Primitives, built by Claude Opus 5.6 in Cursor"></a><br>
<b>NavCraft — 10 Web Navigation Primitives</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Cursor · <a href="https://vibefather.ai/templates/navigation-bars-command-kit?case=cfca6c73-632f-4655-b092-e1da3fa74c8b&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[APP_NAME]` | Demo brand name | NavCraft |
| `[NAV_CTA]` | Header primary CTA | Get Started |
| `[CMD_HINT]` | Command palette placeholder | Type a command or search docs... |

## How to use it

1. Copy [prompt.md](prompt.md), or run `npx vibefather add navigation-bars-command-kit` in your project.
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A developer-docs team: set APP_NAME to your product, point CMD_HINT at your search index, and use the Docs Scroll-Spy TOC Rail as the sidebar.
- A SaaS product launch: set NAV_CTA to your signup action and swap the Mega-Menu's featured card for your pricing and changelog links.
- A design-system maintainer: keep the studio toolbar and category filters, then replace the 10 stages with your own component library's navigation patterns.
- An editorial site: use the Minimal Editorial Split Header and the Breadcrumb Path Switcher, set APP_NAME to your publication, and drop the command palette if it's not needed.

## FAQ

### Which navigation components are included in the Navigation Bars & Command Kit?
The Navigation Bars & Command Kit ships 10 live, interactive navigation components: a Magnetic Sliding-Pill Top Nav, a Multi-Column Product Mega-Menu, a keyboard-first ⌘K Command Palette, a Collapsible Workspace Sidebar Rail, an Interactive Breadcrumb & Path Switcher, a Floating Glass Mobile Bottom Tab Bar, a Contextual Multi-Select Floating Action Bar, Dual-Row SaaS Sub-Nav Tabs, a Docs Scroll-Spy TOC Rail, and a Minimal Editorial Split Header. Each stage lets you resize the viewport, switch Light and Dark, and copy the React and Tailwind code.

### Is the Navigation Bars & Command Kit free to use?
The Navigation Bars & Command Kit is a free template. Its prompt and DESIGN.md are free for personal, non-commercial use under CC BY-NC 4.0. Commercial or client work needs a VibeFather Pro license, which also unlocks the source code of the demos. You can add the kit to a project with the command npx vibefather add navigation-bars-command-kit.

### How do I change the brand name and call-to-action in the navigation previews?
The Navigation Bars & Command Kit exposes three variables you set before building: APP_NAME (default NavCraft) becomes the logo inside the previews, NAV_CTA (default Get Started) is the primary button in the top bars, and CMD_HINT (default Type a command or search docs...) is the placeholder in the ⌘K palette. Replace each variable with your own values and keep the layout, colors, and motion as described.

### Can I copy the React and Tailwind code for a single navigation component?
Yes. Every stage in the Navigation Bars & Command Kit has a Copy TSX button that opens a slide-over drawer with syntax-highlighted React and Tailwind source, plus a Copy AI Prompt button if you want to regenerate the component. The snippets use clean module imports and contain no external CDN links, so you can paste them straight into a React and Tailwind project.

### How do I make the ⌘K command palette and navigation keyboard-accessible?
The ⌘K Command Palette in the Navigation Bars & Command Kit includes real fuzzy filtering, arrow-key navigation, recent history, and nested sub-actions, so it works without a mouse. The Magnetic Sliding-Pill Top Nav and the Collapsible Sidebar Rail also respond to keyboard focus. Check focus rings in both Light and Dark previews, then keep the same focus-visible styling when you copy the TSX into your app.

### How do I build a navigation bars & command kit website template with AI?
Copy the prompt from this page or run npx vibefather add navigation-bars-command-kit, replace [APP_NAME], [NAV_CTA] and [CMD_HINT] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the Navigation Bars & Command Kit website template demo?
The NavCraft — 10 Web Navigation Primitives case was built by Claude Opus 5.6 in Cursor. Each build used the published prompt with nothing added.

### What tech stack and pages does the Navigation Bars & Command Kit website template use?
Navigation Bars & Command Kit is a single-page website template tailored for showcasing work and product launches, built with React, Tailwind CSS and Typescript and micro-interactions and cursor effects. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the Navigation Bars & Command Kit website template for a client or a business?
The Navigation Bars & Command Kit website template prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the Navigation Bars & Command Kit website template work on mobile?
Yes. Every Navigation Bars & Command Kit build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) · [Navigation Bars & Command Kit on VibeFather](https://vibefather.ai/templates/navigation-bars-command-kit?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
