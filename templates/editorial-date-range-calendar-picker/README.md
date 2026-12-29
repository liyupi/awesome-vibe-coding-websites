# Editorial Warm-Paper Date Range Picker

> Warm archival paper dual-month date range picker with hover ribbon, animated stay pills, and Copy TSX.

<a href="https://vibefather.ai/templates/editorial-date-range-calendar-picker?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/editorial-date-range-calendar-picker/5576378e-d276-4e0a-8545-16c827728c0d/webp.ab10b8c857.webp" width="100%" alt="Editorial Warm-Paper Date Range Picker — Editorial Warm-Paper Date Range Picker UI built by Claude Opus 5.6"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/editorial-date-range-calendar-picker?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Editorial Warm-Paper Date Range Picker is a standalone hospitality and SaaS calendar component crafted for frontend engineers, boutique travel platforms, studio booking apps, and refined scheduling interfaces. Framed alone on a pure warm archival linen canvas (#F7F4EE) with zero permanent headers, sidebars, marketing paragraphs, or footers, the centered dual-month picker opens pre-selected on an iconic five-night autumn stay (Oct 14 to Oct 19) so its warm terracotta endpoint pills and seamless apricot-linen connecting ribbon stand out unmistakably on first paint. At the top of the card, an animated Check-in and Check-out pill header glides an active selection capsule between arrival and departure slots while displaying live tabular night counts that preview dynamically during pointer hover. Directly beneath sits a crisp bar of quick range preset pills — This weekend, 5 nights, 7 nights, and Next month — enabling single-click range switches with smooth transitions. Across the side-by-side dual-month editorial calendar grid, moving the pointer after choosing a start date paints a fluid translucent hover-range highlight ribbon seamlessly across week rows and month boundaries, paired with complete keyboard grid navigation via Arrow keys, PageUp, PageDown, Enter, and Escape. A minimal floating Controls and Code pill pinned 16px from the outer bottom-right corner reveals archival paper tone presets, terracotta or forest moss ink accents, Sunday or Monday week-start toggles, minimum-stay constraints, and a collapsible slide-over drawer offering instant one-click copyable standalone React TSX and Tailwind CSS 4 code. Swap brand, context, arrival labels, and accent hex in one centralized content file.

| | |
|---|---|
| Category | [Local Business & Services](../../README.md#local-business--services) |
| Site type | UI Component |
| Style | [Editorial](../../styles/editorial.md), [Warm](../../styles/warm.md), [Minimal](../../styles/minimal.md) |
| Effects | Micro-interactions |
| Stack | Vite 6 + React 19 + TypeScript + Tailwind CSS 4 + lucide-react + @tailwindcss/vite |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Claude Code |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/editorial-date-range-calendar-picker?case=5576378e-d276-4e0a-8545-16c827728c0d&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/editorial-date-range-calendar-picker/5576378e-d276-4e0a-8545-16c827728c0d/shot_desktop.2edf1dee1f.webp" width="100%" alt="Editorial Warm-Paper Date Range Picker — Boutique autumn residency stay, built by Claude Opus 5.6 in Claude Code"></a><br>
<b>Boutique autumn residency stay</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Claude Code · <a href="https://vibefather.ai/templates/editorial-date-range-calendar-picker?case=5576378e-d276-4e0a-8545-16c827728c0d&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Invented hospitality or studio brand name | Sable & Birch |
| `[BOOKING_CONTEXT]` | Subtle stay or booking subtitle | Autumn Residency |
| `[CHECKIN_LABEL]` | Start date pill caption | Check-in |
| `[CHECKOUT_LABEL]` | End date pill caption | Check-out |
| `[ACCENT_HEX]` | Primary editorial accent color hex | #B44C2E |

## How to use it

1. Copy [prompt.md](prompt.md), or run `npx vibefather add editorial-date-range-calendar-picker` in your project.
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A boutique inn or guesthouse: set the brand and booking context to your property, relabel check-in and check-out as arrival and departure, and set the accent hex to your own ink color.
- A photography or design studio: keep the dual-month grid, swap the booking context for a session label such as Studio Hire, and use the minimum-stay control to enforce your shortest booking.
- A residency or retreat program: rename the context to your season, turn on Monday week start to match your calendar, and use the 7 nights preset to match your standard stay length.
- A SaaS trial or rental dashboard: lift the standalone picker out of the demo, drop the brand and labels, and feed the committed range into your own availability or billing logic.

## FAQ

### Is the Editorial Warm-Paper Date Range Picker free to use on a personal project?
The Editorial Warm-Paper Date Range Picker is a free template on VibeFather. Its prompt and DESIGN.md are free for personal, non-commercial use under CC BY-NC 4.0. Commercial or client work needs Pro, which also covers the source code of the live demo. You can still read the brief, stack and variables on the page before deciding.

### What can I change about the calendar without rewriting the picker?
The Editorial Warm-Paper Date Range Picker centralizes its copy and settings. Swap the brand name, booking context, check-in and check-out labels, and the accent hex in the content file. Inside the floating Controls pill you can switch between warm-linen, ivory-gallery and espresso-study paper tones, pick terracotta, forest moss or deep ink accents, and toggle Sunday or Monday week start.

### How do I add the picker to an existing React site?
Open the Code pill in the bottom-right corner of the Editorial Warm-Paper Date Range Picker demo and copy the standalone React and Tailwind CSS component. It is written as a self-contained module with no headers, sidebars or footers, so you can drop it into a booking page or a booking flow. Then set your brand, labels and accent hex in the content file and connect the committed range to your own availability data.

### Does the date range picker support keyboard navigation and minimum stays?
The Editorial Warm-Paper Date Range Picker supports full keyboard grid navigation. Arrow keys move by a day or a week, PageUp and PageDown jump a month pair, Home and End reach the week edges, Enter commits a start or end date, and Escape cancels an in-progress end date and restores the previous range. The Controls pill also exposes a minimum-stay constraint that the Enter key honors.

### What are the preset ranges and hover preview doing in the calendar?
The Editorial Warm-Paper Date Range Picker opens pre-selected on a five-night autumn stay and shows a quick preset bar for This weekend, 5 nights, 7 nights and Next month. Hovering after you pick a start date paints a translucent preview ribbon across weeks and month boundaries, while the check-in and check-out pills animate a live night count before you commit the range.

### How do I build an editorial Warm-Paper date range picker website template with AI?
Copy the prompt from this page or run npx vibefather add editorial-date-range-calendar-picker, replace [BRAND], [BOOKING_CONTEXT], [CHECKIN_LABEL] and [CHECKOUT_LABEL] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the Editorial Warm-Paper Date Range Picker website template demo?
The Boutique autumn residency stay case was built by Claude Opus 5.6 in Claude Code. Each build used the published prompt with nothing added.

### What tech stack and pages does the Editorial Warm-Paper Date Range Picker website template use?
Editorial Warm-Paper Date Range Picker is a single-page website template tailored for bookings & reservations and showcasing work, built with React and Tailwind CSS and micro-interactions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the Editorial Warm-Paper Date Range Picker website template for a client or a business?
The Editorial Warm-Paper Date Range Picker website template prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the Editorial Warm-Paper Date Range Picker website template work on mobile?
Yes. Every Editorial Warm-Paper Date Range Picker build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More Local Business & Services](../../README.md#local-business--services) · [Editorial Warm-Paper Date Range Picker on VibeFather](https://vibefather.ai/templates/editorial-date-range-calendar-picker?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
