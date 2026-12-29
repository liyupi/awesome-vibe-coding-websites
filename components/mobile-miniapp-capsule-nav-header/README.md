# Mobile Miniapp Capsule Nav Header

> Frosted mobile mini-app navigation bar with dual-action capsule pill, route title transitions, and spring action sheet.

<a href="https://vibefather.ai/components/mobile-miniapp-capsule-nav-header?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/mobile-miniapp-capsule-nav-header/2444e608-6506-45b0-b49c-88ef140ea9a5/webp.ec4698eb77.webp" width="100%" alt="Mobile Miniapp Capsule Nav Header — Mobile Mini-App Capsule Nav Header UI built by Claude Opus 5.6"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/components/mobile-miniapp-capsule-nav-header?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Mobile Miniapp Capsule Nav Header is a standalone, zero-chrome React and Tailwind UI primitive showcasing the translucent navigation bar and right-aligned dual-action capsule menu familiar to modern embedded mobile applications. Centered on a calm frosted-daylight studio backdrop with zero page headers, sidebars, or outer clutter, the component opens directly in an active nested route so visitors immediately experience the balanced left Back/Home controls, centered animated title, and crisp right capsule pill combining a three-dot More trigger with a concentric Close ring separated by a subtle hairline divider. Clicking interactive cards inside the lightweight viewport smoothly pushes deeper routes with spring-driven title cross-fades and switches between frosted light glass and adaptive dark translucent styling over immersive hero banners as the content scrolls underneath. Tapping the capsule ellipsis springs open a frosted bottom action sheet packed with working Share, Pin to Top, Copy Link, Reload View, Floating Bubble, and Permissions actions complete with live status toasts and subtle Web Audio micro-clicks. Tapping the concentric Close control gracefully collapses the mini-app into a centered recovery pill for effortless replay. A minimal floating Controls and Code pill anchored to the bottom-right corner lets developers test header variants, jump navigation depths, toggle the action sheet, mute audio, and copy clean typed TSX code. Self-hosted OFL typography, zero external requests, full prefers-reduced-motion handling, and 390px mobile zero-overflow fidelity make it ready to drop into any mobile web project.

| | |
|---|---|
| Asset kind | [Standalone UI Component](../README.md) |
| Style | Frosted Daylight Product, Calm Modular Workspace, Minimal |
| Effects | Micro-interactions, Page Transitions, Tactile Sound |
| Stack | Vite 6 + React 19 + TypeScript + Tailwind CSS v4 + motion + lucide-react |
| shadcn CLI | `npx shadcn@latest add https://vibefather.ai/r/mobile-miniapp-capsule-nav-header.json` |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Claude Code |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/components/mobile-miniapp-capsule-nav-header?case=2444e608-6506-45b0-b49c-88ef140ea9a5&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/mobile-miniapp-capsule-nav-header/2444e608-6506-45b0-b49c-88ef140ea9a5/shot_desktop.aa785ec548.webp" width="100%" alt="Mobile Miniapp Capsule Nav Header — Specialty tea tasting mini-app, built by Claude Opus 5.6 in Claude Code"></a><br>
<b>Specialty tea tasting mini-app</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Claude Code · <a href="https://vibefather.ai/components/mobile-miniapp-capsule-nav-header?case=2444e608-6506-45b0-b49c-88ef140ea9a5&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Fictional mini-app name | Lumen Tea Club |
| `[PRIMARY_ROUTE]` | Default active nested route title | Matcha Tasting Pass |
| `[ITEM_SUBTITLE]` | Concise detail subtitle inside the active view | Ceremonial First Flush · Counter B |
| `[IMMERSIVE_ROUTE]` | Title of the dark-frost immersive hero route | Roast Explorer |
| `[PASS_CODE]` | Short non-dated pass or reference identifier | Pass #LT-309 |

## How to use it

1. Install directly with `npx shadcn@latest add https://vibefather.ai/r/mobile-miniapp-capsule-nav-header.json`, or copy [prompt.md](prompt.md) / run `npx vibefather add mobile-miniapp-capsule-nav-header`.
2. Replace the `[VARIABLES]` with your own brand, labels and palette.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent to adapt to React, Vue, Svelte or plain HTML. [DESIGN.md](DESIGN.md) holds the standalone tokens.

## Make it yours

