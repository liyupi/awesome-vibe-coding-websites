# Coffee Shop Website

> Warm three-page cafe site with a filterable menu, illustrated map and client-side order-ahead pickup.

<a href="https://vibefather.ai/templates/coffee-shop-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/coffee-shop-website/ea87a570-73fd-4297-9e56-5e84a89fae7e/webp.58a7b1e6bb.webp" width="100%" alt="Coffee Shop Website — Cafe Website with Menu Filters and Pickup built by DeepSeek V4.1 Flash and GLM-5.3"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/coffee-shop-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

A three-page website for an independent coffee shop: a home page with signature drinks and the roasting story, a menu page with dietary filters and three cup sizes, and a visit page with opening hours, an illustrated neighborhood map and an order-ahead pickup form. The default content follows an invented corner cafe in Portland that roasts its own beans, but the structure suits any small cafe, espresso bar or bakery counter: change the brand, city, street, bean origin and founding year and every section still reads true. The home page opens on a full-bleed photograph of the room in morning light, moves through three large alternating drink cards, the bean story told with real numbers, a four-photo strip, three customer quotes and a dark order-ahead band. The menu page lists every drink with 8, 12 and 16 oz prices, dietary badges and filter chips for dairy-free, gluten-free and decaf, plus pastries and retail beans. The visit page has an hours table with a live open-now indicator, transit, bike and parking notes, a hand-drawn SVG map of the block, a three-step pickup builder that ends in a printed-ticket-style confirmation stored in the browser, and a plain-spoken FAQ. The palette is cream and latte with espresso-brown text and a single terracotta accent; Fraunces sets the headlines and Nunito Sans the body, both self-hosted. Nothing is submitted anywhere: the pickup order, milk choices and time slot all live in the browser, so the site works as static files. To adapt it, swap the variables and rewrite the copy in one content file; the menu, map labels and order builder all read from it.

