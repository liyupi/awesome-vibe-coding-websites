# Florist Shop Website

> Florist shop with a bouquet catalogue, size and vase options, delivery date picker, gift message and a client-side cart.

<a href="https://vibefather.ai/templates/florist-shop-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/florist-shop-website/84118317-eafd-457e-8748-a6a30085afd9/webp.d3949a6579.webp" width="100%" alt="Florist Shop Website — Florist Shop with Delivery built by DeepSeek V4.1 Flash and GLM-5.3"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/florist-shop-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文译文](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md)

A single-page flower shop: a hero with the shop's promise beside a bucket-of-stems photograph and a live same-day cutoff clock (order before 2pm); a bouquet catalogue of eight arrangements with seasonal notes, three sizes (posey, bouquet, abundant) whose prices update live, and a vase toggle; a delivery date picker for the next seven days with Sundays closed and a same-day chip that disappears after the cutoff; a gift message field whose drawn notecard preview updates as you type; a slide-over cart drawer with size-and-vase line variants, quantity steppers and the chosen date per line; a subscriptions strip, three reviews, and flower care in three lines. The checkout is an honest client-side confirmation — nothing is charged, and the page says so. The default content follows an invented corner florist, but the structure suits any flower or gift shop: change the shop name, city, cutoff hour and price base and every bouquet, note and date still reads true. The look is garden-fresh editorial: soft blush and cream, deep green ink, one poppy accent, Lora headlines over Albert Sans, with ribbon and ticket details drawn in SVG and loose botanical spacing. Photography is one consistent generated set: buckets, stems, wrapped bouquets and shop corners, no people. To adapt it, swap the variables and rewrite the copy in one content file.

