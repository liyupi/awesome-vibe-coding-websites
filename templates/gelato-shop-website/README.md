# Gelato Shop Website

> A pastel gelato shop site with a flavor wall, dietary filters and a build-a-cup SVG configurator.

<a href="https://vibefather.ai/templates/gelato-shop-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/gelato-shop-website/2d868fd9-c951-4da6-8dff-195dda1677dd/webp.5b398ccb06.webp" width="100%" alt="Gelato Shop Website — Playful Gelato Shop with Flavor Wall built by DeepSeek V4.1 Flash and GLM-5.3"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/gelato-shop-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

A single-page site for a small-batch gelato shop, built around color. The page opens with a big studio photograph of a loaded cup against a pistachio backdrop, a bold rounded headline, and a row of flavor dots promising what is coming. The heart of the template is the flavor wall: a grid of swatch cards, one per flavor, each in its own pastel color with a drawn drip, its name in chunky rounded type, and dietary tags for vegan, dairy-free and nut-free. Filter chips recolor the wall instantly, dimming everything that does not match. The build-a-cup section is the interactive centerpiece: pick a size, stack up to three scoops by clicking flavor chips, add toppings, and watch a live SVG cup fill with your colors and start to drip. A save button stores the creation locally — there is no ordering system, no payment, nothing to hook up. Around the configurator sit a short churned-slow strip with three photographs and honest numbers, two shop panels with addresses and opening hours, and a catering section that assembles a request summary you can copy into an email. The look is locked: a cream ground with pistachio, raspberry and butter pastels, cocoa text, Baloo 2 display type over Nunito, rounded corners everywhere and drippy SVG shapes hanging off the header, photos and section dividers. Motion is bouncy but calm — hover squish, scoop pops, slow scroll reveals — and it all honors prefers-reduced-motion. Swap brand, city, scoop count and price in one content file; the second demo case turns the same layout into a smoothie bowl bar.

