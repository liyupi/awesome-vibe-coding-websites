# Restaurant POS Interface <sup>PRO</sup>

> Touch-first restaurant POS terminal with live floor map, course firing, split check, and KDS queue.

<a href="https://vibefather.ai/templates/restaurant-pos-interface?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/restaurant-pos-interface/2c0c6aca-4a42-45ed-9a8e-cfc3c8a1f836/webp.83d22d1bb6.webp" width="100%" alt="Restaurant POS Interface — Touch-First Restaurant POS &amp; Table Order System built by MiniMax M4 and Gemini 4 Neon"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/restaurant-pos-interface?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文译文](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md)

Restaurant POS Interface is a fast, high-contrast touch-first point-of-sale and dining-room service terminal engineered for independent restaurants, wood-fired bistros, cocktail bars, and hospitality SaaS builders. Opening directly into a responsive operational split-pane workspace, servers switch seamlessly between an interactive Dining Room Floor Map (12 tables across Main Dining, Counter Bar, and Courtyard Patio displaying live Open, Seated, Firing, and Check Dropped states), a fast category-tabbed Menu Order Pad, and a live Kitchen Display System (KDS) ticket rail. Tapping any menu item adds it straight to the active table check or opens a quick Modifier Sheet for cooking temperature, course assignment (Course 1 / Course 2 / Beverage), and allergy notes. Clicking Fire to Kitchen dispatches real numbered tickets to the KDS view where line cooks can bump dishes from Preparing to Ready, updating table status immediately. At settlement time, servers can split checks evenly across 2 to 6 guests, adjust suggested tip percentages, capture simulated card or cash payment, inspect a crisp printable itemized receipt, and track live shift revenue totals—all persisted cleanly in localStorage with zero backend dependencies. Built with Vite, React, TypeScript, Tailwind CSS, and self-hosted Inter and JetBrains Mono fonts.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) |
| Site type | [Restaurant](../../types/restaurant.md), [Dashboard](../../types/dashboard.md) |
| Style | [Minimal](../../styles/minimal.md), [Swiss](../../styles/swiss.md), [Bento Grid](../../styles/bento.md) |
| Effects | Micro-interactions |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/minimax.svg" width="13" height="13" alt=""> [MiniMax M4](../../models/minimax-m4.md) in MiniMax Code, <img src="https://vibefather.ai/icons/tools/gemini.svg" width="13" height="13" alt=""> [Gemini 4 Neon](../../models/gemini-4-neon.md) in Antigravity |
| Access | Pro — brief, stack and variables are public; [full prompt with VibeFather Pro](https://vibefather.ai/templates/restaurant-pos-interface?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/restaurant-pos-interface?case=2c0c6aca-4a42-45ed-9a8e-cfc3c8a1f836&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/restaurant-pos-interface/2c0c6aca-4a42-45ed-9a8e-cfc3c8a1f836/shot_desktop.e241fc57b5.webp" width="100%" alt="Restaurant POS Interface — Sora Izakaya — Counter &amp; Bar POS, built by MiniMax M4 in MiniMax Code"></a><br>
<b>Sora Izakaya — Counter &amp; Bar POS</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/minimax.svg" width="12" height="12" alt="">&nbsp;MiniMax M4 in MiniMax Code · <a href="https://vibefather.ai/templates/restaurant-pos-interface?case=2c0c6aca-4a42-45ed-9a8e-cfc3c8a1f836&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/restaurant-pos-interface?case=9d09e32f-caac-454b-ab29-da8d52cb169d&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/restaurant-pos-interface/9d09e32f-caac-454b-ab29-da8d52cb169d/shot_desktop.705a375181.webp" width="100%" alt="Restaurant POS Interface — Bistro Ember — Floor &amp; KDS Terminal, built by Gemini 4 Neon in Antigravity"></a><br>
<b>Bistro Ember — Floor &amp; KDS Terminal</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/gemini.svg" width="12" height="12" alt="">&nbsp;Gemini 4 Neon in Antigravity · <a href="https://vibefather.ai/templates/restaurant-pos-interface?case=9d09e32f-caac-454b-ab29-da8d52cb169d&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Restaurant name | Bistro Ember |
| `[SERVICE_SHIFT]` | Active service shift | Dinner Service · Main Floor |
| `[SERVER_NAME]` | Logged-in server | Maya R. |
| `[TAX_RATE_LABEL]` | Local sales tax rate | 8.875% |
| `[CURRENCY_SYMBOL]` | Currency symbol | $ |

## How to use it

1. Get the full prompt on the [template page](https://vibefather.ai/templates/restaurant-pos-interface?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) (VibeFather Pro), or read the public part in [prompt.md](prompt.md).
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A wood-fired bistro: set BRAND to your restaurant, rename the three floor areas to your rooms, and rewrite the menu categories around starters, mains and drinks.
- A cocktail bar: set SERVICE_SHIFT to Bar Service, keep the Counter Bar tables, and use the Modifier Sheet allergy notes for spirit and mixer substitutions.
- A hospitality SaaS team: keep the floor map and KDS flow, replace the sample menu with your product's demo data, and set CURRENCY_SYMBOL and TAX_RATE_LABEL for your market.
- A multi-server independent restaurant: set SERVER_NAME per staff member, adjust the tip percentages to your local norm, and split checks across 2 to 6 guests at settlement.

## FAQ

### Can I use the Restaurant POS Interface template for a real restaurant or for a client?
The Restaurant POS Interface template is a Pro template, so commercial and client use is covered by Pro. The public page shows the brief, stack and variables, and Pro members get the full prompt and the source code of the demos. The demos run entirely in the browser with localStorage, so you would connect your own payment and kitchen systems before using it in live service.

### How does the floor map and kitchen ticket flow work in the Restaurant POS Interface?
The Restaurant POS Interface opens on a split-pane workspace with a floor map of 12 tables across Main Dining, Counter Bar and Courtyard Patio. Tables show Open, Seated, Firing and Check Dropped states. Tapping a menu item adds it to the active check or opens a Modifier Sheet for temperature, course and allergy notes. Fire to Kitchen sends numbered tickets to the KDS rail, where cooks bump dishes from Preparing to Ready and the table status updates.

### How do I change the restaurant name, server and tax rate in the Restaurant POS Interface?
Set BRAND to your restaurant name, SERVER_NAME to the logged-in staff member and SERVICE_SHIFT to the active shift shown in the top terminal bar. TAX_RATE_LABEL controls the sales tax applied to check subtotals, and CURRENCY_SYMBOL sets the prefix on menu tiles and checks. The prompt asks you to rewrite every headline, label and paragraph for your values and keep the copy in one content file.

### Does the Restaurant POS Interface handle split checks and tips?
The Restaurant POS Interface splits a check evenly across 2 to 6 guests at settlement. Servers can adjust suggested tip percentages, capture a simulated card or cash payment, and open a printable itemized receipt. Shift revenue totals update as checks are settled. All of this state is stored in localStorage with no backend, so the math is real but the payment capture is simulated.

### Which AI coding agents can build the Restaurant POS Interface from the prompt?
The two live demos of the Restaurant POS Interface were built by Gemini 4 Neon in Antigravity and by MiniMax M4 in MiniMax Code. The published prompt is written for an AI coding agent that can run a Vite and React project, so agents such as Claude Code, Codex, Cursor, Windsurf, Gemini CLI and GitHub Copilot can work from it. The comparison pages on VibeFather show how the same prompt came out across models.

### How do I build a restaurant POS interface website template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add restaurant-pos-interface, replace [BRAND], [SERVICE_SHIFT], [SERVER_NAME] and [TAX_RATE_LABEL] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the Restaurant POS Interface website template demo?
The Sora Izakaya — Counter & Bar POS case was built by MiniMax M4 in MiniMax Code; the Bistro Ember — Floor & KDS Terminal case was built by Gemini 4 Neon in Antigravity. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the Restaurant POS Interface website template use?
Restaurant POS Interface is a single-page website template tailored for bookings & reservations and selling online, built with Tailwind CSS and React and micro-interactions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the Restaurant POS Interface website template free to use?
Restaurant POS Interface is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the Restaurant POS Interface website template work on mobile?
Yes. Every Restaurant POS Interface build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) · [Restaurant POS Interface on VibeFather](https://vibefather.ai/templates/restaurant-pos-interface?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
