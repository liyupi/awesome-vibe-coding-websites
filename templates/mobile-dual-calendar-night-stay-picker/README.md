# Mobile Dual Calendar Night Stay Picker <sup>PRO</sup>

> Warm-paper editorial dual-month boutique stay range picker with continuous capsule fills, nightly rates, and live total.

<a href="https://vibefather.ai/templates/mobile-dual-calendar-night-stay-picker?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/mobile-dual-calendar-night-stay-picker/7afcf0a2-1f4a-4be5-a634-cfee21f859ec/webp.1d8f9a212c.webp" width="100%" alt="Mobile Dual Calendar Night Stay Picker — Warm Paper Mobile Stay Range Calendar built by Claude Opus 5.6"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/mobile-dual-calendar-night-stay-picker?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

A standalone warm-paper editorial check-in and check-out range picker component staged on an uncluttered warm stone canvas. Built for boutique hotels, architectural cabins, wellness retreats, and hospitality booking flows, the component focuses on tactile range selection and immediate price transparency. It opens in its signature active state with a pre-selected multi-night stay across two consecutive months titled purely by month name with zero calendar year headers. Each available day displays its crisp day number paired with a tabular monospace nightly rate micro-label, subtle sage indicators for lowest off-peak rates, and muted crossed-out blackout days that automatically prevent invalid stays spanning sold-out nights. Tapping start and end days paints a seamless continuous capsule band with soft clay mid-range shading, terracotta endpoint pills, and live pointer hover previews while selecting check-out. A pinned stay summary footer dynamically calculates total nights, nightly breakdown, and stay price alongside a one-tap Clear action and tactile Reserve confirmation feedback. Desktop viewports present a poised two-month editorial sheet while 390px mobile viewports reflow naturally into a smooth vertical dual-month stack with generous touch targets and zero horizontal overflow. Live currency conversion, minimum-night enforcement, subtle Web Audio taps, and copyable standalone React TSX code sit inside a compact bottom-right floating Controls and Code pill.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) |
| Site type | [Mobile App](../../types/mobile-app.md) |
| Style | [Editorial](../../styles/editorial.md), [Minimal](../../styles/minimal.md), [Warm Paper](../../styles/warm-paper.md) |
| Effects | Micro-interactions, Tactile Sound |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Claude Code |
| Access | Pro — brief, stack and variables are public; [full prompt with VibeFather Pro](https://vibefather.ai/templates/mobile-dual-calendar-night-stay-picker?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/mobile-dual-calendar-night-stay-picker?case=7afcf0a2-1f4a-4be5-a634-cfee21f859ec&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/mobile-dual-calendar-night-stay-picker/7afcf0a2-1f4a-4be5-a634-cfee21f859ec/shot_desktop.78c7e27346.webp" width="100%" alt="Mobile Dual Calendar Night Stay Picker — Coastal Limestone Guesthouse, built by Claude Opus 5.6 in Claude Code"></a><br>
<b>Coastal Limestone Guesthouse</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Claude Code · <a href="https://vibefather.ai/templates/mobile-dual-calendar-night-stay-picker?case=7afcf0a2-1f4a-4be5-a634-cfee21f859ec&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Boutique property name | Casa Marlow |
| `[SUITE_NAME]` | Room or suite category | Courtyard Terrace Suite |
| `[BASE_RATE]` | Baseline midweek nightly rate (numeric) | 225 |
| `[CURRENCY_SYMBOL]` | Default currency symbol | $ |
| `[STAY_PERK]` | Included stay detail | Morning pastry & late checkout |

## How to use it

1. Get the full prompt on the [template page](https://vibefather.ai/templates/mobile-dual-calendar-night-stay-picker?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) (VibeFather Pro), or read the public part in [prompt.md](prompt.md).
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A boutique guesthouse: set [BRAND] to your property, [SUITE_NAME] to your best room, and [BASE_RATE] to your midweek rate so nightly labels match your real pricing.
- An architectural cabin rental: rename [SUITE_NAME] to the cabin, raise weekend rates through [BASE_RATE], and mark booked nights as blackout cells in the month schedules.
- A wellness retreat: use [STAY_PERK] for the included treatment or meal, and set the minimum-night rule in the Controls pill to match your retreat length.
- A hospitality startup building a booking flow: reuse the picker inside your own checkout and wire the Reserve action to your reservation system.

## FAQ

### What does the Mobile Dual Calendar Night Stay Picker actually show on screen?
The Mobile Dual Calendar Night Stay Picker stages two consecutive months titled only by month name, each day showing its number plus a small monospace nightly rate. Lowest off-peak nights carry a subtle sage indicator, sold-out nights appear muted and crossed out, and a pinned footer totals your nights and stay price with Clear and Reserve actions. A small floating pill bottom right holds settings and the copyable React code.

### How do I change the hotel name, suite and nightly rate in this picker?
Set [BRAND] to your property name, [SUITE_NAME] to the room or suite shown under it, and [BASE_RATE] to your baseline midweek rate, which the picker uses to derive weekday, weekend and off-peak per-day labels. [CURRENCY_SYMBOL] sets the prefix on every rate and the live total, and [STAY_PERK] fills the note in the summary bar, for example morning pastry and late checkout.

### Can I use the Mobile Dual Calendar Night Stay Picker in a client booking flow?
Commercial and client work needs VibeFather Pro. The Mobile Dual Calendar Night Stay Picker is a Pro template, so the brief, stack and variables are public while the full prompt and the demo source code come with Pro membership. The picker is standalone React and Tailwind CSS with no backend, so you can drop it into a hospitality booking page once you have access.

### How does the picker stop guests booking across a sold-out night?
Sold-out days are rendered as muted crossed-out cells, and the Mobile Dual Calendar Night Stay Picker automatically prevents a range that would span them. When you tap a check-in day, the picker only accepts a check-out that keeps the stay valid, and it also enforces a minimum-night rule set in the floating Controls pill. An invalid span triggers a small shake instead of a selection.

### Does the night stay picker need a backend or a booking API?
The Mobile Dual Calendar Night Stay Picker ships with no backend, no server code and no external APIs. Nightly rates, blackout days and the two month schedules are fictional sample data held in one content file, so you edit that file to match your real availability and pricing. Reserve only gives tactile confirmation feedback; connecting it to your own booking system is a change you make yourself.

### How do I build a mobile dual calendar night stay picker website template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add mobile-dual-calendar-night-stay-picker, replace [BRAND], [SUITE_NAME], [BASE_RATE] and [CURRENCY_SYMBOL] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the Mobile Dual Calendar Night Stay Picker website template demo?
The Coastal Limestone Guesthouse case was built by Claude Opus 5.6 in Claude Code. Each build used the published prompt with nothing added.

### What tech stack and pages does the Mobile Dual Calendar Night Stay Picker website template use?
Mobile Dual Calendar Night Stay Picker is a single-page website template tailored for bookings & reservations and creative, built with React and Tailwind CSS and micro-interactions and tactile sound. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the Mobile Dual Calendar Night Stay Picker website template free to use?
Mobile Dual Calendar Night Stay Picker is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the Mobile Dual Calendar Night Stay Picker website template work on mobile?
Yes. Every Mobile Dual Calendar Night Stay Picker build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) · [Mobile Dual Calendar Night Stay Picker on VibeFather](https://vibefather.ai/templates/mobile-dual-calendar-night-stay-picker?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