| | |
|---|---|
| Category | [E-commerce & Product Pages](../../README.md#e-commerce--product-pages) |
| Site type | [E-commerce](../../types/ecommerce.md) |
| Style | [Playful](../../styles/playful.md), [Editorial](../../styles/editorial.md) |
| Effects | Scroll Animation, Micro-interactions |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + motion + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/deepseek.svg" width="13" height="13" alt=""> [DeepSeek V4.1 Flash](../../models/deepseek-v4-1-flash.md) in DeepSeek Harness, <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/zcode.svg"><img src="https://vibefather.ai/icons/tools/zcode.svg" width="13" height="13" alt=""></picture> [GLM-5.3](../../models/glm-5-3.md) in ZCode |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/florist-shop-website?case=84118317-eafd-457e-8748-a6a30085afd9&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/florist-shop-website/84118317-eafd-457e-8748-a6a30085afd9/shot_desktop.239e67cd64.webp" width="100%" alt="Florist Shop Website — Studio florist in Brooklyn, built by DeepSeek V4.1 Flash in DeepSeek Harness"></a><br>
<b>Studio florist in Brooklyn</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/deepseek.svg" width="12" height="12" alt="">&nbsp;DeepSeek V4.1 Flash in DeepSeek Harness · <a href="https://vibefather.ai/templates/florist-shop-website?case=84118317-eafd-457e-8748-a6a30085afd9&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/florist-shop-website?case=9cbd696e-ca93-4710-b68d-7909f55c1db1&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/florist-shop-website/9cbd696e-ca93-4710-b68d-7909f55c1db1/shot_desktop.c562120f77.webp" width="100%" alt="Florist Shop Website — Neighborhood corner florist, built by GLM-5.3 in ZCode"></a><br>
<b>Neighborhood corner florist</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/zcode.svg"><img src="https://vibefather.ai/icons/tools/zcode.svg" width="12" height="12" alt=""></picture>&nbsp;GLM-5.3 in ZCode · <a href="https://vibefather.ai/templates/florist-shop-website?case=9cbd696e-ca93-4710-b68d-7909f55c1db1&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[SHOP]` | Shop name | Petals & Post |
| `[CITY]` | City | Portland, Maine |
| `[CUTOFF]` | Same-day cutoff | 2pm |
| `[BASE_PRICE]` | Bouquet base price | 42 |

## How to use it

1. Copy [prompt.md](prompt.md), or run `npx vibefather add florist-shop-website` in your project.
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A neighborhood flower stall: set SHOP and CITY to your corner, CUTOFF to your real order hour, and rewrite the eight bouquet names and seasonal notes around what is in your buckets this week.
- A wedding and event florist: keep the catalogue but replace the size picker copy with consultation tiers, and point the gift message field at a brief for the event date and venue.
- A plant and gift shop: swap the bouquet photography for pots and wrapped gifts, adjust BASE_PRICE, and reword the vase toggle as a pot or wrap option.
- A subscription-led florist: set the subscriptions strip to your weekly and fortnightly plans, and use the delivery date picker to let members choose their first delivery day.

## FAQ

### What does the Florist Shop Website template include for selling bouquets?
The Florist Shop Website template is a single page with a hero and a live same-day cutoff clock, a catalogue of eight arrangements, three sizes (posey, bouquet, abundant) whose prices update live, a vase toggle, a delivery date picker for the next seven days with Sundays closed, a gift message field with a drawn notecard preview, a slide-over cart drawer with per-line sizes, vases, quantities and dates, a subscriptions strip, three reviews and a three-line flower care block. Checkout is a client-side confirmation that states nothing is charged.

### How do I change the shop name, city and same-day cutoff in this florist template?
The Florist Shop Website template keeps every string and setting in one content file, and the brief exposes four variables: SHOP, CITY, CUTOFF and BASE_PRICE. Set SHOP to your shop name and CITY to where you deliver; the wordmark, page title, footer and email address follow. Set CUTOFF to an hour between noon and 4pm to drive the countdown banner and the same-day chip, and set BASE_PRICE to the bouquet-size price your other sizes derive from.

### Is there a free flower shop website template I can build with AI?
Yes. The Florist Shop Website template on VibeFather is free, and its prompt and DESIGN.md are free for personal, non-commercial use under CC BY-NC 4.0. You can hand the prompt to an AI coding agent such as Claude Code, Codex or Cursor and get the single-page shop running in the browser. Commercial or client work needs Pro, which also unlocks the full prompt and the demo source code.

### How does the delivery date picker and same-day cutoff work in the Florist Shop Website template?
The Florist Shop Website template reads the CUTOFF variable against the visitor's clock. Before the cutoff hour the date picker shows a same-day chip; after it, the chip disappears and the countdown banner reports the hours and minutes left, turning to the deeper poppy accent in the final hour. The picker offers the next seven days, marks Sundays closed, and stores the chosen date on each cart line.

### Can I take real payments with the Florist Shop Website template?
No. The Florist Shop Website template runs entirely in the browser with no backend and no external APIs, so its checkout is an honest client-side confirmation and the page says nothing is charged. To sell for real you would connect the cart to a payment provider or order form yourself; the drawer, line variants, quantities and delivery dates are already in place to hand off.

### How do I build a florist shop website template with AI?
Copy the prompt from this page or run npx vibefather add florist-shop-website, replace [SHOP], [CITY], [CUTOFF] and [BASE_PRICE] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the Florist Shop Website template demo?
The Studio florist in Brooklyn case was built by DeepSeek V4.1 Flash in DeepSeek Harness; the Neighborhood corner florist case was built by GLM-5.3 in ZCode. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the Florist Shop Website template use?
Florist Shop Website is a single-page website template tailored for selling online, built with Tailwind CSS, React and Motion and scroll animation and micro-interactions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the Florist Shop Website template for a client or a business?
The Florist Shop Website template prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the Florist Shop Website template work on mobile?
Yes. Every Florist Shop Website build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More E-commerce & Product Pages](../../README.md#e-commerce--product-pages) · [Florist Shop Website on VibeFather](https://vibefather.ai/templates/florist-shop-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
