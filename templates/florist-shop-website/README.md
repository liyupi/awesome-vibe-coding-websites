# Florist Shop Website

> Florist shop with a bouquet catalogue, size and vase options, delivery date picker, gift message and a client-side cart.

<a href="https://vibefather.ai/templates/florist-shop-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/florist-shop-website/84118317-eafd-457e-8748-a6a30085afd9/webp.d3949a6579.webp" width="100%" alt="Florist Shop Website — Florist Shop with Delivery built by DeepSeek V4.1 Flash and GLM-5.3"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/florist-shop-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

A single-page flower shop: a hero with the shop's promise beside a bucket-of-stems photograph and a live same-day cutoff clock (order before 2pm); a bouquet catalogue of eight arrangements with seasonal notes, three sizes (posey, bouquet, abundant) whose prices update live, and a vase toggle; a delivery date picker for the next seven days with Sundays closed and a same-day chip that disappears after the cutoff; a gift message field whose drawn notecard preview updates as you type; a slide-over cart drawer with size-and-vase line variants, quantity steppers and the chosen date per line; a subscriptions strip, three reviews, and flower care in three lines. The checkout is an honest client-side confirmation — nothing is charged, and the page says so. The default content follows an invented corner florist, but the structure suits any flower or gift shop: change the shop name, city, cutoff hour and price base and every bouquet, note and date still reads true. The look is garden-fresh editorial: soft blush and cream, deep green ink, one poppy accent, Lora headlines over Albert Sans, with ribbon and ticket details drawn in SVG and loose botanical spacing. Photography is one consistent generated set: buckets, stems, wrapped bouquets and shop corners, no people. To adapt it, swap the variables and rewrite the copy in one content file.

| | |
|---|---|
| Category | [E-commerce & Product Pages](../../README.md#e-commerce--product-pages) |
| Site type | [E-commerce](../../types/ecommerce.md) |
| Style | [Editorial](../../styles/editorial.md), [Playful](../../styles/playful.md) |
| Effects | Micro-interactions, Scroll Animation |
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

- A neighborhood corner florist: set SHOP and CITY to your shop, CUTOFF to your real same-day hour and BASE_PRICE to your signature bouquet, then rewrite the eight seasonal notes.
- A wedding or event florist: keep the catalogue as sample arrangements, reword the delivery date picker as your event date, and replace reviews with wedding and venue quotes.
- A gift and plant shop: swap the bouquet catalogue for plants and hampers, keep the size and vase options as pot sizes, and rewrite the care block for plant care.
- A studio florist selling subscriptions: rewrite the subscriptions strip as weekly, fortnightly and monthly stems, link it to your mailing list, and keep the cart for one-off bouquets.

## FAQ

### What does the Florist Shop Website template include for selling bouquets?
The Florist Shop Website template is one page with a hero and a live same-day cutoff clock, a catalogue of eight bouquets with seasonal notes, three sizes (posey, bouquet, abundant) priced live, a vase toggle, a seven-day delivery date picker with Sundays closed, a gift message field with a notecard preview, a slide-over cart with per-line size, vase and date, a subscriptions strip, three reviews and a flower care block.

### Is the Florist Shop Website template free to use?
The Florist Shop Website template is free. Its prompt and the DESIGN.md are free for personal, non-commercial use under CC BY-NC 4.0. Commercial or client work needs Pro, which also gives you the full prompt and the source code of the demos. The live demos are built from the published prompt by GLM-5.3 in ZCode and DeepSeek V4.1 Flash in DeepSeek Harness.

### How do I change the shop name, city, cutoff hour and prices?
Set SHOP, CITY, CUTOFF and BASE_PRICE in the Florist Shop Website template's content file, then rewrite the copy for your own values. SHOP drives the wordmark, page title, footer, email address and storage keys, CITY appears in the hero, delivery copy, reviews and footer, CUTOFF drives the countdown and the same-day chip, and BASE_PRICE sets the standard bouquet size, with posey at 0.75 and abundant at 1.45 of it.

### Does the checkout on the Florist Shop Website template take real payments?
No. The Florist Shop Website template's checkout is an honest client-side confirmation that says nothing is charged, and no data is submitted anywhere. To take money you would connect your own payment provider or replace the confirmation with a link to your ordering system, then reword the cart and checkout copy so customers know how payment works before they fill the cart.

### Can I add a wine club style subscription or gift message to a flower shop site built with AI?
The Florist Shop Website template already covers the gift side: every cart line carries its own message, editable in the drawer, and the notecard preview updates as you type. A subscriptions strip is included as a section, so for recurring flower deliveries you rewrite that strip with your plans and link it to your own signup, since the template submits nothing itself.

### How do I build a florist shop website template with AI?
Copy the prompt from this page or run npx vibefather add florist-shop-website, replace [SHOP], [CITY], [CUTOFF] and [BASE_PRICE] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the Florist Shop Website template demo?
The Studio florist in Brooklyn case was built by DeepSeek V4.1 Flash in DeepSeek Harness; the Neighborhood corner florist case was built by GLM-5.3 in ZCode. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the Florist Shop Website template use?
Florist Shop Website is a single-page website template tailored for selling online, built with React, Tailwind CSS and Motion and micro-interactions and scroll animation. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the Florist Shop Website template for a client or a business?
The Florist Shop Website template prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the Florist Shop Website template work on mobile?
Yes. Every Florist Shop Website build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More E-commerce & Product Pages](../../README.md#e-commerce--product-pages) · [Florist Shop Website on VibeFather](https://vibefather.ai/templates/florist-shop-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
