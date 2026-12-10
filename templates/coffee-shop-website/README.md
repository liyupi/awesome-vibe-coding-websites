# Coffee Shop Website

> Warm three-page cafe site with a filterable menu, illustrated map and client-side order-ahead pickup.

<a href="https://vibefather.ai/templates/coffee-shop-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/coffee-shop-website/ea87a570-73fd-4297-9e56-5e84a89fae7e/webp.58a7b1e6bb.webp" width="100%" alt="Coffee Shop Website — Cafe Website with Menu Filters and Pickup built by DeepSeek V4.1 Flash and GLM-5.3"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/coffee-shop-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文译文](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md)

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

- A neighborhood espresso bar: set BRAND and STREET, trim the signature drinks to your espresso and milk drinks, and keep the order-ahead builder for the morning rush.
- A bakery counter with coffee: keep the visit page hours and block map, swap the menu rows for pastries and loaves, and rewrite the bean story around your bake schedule.
- A small roastery with a tasting room: set BEAN_ORIGIN to your current lot, use the retail beans section for your bags, and link the pickup form to your Saturday cupping.
- A mobile coffee cart: set CITY and STREET to your usual pitch, replace the fixed hours with your weekly stops, and simplify the map labels to the streets you park on.

## FAQ

### Is there a free coffee shop website template I can build with AI?
The Coffee Shop Website template on VibeFather is free. Its prompt and DESIGN.md are free for personal, non-commercial use under CC BY-NC 4.0, so you can build your own cafe site with an AI coding agent at no cost. Commercial or client work needs Pro, which also includes the demo source code.

### What does the order-ahead pickup form actually do with my order?
Nothing leaves the browser. The Coffee Shop Website template's pickup builder stores your drink, size, milk, extras, decaf choice, time slot and name in the browser and shows a printed-ticket-style confirmation. No order is sent anywhere, and the site works as static files. To take real orders you would connect the form to your own ordering system.

### How do I change the menu prices and dietary filters for my own cafe?
Every drink, pastry, bag, price and dietary badge in the Coffee Shop Website template lives in one content file. Edit the 8, 12 and 16 oz prices, the filter chips for dairy-free, gluten-free and decaf, and the pastries and retail beans there. The menu, the map labels and the order builder all read from that same file, so they stay in sync.

### Can I use this coffee shop template for an espresso bar or bakery instead of a cafe?
Yes. The Coffee Shop Website template suits any small cafe, espresso bar or bakery counter. Set BRAND, CITY, STREET, FOUNDED and BEAN_ORIGIN, then rewrite the drink cards, the bean story and the menu to match what you sell. The three-page structure, hours table, block map and pickup builder stay the same. An espresso bar in Austin is one of the live demos.

### How do I make the open-now indicator and opening hours show my real schedule?
The Coffee Shop Website template reads the hours table in its content file against the visitor's clock, so the open-now indicator on the visit page follows whatever hours you enter. Set each day's opening and closing times there, and the same table feeds the hours card and the pickup time slots.

### How do I build a coffee shop website template with AI?
Copy the prompt from this page or run npx vibefather add coffee-shop-website, replace [BRAND], [CITY], [STREET] and [BEAN_ORIGIN] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the Coffee Shop Website template demo?
The Espresso bar in Austin case was built by DeepSeek V4.1 Flash in DeepSeek Harness; the Corner cafe in Portland case was built by GLM-5.3 in ZCode. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the Coffee Shop Website template use?
Coffee Shop Website is a 3-page website template tailored for bookings & reservations and lead generation, built with Tailwind CSS, React and Motion and scroll animation and micro-interactions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the Coffee Shop Website template for a client or a business?
The Coffee Shop Website template prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the Coffee Shop Website template work on mobile?
Yes. Every Coffee Shop Website build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More Restaurants, Hotels & Travel](../../README.md#restaurants-hotels--travel) · [Coffee Shop Website on VibeFather](https://vibefather.ai/templates/coffee-shop-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
