# 3D Product Launch Page <sup>PRO</sup>

> A dark, cinematic launch page where a code-built 3D lamp tilts and changes color as you scroll.

<a href="https://vibefather.ai/templates/3d-product-launch-page?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/3d-product-launch-page/2a03b64f-bf26-4ee8-b8d7-0aeb507e1fcd/webp.c6e491164e.webp" width="100%" alt="3D Product Launch Page — Dark Cinematic 3D Product Launch Page with Scroll-Driven three.js Lamp built by MiniMax M4, GLM-5.4, Gemini 4 Carbon, Kimi K3.1 Pro and Claude Opus 5.5"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/3d-product-launch-page?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文译文](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md)

Lumen Drift is a single-page launch site for a piece of hardware. Its hero object is a desk lamp built entirely in three.js from primitives, with no model files, textures or HDRIs. A full-screen WebGL stage sits behind the page. As the visitor scrolls through four feature chapters, the lamp turns on its base, bends at both hinges and tilts its head, and its light shifts between cool white, amber and violet. A soft beam cone, a halo, drifting dust motes and a pool of light on the floor make the scene feel lit rather than rendered.

The template suits small hardware teams, crowdfunding campaigns and product designers who want a preorder page that shows the object moving instead of a carousel of photos. The look is near-black, with large Space Grotesk headlines, Inter body text and a spec sheet set in JetBrains Mono with hairline rules and oversized key figures. Every UI accent picks up the lamp's current color: the scroll progress line, the chapter dots, button glows and the live readout in the corner that shows head angle, output and tone hex. A small SVG day curve in the fourth chapter draws itself as you scroll.

The scroll choreography is set by a keyframe table. Each section has a pose, a camera position and a light color, and GSAP ScrollTrigger interpolates between them. Lenis provides the inertial scrolling. With reduced motion turned on, the page skips the animation and jumps to each pose.

To adapt the page, change the brand, product name, product type, price, ship window and audience in one content file, then rewrite the chapter copy. The lamp's geometry and color stops are short, commented constants, so you can reshape it into a grow light, a studio key light or a reading lamp without changing the layout.

