# Perfume Product Page

> A blush-and-amber perfume page with an unfolding scent pyramid and mood photography.

<a href="https://vibefather.ai/templates/perfume-product-page?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/perfume-product-page/df3cbeab-f022-4a31-bfa6-d7675f7d9fd9/webp.75ac8b4f27.webp" width="100%" alt="Perfume Product Page — Perfume Page with Scent Pyramid built by DeepSeek V4.1 Flash and GLM-5.3"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/perfume-product-page?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

A single-page site for one perfume, built around softness. The first screen is a heavy glass bottle standing on draped blush silk, amber light refracting through the glass — a macro hero with the fragrance name in an airy serif beside it. Scrolling unfolds the scent: an editorial mood strip of silk, amber resin and iris, all graded in the same warm light; then the centerpiece — an animated scent pyramid drawn in SVG. Its three bands open layer by layer as you scroll, top, heart and base, each with its ingredient names and one line of poetry: pear skin and bergamot chiffon at the top, orris and saffron at the heart, amber resin and cashmere wood at the base. A how-to-wear note keeps the voice intimate, the buy section offers a size picker with a live-updating price and a discovery-set upsell card, and three quiet review lines close the page. The demo buy buttons show an inline note instead of a checkout — nothing is for sale. The palette is locked: blush grounds, one amber accent, an iris-mauve secondary, cocoa text; Cormorant Garamond over Josefin Sans with airy tracking; pill buttons, 18px radii, silk-soft gradients and hairline golds. Motion is slow and few — a gentle parallax on the bottle, 800ms reveals, the pyramid's unfolding — all with static fallbacks under prefers-reduced-motion. Every note, price and review is invented sample copy. Swap house, fragrance and prices in one content file; the second demo case turns the same page into a scented-candle product.

| | |
|---|---|
| Category | [Landing Pages & Product Launches](../../README.md#landing-pages--product-launches) |
| Site type | [Landing Page](../../types/landing-page.md) |
| Style | [Luxury](../../styles/luxury.md), [Aurora](../../styles/aurora.md), [Minimal](../../styles/minimal.md) |
| Effects | Scroll Animation, Micro-interactions, Parallax |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + motion + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/deepseek.svg" width="13" height="13" alt=""> [DeepSeek V4.1 Flash](../../models/deepseek-v4-1-flash.md) in DeepSeek Harness, <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/zcode.svg"><img src="https://vibefather.ai/icons/tools/zcode.svg" width="13" height="13" alt=""></picture> [GLM-5.3](../../models/glm-5-3.md) in ZCode |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/perfume-product-page?case=df3cbeab-f022-4a31-bfa6-d7675f7d9fd9&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/perfume-product-page/df3cbeab-f022-4a31-bfa6-d7675f7d9fd9/shot_desktop.a878a55c13.webp" width="100%" alt="Perfume Product Page — Scented candle product, built by DeepSeek V4.1 Flash in DeepSeek Harness"></a><br>
<b>Scented candle product</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/deepseek.svg" width="12" height="12" alt="">&nbsp;DeepSeek V4.1 Flash in DeepSeek Harness · <a href="https://vibefather.ai/templates/perfume-product-page?case=df3cbeab-f022-4a31-bfa6-d7675f7d9fd9&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/perfume-product-page?case=bd5b5e90-6c67-4d7e-ba72-8f877f664d7f&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/perfume-product-page/bd5b5e90-6c67-4d7e-ba72-8f877f664d7f/shot_desktop.17027c59ab.webp" width="100%" alt="Perfume Product Page — Perfume product, built by GLM-5.3 in ZCode"></a><br>
<b>Perfume product</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/zcode.svg"><img src="https://vibefather.ai/icons/tools/zcode.svg" width="12" height="12" alt=""></picture>&nbsp;GLM-5.3 in ZCode · <a href="https://vibefather.ai/templates/perfume-product-page?case=bd5b5e90-6c67-4d7e-ba72-8f877f664d7f&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | House name | Maison Verane |
| `[PERFUME]` | Fragrance name | Aurelle |
| `[PRICE_MID]` | Mid-size price | $145 |
| `[SET_PRICE]` | Discovery set price | $32 |

## How to use it

1. Copy [prompt.md](prompt.md), or run `npx vibefather add perfume-product-page` in your project.
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- An indie perfume house launching its first fragrance: set BRAND and PERFUME, replace the sample notes with your real top, heart and base, and point the discovery-set card at your own sample offer.
- A scented-candle studio: keep the unfolding pyramid as a scent-layer reveal, swap the bottle hero for a lit candle still life and rename the sizes to vessel weights.
- A body-care brand with one hero oil: use the mood strip for texture close-ups, rewrite the how-to-wear note for skin application, and set PRICE_MID to your single bottle price.
- A florist or botanical studio selling a signature scent: change the iris accents to your own ingredient, replace the reviews with quiet client lines and link the buy section to your order form.

## FAQ

### Is there a free perfume shop website template I can build with AI?
The Perfume Product Page on VibeFather is a free template: its prompt and DESIGN.md are free for personal, non-commercial use under CC BY-NC 4.0, so you can build and adapt it for yourself at no cost. Commercial or client work needs Pro. The page sells one fragrance through a macro bottle hero, an unfolding scent pyramid, a size picker and a discovery-set upsell.

### How does the animated scent pyramid work and can I change the notes?
The scent pyramid is drawn in SVG as three bands, top, heart and base, and each band unfolds from the center as it crosses 40% of the viewport, with its ingredient chips sliding in beside it and leader lines drawing out. The note names and the one poetic line per layer live in the content file, so you swap the ingredients and lines there without touching the layout.

### Can I turn this perfume page into a candle or skincare product page?
Yes. The template ships a second demo that turns the same page into a scented-candle product, and the content file holds every string: house name, fragrance name, tagline, mood captions, note layers, sizes, prices, set copy, reviews and how-to-wear lines. Change those values and the hero, pyramid, buy section and reviews follow. The blush-and-amber palette and slow motion stay as designed unless you edit the design.

### What should I change first in the Perfume Product Page template?
Start with the four variables: set BRAND to your house name, PERFUME to your fragrance, PRICE_MID to your 50 ml price and SET_PRICE to your discovery-set price. Then rewrite the sample copy in the content file, since every note, price and review is invented, and replace the six studio photographs in public/images with your own bottle and mood shots in the same warm blush-and-amber grade.

### Does the Perfume Product Page sell anything or connect to a checkout?
No. The demo buy buttons show an inline note instead of a checkout, and every note, price and review is sample copy. The size picker updates the price live and the discovery-set card shows its own price, but nothing is for sale until you connect your own store. The page is a static single-page site built with React and Tailwind CSS, so you add checkout through your own commerce setup.

### How do I build a perfume product page website template with AI?
Copy the prompt from this page or run npx vibefather add perfume-product-page, replace [BRAND], [PERFUME], [PRICE_MID] and [SET_PRICE] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the Perfume Product Page website template demo?
The Scented candle product case was built by DeepSeek V4.1 Flash in DeepSeek Harness; the Perfume product case was built by GLM-5.3 in ZCode. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the Perfume Product Page website template use?
Perfume Product Page is a single-page website template tailored for selling online and product launches, built with React, Tailwind CSS and Motion and scroll animation, micro-interactions and parallax. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the Perfume Product Page website template for a client or a business?
The Perfume Product Page website template prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the Perfume Product Page website template work on mobile?
Yes. Every Perfume Product Page build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More Landing Pages & Product Launches](../../README.md#landing-pages--product-launches) · [Perfume Product Page on VibeFather](https://vibefather.ai/templates/perfume-product-page?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