- A tea or coffee subscription mini-app: set [BRAND] to your club, [PRIMARY_ROUTE] to the current tasting pass and [PASS_CODE] to your member reference, then relabel the action sheet tiles for your own account actions.
- A restaurant reservation mini-app: use [IMMERSIVE_ROUTE] for a dark hero menu route and replace the preview cards with table bookings, keeping the Back and Home pills for depth.
- A design-system team shipping a shared header: keep the default routes as a reference, swap the ambient washes for your brand colors and hand the copied header code to your engineers.
- A product launch microsite for a mobile app: set [BRAND] to the app name, [ITEM_SUBTITLE] to your launch line and point the Share action at your own landing page.

## FAQ

### How do I change the brand name, route titles and pass code in the Mobile Miniapp Capsule Nav Header?
The Mobile Miniapp Capsule Nav Header keeps all copy, routes, action-sheet labels and permission toggles in one content file. Set [BRAND] to your mini-app name, [PRIMARY_ROUTE] to the nested route that should open first, [ITEM_SUBTITLE] to the short detail line inside the active card, [IMMERSIVE_ROUTE] to the title of the dark-frost hero route, and [PASS_CODE] to your own non-dated reference identifier. Rewrite any remaining labels for your product, keeping the same length and tone.

### What is the capsule pill in the right corner of the navigation bar and what does it do?
The capsule pill is an 86 by 32 pixel frosted control split by a hairline divider. The left half holds a three-dot More trigger that springs open a bottom action sheet with Share, Pin to Top, Copy Link, Reload View, Floating Bubble and Permissions actions, each with a live status toast. The right half holds a concentric Close ring that collapses the mini-app into a centered recovery pill you can tap to reopen.

### Can I drop this frosted navigation header into an existing React project?
The Mobile Miniapp Capsule Nav Header is built as a standalone, zero-chrome React and Tailwind CSS component, so it can be lifted into an existing mobile web project rather than used as a full site. The floating Controls and Code pill lets you test header variants, jump navigation depths, toggle the action sheet, mute the Web Audio clicks and copy clean typed code for the header and action sheet.

### Does the header adapt to dark hero images when the content scrolls underneath?
The Mobile Miniapp Capsule Nav Header interpolates its header background frost opacity and blur depth as the internal viewport scrolls, and switches between light frosted glass and dark translucent styling on immersive routes such as the default Roast Explorer title. The left Back and Home controls, centered animated route title and right capsule pill all follow that contrast change, so glyphs stay legible over dark hero content.

### Is the Mobile Miniapp Capsule Nav Header free to use, and what about the motion and sound effects?
The Mobile Miniapp Capsule Nav Header is a free template: its prompt and DESIGN.md are free for personal, non-commercial use under CC BY-NC 4.0, and commercial or client work needs Pro. The spring route transitions, staggered action-sheet entrance, Web Audio micro-clicks and frosted scroll effects all come with the template, and every motion sequence degrades to instant opacity changes under prefers-reduced-motion.

### How do I install or reuse the Mobile Miniapp Capsule Nav Header UI component in my project?
Run npx shadcn@latest add https://vibefather.ai/r/mobile-miniapp-capsule-nav-header.json for direct React + Tailwind integration, or copy the prompt (npx vibefather add mobile-miniapp-capsule-nav-header) and replace [BRAND], [PRIMARY_ROUTE], [ITEM_SUBTITLE] and [IMMERSIVE_ROUTE] inside Claude Code, Cursor, or Codex.

### Does Mobile Miniapp Capsule Nav Header work with Vue, Svelte, Ant Design, or non-shadcn apps?
Yes. Alongside React/Tailwind source and shadcn Registry JSON, Mobile Miniapp Capsule Nav Header includes a framework-agnostic prompt and Google Labs DESIGN.md tokens so any AI coding agent can adapt the exact physics, surfaces, and states to your stack.

### Can I use Mobile Miniapp Capsule Nav Header in personal and commercial projects?
Mobile Miniapp Capsule Nav Header's live demo, prompt, DESIGN.md, and shadcn Registry endpoint are free for personal non-commercial projects under CC BY-NC 4.0. Commercial apps and client delivery require VibeFather Pro.

---

[← All assets](../../README.md) · [All UI components](../README.md) · [Mobile Miniapp Capsule Nav Header on VibeFather](https://vibefather.ai/components/mobile-miniapp-capsule-nav-header?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