| | |
|---|---|
| Category | [Landing Pages & Product Launches](../../README.md#landing-pages--product-launches) |
| Site type | [Landing Page](../../types/landing-page.md) |
| Style | [Minimal](../../styles/minimal.md), [Dark](../../styles/dark.md) |
| Effects | Scroll Animation, Text Animation, 3D / WebGL |
| Stack | Vite 5 + TypeScript + three.js + Vanilla CSS + three + gsap + lenis |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/minimax.svg" width="13" height="13" alt=""> [MiniMax M4](../../models/minimax-m4.md) in MiniMax Code, <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/zcode.svg"><img src="https://vibefather.ai/icons/tools/zcode.svg" width="13" height="13" alt=""></picture> [GLM-5.4](../../models/glm-5-4.md) in ZCode, <img src="https://vibefather.ai/icons/tools/gemini.svg" width="13" height="13" alt=""> [Gemini 4 Carbon](../../models/gemini-4-carbon.md) in Cursor, <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/kimi.svg"><img src="https://vibefather.ai/icons/tools/kimi.svg" width="13" height="13" alt=""></picture> [Kimi K3.1 Pro](../../models/kimi-k3-1-pro.md) in Kimi Code, <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.5](../../models/claude-opus-5-5.md) in Claude Code |
| Access | Pro — brief, stack and variables are public; [full prompt with VibeFather Pro](https://vibefather.ai/templates/3d-product-launch-page?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/3d-product-launch-page?case=2a03b64f-bf26-4ee8-b8d7-0aeb507e1fcd&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/3d-product-launch-page/2a03b64f-bf26-4ee8-b8d7-0aeb507e1fcd/shot_desktop.17d51ec7e5.webp" width="100%" alt="3D Product Launch Page — Smart desk lamp, built by MiniMax M4 in MiniMax Code"></a><br>
<b>Smart desk lamp</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/minimax.svg" width="12" height="12" alt="">&nbsp;MiniMax M4 in MiniMax Code · <a href="https://vibefather.ai/templates/3d-product-launch-page?case=2a03b64f-bf26-4ee8-b8d7-0aeb507e1fcd&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/3d-product-launch-page?case=6eaf2dc4-6600-40a8-bb53-cafbfd5158c6&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/3d-product-launch-page/6eaf2dc4-6600-40a8-bb53-cafbfd5158c6/shot_desktop.13b90273ff.webp" width="100%" alt="3D Product Launch Page — Smart desk lamp, built by GLM-5.4 in ZCode"></a><br>
<b>Smart desk lamp</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/zcode.svg"><img src="https://vibefather.ai/icons/tools/zcode.svg" width="12" height="12" alt=""></picture>&nbsp;GLM-5.4 in ZCode · <a href="https://vibefather.ai/templates/3d-product-launch-page?case=6eaf2dc4-6600-40a8-bb53-cafbfd5158c6&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/3d-product-launch-page?case=0281f5ff-4fa7-444e-812f-7529d7ded48a&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/3d-product-launch-page/0281f5ff-4fa7-444e-812f-7529d7ded48a/shot_desktop.991782b253.webp" width="100%" alt="3D Product Launch Page — Indoor grow light, built by Gemini 4 Carbon in Cursor"></a><br>
<b>Indoor grow light</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/gemini.svg" width="12" height="12" alt="">&nbsp;Gemini 4 Carbon in Cursor · <a href="https://vibefather.ai/templates/3d-product-launch-page?case=0281f5ff-4fa7-444e-812f-7529d7ded48a&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/3d-product-launch-page?case=f684461a-f33d-40cc-b490-6d48eaa4ad01&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/3d-product-launch-page/f684461a-f33d-40cc-b490-6d48eaa4ad01/shot_desktop.2eb0c5eb53.webp" width="100%" alt="3D Product Launch Page — Smart desk lamp, built by Kimi K3.1 Pro in Kimi Code"></a><br>
<b>Smart desk lamp</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/kimi.svg"><img src="https://vibefather.ai/icons/tools/kimi.svg" width="12" height="12" alt=""></picture>&nbsp;Kimi K3.1 Pro in Kimi Code · <a href="https://vibefather.ai/templates/3d-product-launch-page?case=f684461a-f33d-40cc-b490-6d48eaa4ad01&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/3d-product-launch-page?case=565fdd79-8b10-42f0-95b2-661affda944f&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/3d-product-launch-page/565fdd79-8b10-42f0-95b2-661affda944f/shot_desktop.9274cd092a.webp" width="100%" alt="3D Product Launch Page — Smart desk lamp, built by Claude Opus 5.5 in Claude Code"></a><br>
<b>Smart desk lamp</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.5 in Claude Code · <a href="https://vibefather.ai/templates/3d-product-launch-page?case=565fdd79-8b10-42f0-95b2-661affda944f&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Brand name | Kelvane |
| `[PRODUCT_NAME]` | Product name | Sola One |
| `[PRODUCT_TYPE]` | Product type | smart desk lamp |
| `[PRICE]` | Preorder price | $249 |
| `[SHIP_WINDOW]` | Ship window | March 2027 |
| `[AUDIENCE]` | Audience | people who work, read and wind down at the same desk |

## How to use it

1. Get the full prompt on the [template page](https://vibefather.ai/templates/3d-product-launch-page?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) (VibeFather Pro), or read the public part in [prompt.md](prompt.md).
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A small hardware startup: set BRAND and PRODUCT_NAME to your device, use PRICE and SHIP_WINDOW for the preorder block, and rewrite the four chapters around your product's real use cases.
- A crowdfunding campaign: point AUDIENCE at your backers, replace the spec sheet rows with campaign figures, and reshape the lamp constants into your reward product.
- A product designer launching a reading lamp: keep the Focus and Night chapters, swap Warm and Rhythm for your own light modes, and change the color stops to your finishes.
- A grow-light maker: set PRODUCT_TYPE to indoor grow light, reshape the lamp into a bar fixture, and rewrite the spec sheet around spectrum and coverage.

## FAQ

### How do I change the lamp on the 3D Product Launch Page into a different product?
The lamp on the 3D Product Launch Page is built in three.js from short, commented constants, so you reshape it by editing the geometry values rather than replacing a model file. You can turn the desk lamp into a grow light, a studio key light or a reading lamp, then adjust the color stops to match. The layout and scroll choreography stay as they are.

### What can I customize on the Lumen Drift launch page before publishing?
The 3D Product Launch Page keeps all copy and variables in one content file: BRAND, PRODUCT_NAME, PRODUCT_TYPE, PRICE, SHIP_WINDOW and AUDIENCE. Change those six values, then rewrite the four chapter texts (Focus, Warm, Night, Rhythm), the spec sheet rows and the preorder block to fit your product. The layout, type, colors and scroll motion stay as described.

### Can I use the 3D Product Launch Page for a client project or a crowdfunding campaign?
The 3D Product Launch Page is a Pro template: commercial and client use needs Pro, which also gives you the full prompt and the demo source code. Free templates' prompts and every DESIGN.md are for personal, non-commercial use only. Small hardware teams, crowdfunding campaigns and product designers are the intended audience for the preorder page.

### How does the lamp move and change color as I scroll the launch page?
The 3D Product Launch Page uses a keyframe table where each section has a pose, a camera position and a light color. GSAP ScrollTrigger interpolates between those keyframes as you scroll through the four chapters, and Lenis provides the inertial scrolling. The lamp turns on its base, bends at both hinges and tilts its head, while the light shifts between cool white, amber and violet.

### What happens to the 3D animation when a visitor has reduced motion turned on?
With reduced motion enabled, the 3D Product Launch Page skips the scroll animation and jumps to each pose instead. Visitors still see the lamp in the correct position and color for every chapter, along with the copy, spec sheet and preorder block. The live readout in the corner and the UI accents that follow the lamp's light color remain in place.

### How do I build a 3D product launch page website template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add 3d-product-launch-page, replace [BRAND], [PRODUCT_NAME], [PRODUCT_TYPE] and [PRICE] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the 3D Product Launch Page website template demo?
The Smart desk lamp case was built by MiniMax M4 in MiniMax Code; the Smart desk lamp case was built by GLM-5.4 in ZCode; the Indoor grow light case was built by Gemini 4 Carbon in Cursor; the Smart desk lamp case was built by Kimi K3.1 Pro in Kimi Code; the Smart desk lamp case was built by Claude Opus 5.5 in Claude Code. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the 3D Product Launch Page website template use?
3D Product Launch Page is a single-page website template tailored for product launches, built with GSAP, Three.js and Plain HTML and scroll animation, text animation and 3d / webgl. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the 3D Product Launch Page website template free to use?
3D Product Launch Page is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the 3D Product Launch Page website template work on mobile?
Yes. Every 3D Product Launch Page build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More Landing Pages & Product Launches](../../README.md#landing-pages--product-launches) · [3D Product Launch Page on VibeFather](https://vibefather.ai/templates/3d-product-launch-page?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
