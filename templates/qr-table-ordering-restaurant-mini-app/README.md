# QR Table Ordering Restaurant Mini-App <sup>PRO</sup>

> QR table ordering mini-app with shared diner cart, dish customization, kitchen prep tracker, and split bill.

<a href="https://vibefather.ai/templates/qr-table-ordering-restaurant-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/qr-table-ordering-restaurant-mini-app/39202180-c8eb-47fa-85e6-1e530dc2ade7/webp.6f88f0ba3c.webp" width="100%" alt="QR Table Ordering Restaurant Mini-App — Mobile-First QR Dining &amp; Split-Bill Mini-App built by Claude Opus 5.6 and GPT-6.3 Astra"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/qr-table-ordering-restaurant-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

A tactile, mobile-first QR table ordering and group dining mini-app crafted for modern bistros, izakayas, noodle bars, and casual sit-down restaurants. Designed around a warm humanist paper palette with appetizing terracotta and saffron accents, it handles the complete scan-to-settle dining loop without any backend dependencies. Guests browse a dual-pane menu featuring a sticky category sidebar, dietary filter pills, and handcrafted inline SVG dish illustrations, then tap any plate to open a smooth customization bottom sheet for portion sizing, spice heat levels, paid add-ons, and kitchen notes. Multiple diners at the same table share a live synchronized cart capsule anchored at the bottom of the screen, complete with color-coded diner avatars, active guest switching, and per-diner item groupings. Once a round is sent, diners switch to the live kitchen ticket tracker to watch dishes move from order received through hearth firing, plating, and table delivery, or summon a server for water and utensils with a single tap. At the end of the meal, an itemized warm-paper receipt supports tip selection and instant equal or by-diner split-bill settlement. On phones and narrow screens up to 640px wide, the interface renders edge-to-edge as a native mini-app shell with zero horizontal overflow; on desktop screens, it presents a crisp centered interactive mobile viewport framed on an editorial linen stage alongside scenario and table quick-switchers for effortless live review. Swap the restaurant name, cuisine subtitle, address, table label, and currency variables in one content module to adapt the entire dining experience in minutes.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../categories/saas-ai-apps.md) |
| Site type | [Mobile App](../../types/mobile-app.md), [Restaurant](../../types/restaurant.md) |
| Style | [Warm Humanist SaaS](../../styles/warm-humanist-saas.md), [Minimal](../../styles/minimal.md), [Warm Paper](../../styles/warm-paper.md) |
| Effects | Micro-interactions, Page Transitions |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 3 |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Claude Code, <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="13" height="13" alt=""></picture> [GPT-6.3 Astra](../../models/gpt-6-3-astra.md) in Codex |
| Access | Pro — brief, stack and variables are public; [full prompt & source with VibeFather Pro](https://vibefather.ai/templates/qr-table-ordering-restaurant-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/qr-table-ordering-restaurant-mini-app?case=39202180-c8eb-47fa-85e6-1e530dc2ade7&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/qr-table-ordering-restaurant-mini-app/39202180-c8eb-47fa-85e6-1e530dc2ade7/shot_desktop.26417cb44e.webp" width="100%" alt="QR Table Ordering Restaurant Mini-App — Wood-fired Levantine bistro, built by Claude Opus 5.6 in Claude Code"></a><br>
<b>Wood-fired Levantine bistro</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Claude Code · <a href="https://vibefather.ai/templates/qr-table-ordering-restaurant-mini-app?case=39202180-c8eb-47fa-85e6-1e530dc2ade7&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/qr-table-ordering-restaurant-mini-app?case=15a3013d-706d-481c-802d-6902a1400b4d&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/qr-table-ordering-restaurant-mini-app/15a3013d-706d-481c-802d-6902a1400b4d/shot_desktop.01481286fd.webp" width="100%" alt="QR Table Ordering Restaurant Mini-App — Charcoal robata izakaya, built by GPT-6.3 Astra in Codex"></a><br>
<b>Charcoal robata izakaya</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="12" height="12" alt=""></picture>&nbsp;GPT-6.3 Astra in Codex · <a href="https://vibefather.ai/templates/qr-table-ordering-restaurant-mini-app?case=15a3013d-706d-481c-802d-6902a1400b4d&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Restaurant name | Saffron Hearth Bistro |
| `[CUISINE_SUBTITLE]` | Cuisine subtitle | Wood-Fired Levantine & Spice Kitchen |
| `[LOCATION]` | Neighborhood address | 214 Mercer Courtyard, Portland |
| `[TABLE_CODE]` | Default table label | Table 08 · Courtyard Booth |
| `[CURRENCY]` | Currency symbol | $ |

## How to use it

1. Get the full prompt on the [template page](https://vibefather.ai/templates/qr-table-ordering-restaurant-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) (VibeFather Pro), or read the public part in [prompt.md](prompt.md).
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A noodle bar: set the brand and cuisine subtitle to your shop, keep the spice heat levels and kitchen notes, and relabel the table code to your counter seats.
- An izakaya with shared plates: group the menu into small plates and skewers, and use the per-diner cart groupings so each round is attributed to the guest who ordered it.
- A bistro running a lunch service: trim the dish list to a fixed set, set the currency symbol for your market, and keep the split-bill receipt for groups settling together.
- A hospitality founder pitching a client: swap the location and table label for the venue being proposed, then walk through the kitchen tracker and receipt as a live demo.

## FAQ

### How does the shared table cart work when several diners order from the same QR code?
The QR Table Ordering Restaurant Mini-App keeps one cart per table that every guest on the same screen shares. Diners appear as color-coded avatars, you can switch the active guest, and items are grouped per diner so each person's order stays visible. The cart capsule stays anchored at the bottom of the phone screen, so anyone at the table can add a dish, adjust a portion or send the round without losing track of who ordered what.

### Can guests customize dishes, add spice levels and leave kitchen notes before ordering?
Tapping any dish in the QR Table Ordering Restaurant Mini-App opens a customization bottom sheet. Guests choose a portion size, pick a spice heat level, add paid extras and type a note for the kitchen. The same sheet is where the dish joins the shared table cart, so a diner ordering a large extra-hot plate with a note sees the price update before the round is sent to the kitchen.

### Does the QR Table Ordering Restaurant Mini-App need a backend or payment processor to run?
The QR Table Ordering Restaurant Mini-App runs entirely on local state with no backend, server code or external APIs. Cart items, the active diner, kitchen rounds, tip percentage, split mode and per-diner payment status are stored in the browser, and a Reset Demo action clears everything. That makes it useful for previewing the full scan-to-settle loop, while real orders and payments would need to be connected to your own systems.

### How do I change the restaurant name, table label and currency in the template?
The QR Table Ordering Restaurant Mini-App centralizes its content in one module, so you set the restaurant name, cuisine subtitle, neighborhood address, table label and currency symbol in a single place and the header, menu, kitchen tracker and receipt all update. The table label is what guests see on the active dining session, and the currency symbol is used across menu cards, the cart and the split bill.

### What can I use the QR Table Ordering Restaurant Mini-App template for commercially?
The QR Table Ordering Restaurant Mini-App is a Pro template. Pro members see the brief, stack and variables publicly and get the full prompt plus the source code of the demos for commercial and client work. Free templates on VibeFather are licensed for personal, non-commercial use, so a restaurant build you intend to deploy for a paying client needs Pro.

### How do I build a QR table ordering restaurant Mini-App template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add qr-table-ordering-restaurant-mini-app, replace [BRAND], [CUISINE_SUBTITLE], [LOCATION] and [TABLE_CODE] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the QR Table Ordering Restaurant Mini-App template demo?
The Wood-fired Levantine bistro case was built by Claude Opus 5.6 in Claude Code; the Charcoal robata izakaya case was built by GPT-6.3 Astra in Codex. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the QR Table Ordering Restaurant Mini-App template use?
QR Table Ordering Restaurant Mini-App is a 3-page website template tailored for selling online and bookings & reservations, built with React and Tailwind CSS and micro-interactions and page transitions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the QR Table Ordering Restaurant Mini-App template free to use?
QR Table Ordering Restaurant Mini-App is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the QR Table Ordering Restaurant Mini-App template work on mobile?
Yes. Every QR Table Ordering Restaurant Mini-App build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All assets](../../README.md) · [More SaaS, AI & App Sites](../../categories/saas-ai-apps.md) · [QR Table Ordering Restaurant Mini-App on VibeFather](https://vibefather.ai/templates/qr-table-ordering-restaurant-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
