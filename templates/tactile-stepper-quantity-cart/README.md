# Tactile Stepper Quantity Cart

> Warm stone-paper checkout cart card with rolling vertical odometer stepper, size pills, CRAFT20 promo code, and click audio.

<a href="https://vibefather.ai/templates/tactile-stepper-quantity-cart?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/tactile-stepper-quantity-cart/6261c862-26af-4847-b96f-3cc8ed6b7edf/webp.3af5a816e8.webp" width="100%" alt="Tactile Stepper Quantity Cart — Warm Tactile Odometer Quantity Cart Card built by Claude Opus 5.6"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/tactile-stepper-quantity-cart?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Tactile Stepper Quantity Cart is a physical-craft e-commerce mini item and checkout summary component set on a pure warm stone paper studio canvas. Designed without outer storefront navigation, hero banners, sidebars, or footers, the centered warm alabaster card pairs editorial calm with deeply satisfying micro-interactions. A bespoke custom-drawn architectural stoneware vessel vector object badge sits beside the item headline, subtly scaling its proportions and glaze highlight as you toggle between clickable Small, Studio, and Grand size-finish pills. At the heart of the row sits a tactile circular stepper flanking a real vertical rolling odometer quantity counter—initialized at two units—where every increment or decrement slides individual digit reels smoothly up or down with damped spring motion and crisp synthesized mechanical click audio. Directly below sits a collapsible inline promo code pill that expands smoothly into an input field with a quick-fill chip for CRAFT20; applying the code cleanly reveals a sage-emerald minus-twenty-percent savings tag, animates the discount breakdown, and rolls the live subtotal and checkout total without layout shift. Built in React, TypeScript, and Tailwind CSS with self-hosted Newsreader, Inter, and JetBrains Mono fonts and zero external network requests, it tucks audio mute, cart reset controls, and a copyable shadcn and Tailwind React TypeScript snippet inside a collapsed bottom-right floating pill tagged with data-vf-stage-chrome.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) |
| Site type | [E-commerce](../../types/ecommerce.md), [Mobile App](../../types/mobile-app.md) |
| Style | [Tactile](../../styles/tactile.md), [Warm](../../styles/warm.md), [Minimal](../../styles/minimal.md) |
| Effects | Micro-interactions, Tactile Sound |
| Stack | Vite 6 + React 19 + TypeScript + Tailwind CSS 4 + lucide-react + @tailwindcss/vite |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Claude Code |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/tactile-stepper-quantity-cart?case=6261c862-26af-4847-b96f-3cc8ed6b7edf&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/tactile-stepper-quantity-cart/6261c862-26af-4847-b96f-3cc8ed6b7edf/shot_desktop.fce719521f.webp" width="100%" alt="Tactile Stepper Quantity Cart — Stoneware carafe order, built by Claude Opus 5.6 in Claude Code"></a><br>
<b>Stoneware carafe order</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Claude Code · <a href="https://vibefather.ai/templates/tactile-stepper-quantity-cart?case=6261c862-26af-4847-b96f-3cc8ed6b7edf&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Fictional Craft Atelier Brand | Loom & Kiln |
| `[PRODUCT_NAME]` | Studio Object Title | Fluted Stoneware Carafe |
| `[FINISH_SUBTITLE]` | Default Craft Material Note | Hand-Cast Matte Stoneware |
| `[PROMO_CODE]` | Active 20% Off Promo Code | CRAFT20 |
| `[CURRENCY_SYMBOL]` | Price Currency Prefix | $ |

## How to use it

1. Copy [prompt.md](prompt.md), or run `npx vibefather add tactile-stepper-quantity-cart` in your project.
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A ceramics studio selling one hero vessel: set the brand and product name to your piece, rewrite the Small, Studio and Grand pills as your sizes and glazes, and keep your own promo code.
- A design-led homeware shop testing a new launch: swap the carafe for your object, adjust the three unit prices, and point the Confirm Order button at your reservation or waitlist flow.
- A mobile-first mini-cart for an existing store: reuse the standalone card snippet, map its quantity, subtotal and total to your cart state, and keep the stone paper canvas behind it.
- A craft goods maker running a seasonal offer: change the promo code and discount, rewrite the finish captions for your materials, and set the currency symbol to your market.

## FAQ

### Is the Tactile Stepper Quantity Cart template free to use?
The Tactile Stepper Quantity Cart prompt and its DESIGN.md are free for personal, non-commercial use under CC BY-NC 4.0. Commercial or client work needs Pro, and Pro members also get the full prompt plus the source code of the live demo. The demo itself is a single page built with Claude Opus 5.6 in Claude Code, and you can install it with npx vibefather add tactile-stepper-quantity-cart.

### How do I change the CRAFT20 promo code or the discount percentage?
Set the promo code string in the template's content file, where it is listed as the active 20% off code and defaults to CRAFT20. The same file holds the brand, product name, finish subtitle and currency symbol, so swapping them updates the resting promo pill, the input placeholder, the applied savings tag and the discount line together. The minus-twenty-percent rate is written into the checkout card logic, so change it there if you want a different discount.

### What does the rolling odometer quantity stepper actually do?
The Tactile Stepper Quantity Cart centers a circular minus and plus stepper around a vertical rolling odometer that starts at two units and runs from one to ninety-nine. Each press slides the digit reels up or down with damped spring motion and plays a synthesized mechanical click through the Web Audio API, gated on your first interaction. The same rolling digits drive the live subtotal and total, and the motion falls back to instant digits under reduced-motion settings.

### Can I drop this quantity cart into my own React store instead of using the whole page?
Yes. The Tactile Stepper Quantity Cart keeps the checkout card separate from the floating corner controls, and a code drawer in the bottom-right capsule offers a copy-ready React and Tailwind CSS snippet of the card. That makes it a practical starting point for a mini-cart or order summary inside an existing storefront, while the demo page itself is only the warm stone paper studio stage with no navigation or footer.

### Where do the click sounds come from, and can visitors mute them?
The Tactile Stepper Quantity Cart synthesizes every sound in the browser with the Web Audio API, so there are no audio files and no external network requests. Stepper presses get a short mechanical detent click, size pills a soft ceramic tap, the promo tray a paper-unfold tick, and applying the code or confirming an order a two-note chime. A mute toggle sits in the collapsed bottom-right capsule, and audio only starts after a visitor interacts.

### How do I build a tactile stepper quantity cart website template with AI?
Copy the prompt from this page or run npx vibefather add tactile-stepper-quantity-cart, replace [BRAND], [PRODUCT_NAME], [FINISH_SUBTITLE] and [PROMO_CODE] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the Tactile Stepper Quantity Cart website template demo?
The Stoneware carafe order case was built by Claude Opus 5.6 in Claude Code. Each build used the published prompt with nothing added.

### What tech stack and pages does the Tactile Stepper Quantity Cart website template use?
Tactile Stepper Quantity Cart is a single-page website template tailored for selling online and product launches, built with React and Tailwind CSS and micro-interactions and tactile sound. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the Tactile Stepper Quantity Cart website template for a client or a business?
The Tactile Stepper Quantity Cart website template prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the Tactile Stepper Quantity Cart website template work on mobile?
Yes. Every Tactile Stepper Quantity Cart build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) · [Tactile Stepper Quantity Cart on VibeFather](https://vibefather.ai/templates/tactile-stepper-quantity-cart?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
