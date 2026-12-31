# Specialty Coffee Order Mini-App <sup>PRO</sup>

> Warm-paper coffee ordering mini-app with customizer, tasting radar, brew queue, QR pass & loyalty.

<a href="https://vibefather.ai/templates/specialty-coffee-order-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/specialty-coffee-order-mini-app/197e3266-a7d4-450f-af53-606b0c92fb8f/webp.1d27d2ac83.webp" width="100%" alt="Specialty Coffee Order Mini-App — Warm Paper Specialty Coffee Order Mini-App built by Claude Opus 5.6 and GPT-6.3 Astra"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/specialty-coffee-order-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Specialty Coffee Order Mini-App is a mobile-first pour-over and espresso bar ordering web app crafted with warm uncoated paper surfaces, roasted terracotta and botanical sage accents, and tactile spring micro-interactions. Built for independent coffee roasters, micro-cafes, and hospitality teams, it runs across phones, tablets, and desktops as a full-bleed responsive app without any artificial device bezel. On narrow viewports it presents a native-feeling bottom tab bar, floating cart ribbon, and bottom-sheet drawers; on wider screens it opens into an adaptive left navigation rail, spacious editorial menu canvas, and persistent order-ticket sidebar. Customers can filter single-origin pour-overs, espresso drinks, iced signatures, and bakery items by processing method, then open the deep drink customizer to select microlot beans, roast profile, brew strength or espresso shots, temperature and ice level, plant or pasture milk, and sweetness while watching a live five-axis SVG tasting-note radar morph in real time. Orders persist in localStorage and immediately flow into an interactive four-stage brew queue tracker with barista progress controls, a tiered star-loyalty card with redeemable drink vouchers, a scannable SVG QR pickup pass, and an interactive neighborhood roastery bar selector with live wait-time indicators. All branding, store locations, microlot origins, recipes, and prices live in a single src/content.ts file so any roastery can adapt the entire app in minutes.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../categories/saas-ai-apps.md) |
| Site type | [Mobile App](../../types/mobile-app.md), [E-commerce](../../types/ecommerce.md) |
| Style | [Warm Paper](../../styles/warm-paper.md), [Minimal](../../styles/minimal.md), [Tactile](../../styles/tactile.md) |
| Effects | Micro-interactions, Page Transitions, Tactile Sound |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 4 |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Claude Code, <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="13" height="13" alt=""></picture> [GPT-6.3 Astra](../../models/gpt-6-3-astra.md) in Codex |
| Access | Pro — brief, stack and variables are public; [full prompt & source with VibeFather Pro](https://vibefather.ai/templates/specialty-coffee-order-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/specialty-coffee-order-mini-app?case=197e3266-a7d4-450f-af53-606b0c92fb8f&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/specialty-coffee-order-mini-app/197e3266-a7d4-450f-af53-606b0c92fb8f/shot_desktop.b15d26e128.webp" width="100%" alt="Specialty Coffee Order Mini-App — Pacific Slow-Brew Roastery, built by Claude Opus 5.6 in Claude Code"></a><br>
<b>Pacific Slow-Brew Roastery</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Claude Code · <a href="https://vibefather.ai/templates/specialty-coffee-order-mini-app?case=197e3266-a7d4-450f-af53-606b0c92fb8f&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/specialty-coffee-order-mini-app?case=5783ef5b-2e60-4cf9-91f0-9e6083680adc&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/specialty-coffee-order-mini-app/5783ef5b-2e60-4cf9-91f0-9e6083680adc/shot_desktop.e7261ff25c.webp" width="100%" alt="Specialty Coffee Order Mini-App — Pour-Over Espresso Bar, built by GPT-6.3 Astra in Codex"></a><br>
<b>Pour-Over Espresso Bar</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="12" height="12" alt=""></picture>&nbsp;GPT-6.3 Astra in Codex · <a href="https://vibefather.ai/templates/specialty-coffee-order-mini-app?case=5783ef5b-2e60-4cf9-91f0-9e6083680adc&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Roastery brand name | Koffie Roasters |
| `[CITY]` | Home city | Portland |
| `[SIGNATURE_LOT]` | Featured single-origin microlot | Yirgacheffe Kochere |
| `[LOYALTY_CLUB]` | Loyalty membership card name | Koffie Star Pass |
| `[CURRENCY]` | Currency symbol | $ |

## How to use it

1. Get the full prompt on the [template page](https://vibefather.ai/templates/specialty-coffee-order-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) (VibeFather Pro), or read the public part in [prompt.md](prompt.md).
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A single-location micro-cafe: set BRAND and CITY to your shop, trim the roastery bar selector to one address, and replace the sample pastries with your daily bake.
- A subscription roastery: keep the customizer and tasting radar, rename LOYALTY_CLUB to your subscription tier, and swap the brew queue for a roast-and-ship schedule.
- A coffee cart or market stall: set CITY to your market town, shorten the menu to pour-overs and espresso, and use the QR pickup pass for a text-it-in order flow.
- A boutique hotel lobby bar: set BRAND to the hotel, list the lobby cafe as the only pickup bar, and add breakfast items to the bakery section.

## FAQ

### Can I use the Specialty Coffee Order Mini-App for a real coffee shop or roastery?
Yes. The Specialty Coffee Order Mini-App is a Pro template, so commercial and client use is covered. You set the brand name, city, currency, loyalty club name and signature microlot, then replace the sample menu, microlot origins, recipes and prices in the single content file with your own. Orders persist in the browser only, so connect your own ordering or payment flow before taking live orders.

### How do I change the menu, prices and microlot beans in the Specialty Coffee Order Mini-App?
All editable content lives in one typed content file: brand strings, roastery bar locations, single-origin microlot beans, menu drinks, pastries, customizer modifiers, loyalty tiers, reward vouchers and the default pre-populated cart and queue orders. Edit the filter categories, tasting-note values and upcharges there and the menu, customizer radar and order tickets update without touching the layout or styling.

### Does the Specialty Coffee Order Mini-App include a loyalty program and a pickup QR pass?
Yes. The Specialty Coffee Order Mini-App ships a tiered star-loyalty membership card with redeemable drink vouchers and a scannable SVG QR pickup pass generated from the active order ticket code and member ID. Customers earn stars as orders move through the brew queue. The pass is drawn in the browser with no external service, so you can swap in your own code format if your point-of-sale expects one.

### How does the live brew queue tracker work in the Specialty Coffee Order Mini-App?
Placed orders flow into an interactive four-stage brew queue tracker with barista progress controls. Customers see where their drink sits in the queue, and the tracker advances through the stages as the barista moves it along. Cart items, active and completed orders, the selected pickup bar, loyalty stars, redeemed vouchers and the sound preference are stored in the browser, so a refresh keeps the state on that device.

### What should I check before launching the Specialty Coffee Order Mini-App for my roastery?
Before launch, replace the default brand, city, currency, loyalty club name and signature lot, and rewrite every headline and menu description for your roastery. Check the neighborhood bar selector and its wait-time copy against your real locations, confirm the tasting radar axes match your own flavor vocabulary, and test the customizer, cart ribbon and bottom-sheet drawers on a narrow phone screen. There is no backend, so orders stay local until you connect one.

### How do I build a specialty coffee order Mini-App template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add specialty-coffee-order-mini-app, replace [BRAND], [CITY], [SIGNATURE_LOT] and [LOYALTY_CLUB] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the Specialty Coffee Order Mini-App template demo?
The Pacific Slow-Brew Roastery case was built by Claude Opus 5.6 in Claude Code; the Pour-Over Espresso Bar case was built by GPT-6.3 Astra in Codex. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the Specialty Coffee Order Mini-App template use?
Specialty Coffee Order Mini-App is a 4-page website template tailored for selling online and bookings & reservations, built with React and Tailwind CSS and micro-interactions, page transitions and tactile sound. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the Specialty Coffee Order Mini-App template free to use?
Specialty Coffee Order Mini-App is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the Specialty Coffee Order Mini-App template work on mobile?
Yes. Every Specialty Coffee Order Mini-App build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All assets](../../README.md) · [More SaaS, AI & App Sites](../../categories/saas-ai-apps.md) · [Specialty Coffee Order Mini-App on VibeFather](https://vibefather.ai/templates/specialty-coffee-order-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
