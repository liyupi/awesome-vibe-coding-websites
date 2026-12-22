# Plant Shop Website

> Sunlit plant shop with light and pet-safe filters, care cards, pot pairing and a finder quiz.

<a href="https://vibefather.ai/templates/plant-shop-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/plant-shop-website/b55e9698-c6e4-453a-a78a-4659c38f51d8/webp.822b323067.webp" width="100%" alt="Plant Shop Website — Plant Shop with Finder Quiz built by DeepSeek V4.1 Flash and GLM-5.3"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/plant-shop-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

This template builds a lush, sunlit storefront for a neighborhood plant shop: a warm cream ground, deep botanical green, a terracotta accent, and rounded friendly type over photographs that feel like a bright afternoon beside a window. The hero is a large sunlit monstera portrait next to the shop name, promising exactly what the catalog delivers. It suits plant shops, garden studios, bonsai growers, herb sellers and any small shop whose products are living things. The plant grid filters visibly by light need, care level and pet safety — the filter pet owners actually want — re-flowing with a gentle layout animation. A three-question finder quiz (light, pets, attention) ends in one recommended plant with a short why line that links straight to its product page. Product pages are query-routed and open on the first plant when no query is given: a care card with light, water and humidity, pot-pairing suggestions with prices, and a wishlist saved to the browser with an honest note. Care-guide cards and a quiet hand-delivery note signed by the owner close the page. Everything runs client-side on React, Tailwind and Motion, with fonts self-hosted through Fontsource and every photograph bundled with the build. Four variables — brand, city, delivery radius and the signer of the shop note — rewrite all copy from one content file. Motion stays gentle and slows further on mobile, and prefers-reduced-motion gets a fully static page. Six photographs from one imaginary shoot ship with the template: same window light, same cream walls, same terracotta pots, no people, no plant tags.