| | |
|---|---|
| Category | [Restaurants, Hotels & Travel](../../README.md#restaurants-hotels--travel) |
| Site type | [Restaurant](../../types/restaurant.md), [Landing Page](../../types/landing-page.md) |
| Style | [Playful](../../styles/playful.md), [Hand-drawn](../../styles/hand-drawn.md) |
| Effects | Scroll Animation, Micro-interactions |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + motion + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/deepseek.svg" width="13" height="13" alt=""> [DeepSeek V4.1 Flash](../../models/deepseek-v4-1-flash.md) in DeepSeek Harness, <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/zcode.svg"><img src="https://vibefather.ai/icons/tools/zcode.svg" width="13" height="13" alt=""></picture> [GLM-5.3](../../models/glm-5-3.md) in ZCode |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/gelato-shop-website?case=2d868fd9-c951-4da6-8dff-195dda1677dd&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/gelato-shop-website/2d868fd9-c951-4da6-8dff-195dda1677dd/shot_desktop.6d2bed276f.webp" width="100%" alt="Gelato Shop Website — Smoothie bowl bar, built by DeepSeek V4.1 Flash in DeepSeek Harness"></a><br>
<b>Smoothie bowl bar</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/deepseek.svg" width="12" height="12" alt="">&nbsp;DeepSeek V4.1 Flash in DeepSeek Harness · <a href="https://vibefather.ai/templates/gelato-shop-website?case=2d868fd9-c951-4da6-8dff-195dda1677dd&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/gelato-shop-website?case=8f676154-e7ba-4319-bca6-3121ffced1de&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/gelato-shop-website/8f676154-e7ba-4319-bca6-3121ffced1de/shot_desktop.7d0a12f0ca.webp" width="100%" alt="Gelato Shop Website — Gelato shop, built by GLM-5.3 in ZCode"></a><br>
<b>Gelato shop</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/zcode.svg"><img src="https://vibefather.ai/icons/tools/zcode.svg" width="12" height="12" alt=""></picture>&nbsp;GLM-5.3 in ZCode · <a href="https://vibefather.ai/templates/gelato-shop-website?case=8f676154-e7ba-4319-bca6-3121ffced1de&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Shop name | Pastella |
| `[CITY]` | Town | Alder Bay |
| `[SCOOPS]` | Max scoops per cup | 3 |
| `[PRICE_CUP]` | Starting cup price | $6 |

## How to use it

1. Copy [prompt.md](prompt.md), or run `npx vibefather add gelato-shop-website` in your project.
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A neighborhood froyo shop: set [BRAND] and [CITY], replace the twelve gelato flavors with your rotating yogurt flavors and swap the toppings list for your fruit and candy bar.
- A small-batch ice cream maker selling at markets: keep the flavor wall as your seasonal board, set [PRICE_CUP] to your pint or cup price, and point the catering summary at your market stall email.
- A dessert caterer: rewrite the two shop panels as event venues or service areas, and adjust the catering request copy to ask for guest count, date and delivery address.
- A smoothie bowl bar: rename the sizes, turn the scoop chips into base and topping choices, and replace the churned-slow photographs with your own bowl still-lifes on pastel backdrops.

## FAQ

### Is there a free ice cream shop website template I can build with AI?
The Gelato Shop Website is a free VibeFather template: its published prompt and DESIGN.md are free for personal, non-commercial use under CC BY-NC 4.0. You can hand the prompt to an AI coding agent and get a single-page gelato site with a flavor wall, dietary filters and a build-a-cup configurator. Commercial or client work needs Pro, which also unlocks the full prompt and demo source code.

### How does the build-a-cup configurator work and does it need a backend?
The build-a-cup section lets a visitor pick a size, stack up to [SCOOPS] scoops by clicking flavor chips and add toppings, while a live SVG cup fills with their colors and starts to drip. A save button stores the creation in the browser only. There is no ordering system, no payment and no external API, so the Gelato Shop Website runs as static files with nothing to hook up.

### How do I change the flavors, dietary tags and prices in the Gelato Shop Website?
Every user-facing string lives in one content file: the brand, city, sizes, the twelve flavors with their name, color and dietary tags, the toppings, shops, facts and catering copy. Set [BRAND], [CITY], [SCOOPS] and [PRICE_CUP] there and the header, hero, flavor wall, cup builder and catering summary update together. Rewrite the default copy to match your values, keeping the same tone and structure.

### What does the flavor wall's dietary filter actually do?
The flavor wall is a grid of pastel swatch cards, one per flavor, each tagged vegan, dairy-free or nut-free. Filter chips recolor the wall instantly: matching swatches stay full color while the rest animate to low opacity, grayscale and a slight shrink. The Gelato Shop Website keeps the allergen note in latte secondary text, so visitors can see what is and is not covered.

### Can I turn the Gelato Shop Website into a smoothie bowl bar or another dessert shop?
Yes. The second live demo of the Gelato Shop Website already turns the same layout into a smoothie bowl bar, built by DeepSeek V4.1 Flash in DeepSeek Harness. Swap the twelve flavors for your bowls and toppings, change the dietary tags, rename the sizes and edit the two shop panels and catering copy. The pastel palette, drippy SVG shapes and cup builder stay as they are.

### How do I build a gelato shop website template with AI?
Copy the prompt from this page or run npx vibefather add gelato-shop-website, replace [BRAND], [CITY], [SCOOPS] and [PRICE_CUP] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the Gelato Shop Website template demo?
The Smoothie bowl bar case was built by DeepSeek V4.1 Flash in DeepSeek Harness; the Gelato shop case was built by GLM-5.3 in ZCode. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the Gelato Shop Website template use?
Gelato Shop Website is a single-page website template tailored for selling online and lead generation, built with React, Tailwind CSS and Motion and scroll animation and micro-interactions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the Gelato Shop Website template for a client or a business?
The Gelato Shop Website template prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the Gelato Shop Website template work on mobile?
Yes. Every Gelato Shop Website build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More Restaurants, Hotels & Travel](../../README.md#restaurants-hotels--travel) · [Gelato Shop Website on VibeFather](https://vibefather.ai/templates/gelato-shop-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
