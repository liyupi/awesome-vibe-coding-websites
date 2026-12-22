# Eyewear Store Website

> Clean eyewear shop with live filters, a frame-finder quiz, swatches and local exam booking.

<a href="https://vibefather.ai/templates/eyewear-store-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/eyewear-store-website/15331f25-45e2-4b17-8fb9-f11582e56437/webp.71321a6804.webp" width="100%" alt="Eyewear Store Website — Eyewear Shop with Frame Finder built by DeepSeek V4.1 Flash and GLM-5.3"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/eyewear-store-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

This template builds a clean, fashion-forward storefront for an independent eyewear shop: an off-white paper ground, one bold accent — persimmon by default, cobalt by choice — and a refined sans set with generous tracking. The hero anchors the page with a large macro photograph of a frame on soft paper, the brand in tracked caps beside it, so the product is the first thing you see. It is built for opticians, sunglasses labels and small design shops that want a filtered catalog, a playful frame finder and appointment booking without running a backend. The frame grid filters live by shape, color and face width, re-flowing with a crisp layout animation; six frames carry the catalog and two more are named as in-store fittings. A three-question frame finder — face shape, style, material — ends in a recommended pair that links straight to its product page. Product pages are query-routed with colorway swatches, lens options and a price that updates as you choose; opened without a query, they show the first frame, never an empty state. An exam-booking section offers sample day chips and slots, saves the request locally and labels it honestly as a demo. Everything runs client-side on React, Tailwind and Motion, with fonts self-hosted through Fontsource and every photograph bundled with the project. Four variables — brand, city, accent and exam fee — rewrite the copy from one content file. Motion stays crisp: quick reveals, swatch crossfades, nothing slow, and a static page under prefers-reduced-motion. Six studio photographs on matching paper backgrounds ship with the template, all one imagined shoot.

| | |
|---|---|
| Category | [E-commerce & Product Pages](../../README.md#e-commerce--product-pages) |
| Site type | [E-commerce](../../types/ecommerce.md) |
| Style | [Minimal](../../styles/minimal.md), [Editorial](../../styles/editorial.md) |
| Effects | Micro-interactions, Scroll Animation |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + motion + lucide-react |
| Pages | 2 |
| Built with | <img src="https://vibefather.ai/icons/tools/deepseek.svg" width="13" height="13" alt=""> [DeepSeek V4.1 Flash](../../models/deepseek-v4-1-flash.md) in DeepSeek Harness, <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/zcode.svg"><img src="https://vibefather.ai/icons/tools/zcode.svg" width="13" height="13" alt=""></picture> [GLM-5.3](../../models/glm-5-3.md) in ZCode |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/eyewear-store-website?case=15331f25-45e2-4b17-8fb9-f11582e56437&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/eyewear-store-website/15331f25-45e2-4b17-8fb9-f11582e56437/shot_desktop.e448b15b39.webp" width="100%" alt="Eyewear Store Website — Coastal sunglasses shop, built by DeepSeek V4.1 Flash in DeepSeek Harness"></a><br>
<b>Coastal sunglasses shop</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/deepseek.svg" width="12" height="12" alt="">&nbsp;DeepSeek V4.1 Flash in DeepSeek Harness · <a href="https://vibefather.ai/templates/eyewear-store-website?case=15331f25-45e2-4b17-8fb9-f11582e56437&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/eyewear-store-website?case=524accc2-1c40-41a6-a24f-7af7b92419f2&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/eyewear-store-website/524accc2-1c40-41a6-a24f-7af7b92419f2/shot_desktop.d145d9c1e8.webp" width="100%" alt="Eyewear Store Website — Boutique optical shop, built by GLM-5.3 in ZCode"></a><br>
<b>Boutique optical shop</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/zcode.svg"><img src="https://vibefather.ai/icons/tools/zcode.svg" width="12" height="12" alt=""></picture>&nbsp;GLM-5.3 in ZCode · <a href="https://vibefather.ai/templates/eyewear-store-website?case=524accc2-1c40-41a6-a24f-7af7b92419f2&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Shop name | Alder & Iris |
| `[CITY]` | City | Hudson, New York |
| `[ACCENT]` | Accent color | persimmon |
| `[EXAM_FEE]` | Exam fee | $65 |

## How to use it

1. Copy [prompt.md](prompt.md), or run `npx vibefather add eyewear-store-website` in your project.
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- An independent optician: set BRAND to your practice name, CITY to your town, EXAM_FEE to your real exam price and point the booking chips at your actual clinic days.
- A coastal sunglasses label: choose cobalt as ACCENT, rewrite the frame names for your sunglass line and swap the exam section copy for a stockist or fitting note.
- A design-led eyewear studio: keep the paper ground and tracked wordmark, replace the six photographs with your own shoot on matching paper and set each frame's shape and face width.
- A local shop testing a frame-finder: adjust the quiz steps and result mapping so each face shape, style and material answer lands on a frame you actually stock.

## FAQ

### Is there a free optical store website template I can build with AI?
The Eyewear Store Website template on VibeFather is free to use: its full prompt and DESIGN.md are published for personal, non-commercial projects under CC BY-NC 4.0. It builds a two-page shop with a filtered frame grid, a three-question frame finder, query-routed product pages and an exam-booking section, all running client-side on React, Tailwind CSS and Motion with no backend.

### How does the frame finder quiz pick a recommendation?
The Eyewear Store Website template's frame finder asks three questions — face shape, style and material — and maps each combination to one of the six frames in the catalog through a result table in the content file. The recommended pair links straight to its product page. To change the logic, edit the quiz steps and result mapping alongside the frame entries so every path still lands on a real frame.

### Can shoppers filter frames by face width and color on this template?
Yes. The Eyewear Store Website template's frame grid filters live by shape, color and face width, and cards glide into place with Motion layout animations rather than jumping. Each frame in the content file carries a shape, a colorway, a face width of narrow, medium or wide, and a price, so adding a frame means adding one entry with those fields and its photograph.

### How do I change the brand name, city, accent color and exam fee?
Four variables in the Eyewear Store Website template rewrite the site: BRAND sets the wordmark, page titles and saved-list keys; CITY appears in the hero eyebrow, exam section and footer address; ACCENT switches between persimmon and cobalt across buttons, chips, quiz progress and links; and EXAM_FEE sets the price shown in the booking section and the product page fitting note. All copy lives in one content file.

### What happens when someone opens a product page without choosing a frame?
The Eyewear Store Website template's product page reads the frame from the address query and, if the slug is missing or unknown, shows the first frame in the catalog instead of an empty or not-found state. On that page, colorway swatches and lens options crossfade the backdrop and roll the price as the shopper chooses, so no selection ever leaves the page blank.

### How do I build an eyewear store website template with AI?
Copy the prompt from this page or run npx vibefather add eyewear-store-website, replace [BRAND], [CITY], [ACCENT] and [EXAM_FEE] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the Eyewear Store Website template demo?
The Coastal sunglasses shop case was built by DeepSeek V4.1 Flash in DeepSeek Harness; the Boutique optical shop case was built by GLM-5.3 in ZCode. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the Eyewear Store Website template use?
Eyewear Store Website is a 2-page website template tailored for selling online, built with React, Tailwind CSS and Motion and micro-interactions and scroll animation. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the Eyewear Store Website template for a client or a business?
The Eyewear Store Website template prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the Eyewear Store Website template work on mobile?
Yes. Every Eyewear Store Website build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More E-commerce & Product Pages](../../README.md#e-commerce--product-pages) · [Eyewear Store Website on VibeFather](https://vibefather.ai/templates/eyewear-store-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