| | |
|---|---|
| Category | [E-commerce & Product Pages](../../README.md#e-commerce--product-pages) |
| Site type | [E-commerce](../../types/ecommerce.md) |
| Style | [Playful](../../styles/playful.md), [Minimal](../../styles/minimal.md) |
| Effects | Micro-interactions |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + motion + lucide-react |
| Pages | 2 |
| Built with | <img src="https://vibefather.ai/icons/tools/deepseek.svg" width="13" height="13" alt=""> [DeepSeek V4.1 Flash](../../models/deepseek-v4-1-flash.md) in DeepSeek Harness, <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/zcode.svg"><img src="https://vibefather.ai/icons/tools/zcode.svg" width="13" height="13" alt=""></picture> [GLM-5.3](../../models/glm-5-3.md) in ZCode |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/plant-shop-website?case=b55e9698-c6e4-453a-a78a-4659c38f51d8&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/plant-shop-website/b55e9698-c6e4-453a-a78a-4659c38f51d8/shot_desktop.2e6f9b1125.webp" width="100%" alt="Plant Shop Website — Candle studio shop, built by DeepSeek V4.1 Flash in DeepSeek Harness"></a><br>
<b>Candle studio shop</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/deepseek.svg" width="12" height="12" alt="">&nbsp;DeepSeek V4.1 Flash in DeepSeek Harness · <a href="https://vibefather.ai/templates/plant-shop-website?case=b55e9698-c6e4-453a-a78a-4659c38f51d8&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/plant-shop-website?case=32397485-a5c0-4540-9542-a7e3642079a7&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/plant-shop-website/32397485-a5c0-4540-9542-a7e3642079a7/shot_desktop.8db53af23f.webp" width="100%" alt="Plant Shop Website — Sunny corner plant shop, built by GLM-5.3 in ZCode"></a><br>
<b>Sunny corner plant shop</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/zcode.svg"><img src="https://vibefather.ai/icons/tools/zcode.svg" width="12" height="12" alt=""></picture>&nbsp;GLM-5.3 in ZCode · <a href="https://vibefather.ai/templates/plant-shop-website?case=32397485-a5c0-4540-9542-a7e3642079a7&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Shop name | Fern & Forth |
| `[CITY]` | City | Savannah, Georgia |
| `[DELIVERY_RADIUS]` | Delivery radius | 15 miles |
| `[SIGNER]` | Shop note signer | Maya Okonkwo |

## How to use it

1. Copy [prompt.md](prompt.md), or run `npx vibefather add plant-shop-website` in your project.
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A neighborhood flower shop: set BRAND to your shop, swap the six plants for seasonal bouquets and keep the pet-safe filter for households with cats.
- A bonsai grower: replace the plant entries with your trees, use the care card lines for pruning and watering schedules, and point pot pairing at your own pots.
- A herb seller at a farmers market: set CITY and DELIVERY_RADIUS to your route, and rewrite the care guides around kitchen windowsills and small apartments.
- A first-time plant parent building a personal wishlist site: keep the finder quiz, set SIGNER to your own name, and use the browser wishlist as a shopping shortlist.

## FAQ

### Is there a free plant nursery website template I can build with AI?
The Plant Shop Website template on VibeFather is free to use. Its published prompt and the DESIGN.md are free for personal, non-commercial use under CC BY-NC 4.0. You can run the prompt in Claude Code, Codex, Cursor, Windsurf, Gemini CLI or another coding agent and get a working plant shop site. Commercial or client work needs Pro, which also includes the demo source code.

### How does the pet-safe filter work on the plant shop website?
The plant grid filters by three things: light need, care level and pet safety. The pet-safe filter is a paw badge in the terracotta accent, and each plant in the content file carries a petSafe true or false value. When a visitor narrows the filters, the grid re-flows with a gentle Motion layout animation so the remaining plants glide into place instead of jumping.

### How do I change the shop name, city and delivery radius in the Plant Shop Website template?
Four variables rewrite all copy from one content file: BRAND, CITY, DELIVERY_RADIUS and SIGNER. Set BRAND to your shop name, CITY to where you trade, DELIVERY_RADIUS to how far you hand-deliver, and SIGNER to the owner who signs the delivery note. The defaults are Fern & Forth, Savannah, Georgia, 15 miles and Maya Okonkwo. Every headline, address and note updates from those values.

### What does the find-your-plant quiz recommend and how does it link to the product page?
The find-your-plant quiz asks three questions: how is the light, do pets share the room, and how much attention you can give. It ends with one recommended plant and a short why line. That result links straight to the plant's product page, which is query-routed and opens on the first plant when no query is given. The product page shows a care card, pot pairings with prices and a wishlist saved in the browser.

### Can I use the Plant Shop Website template for a flower shop or garden studio instead?
Yes. The Plant Shop Website template suits plant shops, garden studios, bonsai growers, herb sellers and flower shops, because the grid, quiz and care cards work for any living product. Set BRAND and CITY, then rewrite the plant entries in the content file with your own names, light needs, care levels, pet safety, prices and photographs. The layout, colors and gentle motion stay as designed.

### How do I build a plant shop website template with AI?
Copy the prompt from this page or run npx vibefather add plant-shop-website, replace [BRAND], [CITY], [DELIVERY_RADIUS] and [SIGNER] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the Plant Shop Website template demo?
The Candle studio shop case was built by DeepSeek V4.1 Flash in DeepSeek Harness; the Sunny corner plant shop case was built by GLM-5.3 in ZCode. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the Plant Shop Website template use?
Plant Shop Website is a 2-page website template tailored for selling online, built with React, Tailwind CSS and Motion and micro-interactions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the Plant Shop Website template for a client or a business?
The Plant Shop Website template prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the Plant Shop Website template work on mobile?
Yes. Every Plant Shop Website build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More E-commerce & Product Pages](../../README.md#e-commerce--product-pages) · [Plant Shop Website on VibeFather](https://vibefather.ai/templates/plant-shop-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