| | |
|---|---|
| Category | [Restaurants, Hotels & Travel](../../README.md#restaurants-hotels--travel) |
| Site type | [Restaurant](../../types/restaurant.md) |
| Style | [Editorial](../../styles/editorial.md), [Hand-drawn](../../styles/hand-drawn.md) |
| Effects | Scroll Animation, Micro-interactions |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + motion + lucide-react |
| Pages | 3 |
| Built with | <img src="https://vibefather.ai/icons/tools/deepseek.svg" width="13" height="13" alt=""> [DeepSeek V4.1 Flash](../../models/deepseek-v4-1-flash.md) in DeepSeek Harness, <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/zcode.svg"><img src="https://vibefather.ai/icons/tools/zcode.svg" width="13" height="13" alt=""></picture> [GLM-5.3](../../models/glm-5-3.md) in ZCode |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/coffee-shop-website?case=ea87a570-73fd-4297-9e56-5e84a89fae7e&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/coffee-shop-website/ea87a570-73fd-4297-9e56-5e84a89fae7e/shot_desktop.52d3aae889.webp" width="100%" alt="Coffee Shop Website — Espresso bar in Austin, built by DeepSeek V4.1 Flash in DeepSeek Harness"></a><br>
<b>Espresso bar in Austin</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/deepseek.svg" width="12" height="12" alt="">&nbsp;DeepSeek V4.1 Flash in DeepSeek Harness · <a href="https://vibefather.ai/templates/coffee-shop-website?case=ea87a570-73fd-4297-9e56-5e84a89fae7e&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/coffee-shop-website?case=1af58d10-b5fe-4f81-bcc3-f9665827c346&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/coffee-shop-website/1af58d10-b5fe-4f81-bcc3-f9665827c346/shot_desktop.6d9708d173.webp" width="100%" alt="Coffee Shop Website — Corner cafe in Portland, built by GLM-5.3 in ZCode"></a><br>
<b>Corner cafe in Portland</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/zcode.svg"><img src="https://vibefather.ai/icons/tools/zcode.svg" width="12" height="12" alt=""></picture>&nbsp;GLM-5.3 in ZCode · <a href="https://vibefather.ai/templates/coffee-shop-website?case=1af58d10-b5fe-4f81-bcc3-f9665827c346&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Cafe name | Marigold Coffee House |
| `[CITY]` | City | Portland, Oregon |
| `[STREET]` | Street | Alder Row |
| `[BEAN_ORIGIN]` | Bean origin | Huila, Colombia |
| `[FOUNDED]` | Year opened | 2016 |

## How to use it

1. Copy [prompt.md](prompt.md), or run `npx vibefather add coffee-shop-website` in your project.
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- An espresso bar in a walkable downtown: set BRAND, STREET and CITY, replace the signature drink cards with your espresso and pour-over lineup, and keep the order-ahead builder for morning commuters.
- A neighborhood bakery counter: keep the menu page and dietary filters, swap the retail beans for bread and pastry boxes, and rewrite the bean story as your baking schedule.
- A small roastery with a tasting room: set BEAN_ORIGIN and FOUNDED to your current lot and opening year, and use the retail section to list whole-bean bags with your roast days.
- A remote-worker cafe: adjust the hours table to your weekday schedule and rewrite the FAQ to cover outlets, wifi and long-stay seating so regulars know what to expect.

## FAQ

### Is there a free coffee shop website template I can build with AI?
Yes. The Coffee Shop Website template on VibeFather is free, and its prompt and DESIGN.md are free for personal, non-commercial use under CC BY-NC 4.0. It builds a three-page cafe site with a filterable menu, an illustrated block map and an order-ahead pickup builder. Commercial or client work needs Pro, which also includes the source code of the demos.

### How do I add an order-ahead pickup form to a coffee shop site built with AI?
The Coffee Shop Website template already ships one. The visit page has a three-step pickup builder where a customer picks a drink, size, milk, extras and a time slot, then gets a printed-ticket-style confirmation stored in the browser. Nothing is sent anywhere, so the site runs as static files; to receive real orders you would connect the confirmation to your own ordering or email service.

### Can I change the cafe name, street and bean origin in the Coffee Shop Website template?
Yes. The Coffee Shop Website template reads from five variables: CITY, BRAND, STREET, FOUNDED and BEAN_ORIGIN. Changing them updates the wordmark, page titles, address, the SVG block map labels, the house blend name and the roasting story. The default content follows an invented corner cafe in Portland, and the menu, map and pickup builder all read from the same content file.

### What does the Coffee Shop Website menu page include?
The menu page lists every drink with 8, 12 and 16 oz prices, dietary badges and filter chips for dairy-free, gluten-free and decaf, plus a pastries section and retail bean bags. Category tabs separate the drinks, and each row has an order option that preselects that drink in the pickup builder on the visit page.

### Does the Coffee Shop Website show whether the cafe is open right now?
Yes. The visit page has an hours table with a live open-now indicator that reads your hours and the visitor's clock in the browser. The same page adds transit, bike and parking notes, a hand-drawn map of the block, the pickup builder and a plain-spoken FAQ. Update the hours in the content file and the indicator follows.

### How do I build a coffee shop website template with AI?
Copy the prompt from this page or run npx vibefather add coffee-shop-website, replace [BRAND], [CITY], [STREET] and [BEAN_ORIGIN] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the Coffee Shop Website template demo?
The Espresso bar in Austin case was built by DeepSeek V4.1 Flash in DeepSeek Harness; the Corner cafe in Portland case was built by GLM-5.3 in ZCode. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the Coffee Shop Website template use?
Coffee Shop Website is a 3-page website template tailored for lead generation and bookings & reservations, built with React, Tailwind CSS and Motion and scroll animation and micro-interactions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the Coffee Shop Website template for a client or a business?
The Coffee Shop Website template prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the Coffee Shop Website template work on mobile?
Yes. Every Coffee Shop Website build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More Restaurants, Hotels & Travel](../../README.md#restaurants-hotels--travel) · [Coffee Shop Website on VibeFather](https://vibefather.ai/templates/coffee-shop-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
