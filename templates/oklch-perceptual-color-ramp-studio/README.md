# OKLCH Perceptual Color Ramp Studio <sup>PRO</sup>

> Tactile OKLCH color-space palette studio with live 2D sRGB/P3 gamut Canvas, 11-shade WCAG contrast badges, and Tailwind v4 @theme export.

<a href="https://vibefather.ai/templates/oklch-perceptual-color-ramp-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/oklch-perceptual-color-ramp-studio/cae29c4f-8c04-4eff-a885-cfb31593a689/webp.f690f8f481.webp" width="100%" alt="OKLCH Perceptual Color Ramp Studio — OKLCH Perceptual Color Palette Studio built by Gemini 4 Neon"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/oklch-perceptual-color-ramp-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

A color-neutral daylight Swiss perceptual color-system studio built for design-system authors and Tailwind v4 developers. Engineered around genuine **OKLCH → OKLab → Linear sRGB → Hex** mathematics (`src/lib/oklchMath.ts`), it renders a live interactive **2D Lightness × Chroma HTML5 Canvas Gamut Map** displaying exact smooth sRGB & Display-P3 boundary envelopes for any selected Hue (`0°–360°`), generates a perceptually uniform 11-step `50–950` shade scale with customizable **Hue Shift Curve** (warm highlights / cool shadows), **Chroma Peak Bell**, and **Auto sRGB Gamut Clamping**, prints exact **WCAG 2.1 Contrast Ratios (`AAA / AA`)** against White and Black on every single swatch, previews the live ramp on real Light & Dark UI cards/buttons/alerts, and provides 1-click production export for **Tailwind v4 `@theme`**, **CSS Custom Properties (`oklch()` + Hex fallback)**, and **W3C Design Tokens JSON**, plus `localStorage` Saved Palettes.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../categories/saas-ai-apps.md) |
| Site type | [Tactile UI](../../types/tactile-ui.md) |
| Style | [Swiss](../../styles/swiss.md), [Light](../../styles/light.md), [Minimal](../../styles/minimal.md) |
| Effects | Canvas Animation, Live Preview, Micro-interactions |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/gemini.svg" width="13" height="13" alt=""> [Gemini 4 Neon](../../models/gemini-4-neon.md) in Antigravity |
| Access | Pro — brief, stack and variables are public; [full prompt & source with VibeFather Pro](https://vibefather.ai/templates/oklch-perceptual-color-ramp-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/oklch-perceptual-color-ramp-studio?case=cae29c4f-8c04-4eff-a885-cfb31593a689&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/oklch-perceptual-color-ramp-studio/cae29c4f-8c04-4eff-a885-cfb31593a689/shot_desktop.a8f24f3d72.webp" width="100%" alt="OKLCH Perceptual Color Ramp Studio — ChromaLoom — OKLCH Perceptual Color Ramp Studio, built by Gemini 4 Neon in Antigravity"></a><br>
<b>ChromaLoom — OKLCH Perceptual Color Ramp Studio</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/gemini.svg" width="12" height="12" alt="">&nbsp;Gemini 4 Neon in Antigravity · <a href="https://vibefather.ai/templates/oklch-perceptual-color-ramp-studio?case=cae29c4f-8c04-4eff-a885-cfb31593a689&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | OKLCH color studio name | ChromaLoom |
| `[BRAND_SLUG]` | Lowercase domain handle | chromaloom |
| `[TOKEN_NAME]` | Default CSS token prefix | emerald |
| `[DEFAULT_HUE]` | Initial starter preset label | 162° · Alpine Emerald Ramp |
| `[ENGINE_BADGE]` | Color space accuracy badge | True OKLab Matrix · sRGB / P3 Boundary |

## How to use it

1. Get the full prompt on the [template page](https://vibefather.ai/templates/oklch-perceptual-color-ramp-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) (VibeFather Pro), or read the public part in [prompt.md](prompt.md).
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A design-system team at a product company: set BRAND to your system name, TOKEN_NAME to your primary token prefix, and export the 50 to 950 ramp as Tailwind v4 @theme for the component library.
- An accessibility auditor: keep the WCAG badges and light and dark preview cards, set DEFAULT_HUE to a client's existing brand hue, and use the contrast ratios to document which steps fail AA.
- A freelance brand designer: rename BRAND and BRAND_SLUG for each client, save each palette in localStorage, and hand over the W3C Design Tokens JSON as the deliverable.
- A Tailwind CSS developer migrating to OKLCH: set ENGINE_BADGE to your migration note, load your current hex colors as a starting hue, and compare the generated ramp against the live UI previews.

## FAQ

### How does the OKLCH Perceptual Color Ramp Studio calculate its color shades?
The OKLCH Perceptual Color Ramp Studio converts every color through OKLCH, OKLab, linear sRGB and hex using the OKLab matrices, then generates an 11-step 50 to 950 scale that stays perceptually even. A Hue Shift Curve warms the highlights and cools the shadows, a Chroma Peak Bell shapes saturation across the ramp, and auto sRGB gamut clamping binary-searches the maximum in-gamut chroma so lightness and hue are preserved.

### What does the 2D gamut map in the color studio show me?
The 2D Lightness by Chroma Canvas gamut map in the OKLCH Perceptual Color Ramp Studio draws the exact smooth sRGB and Display-P3 boundary envelopes for whichever hue you select between 0 and 360 degrees. All 11 shade dots from 50 to 950 are plotted on the curve and can be clicked or dragged, so you can see where vivid chroma leaves sRGB and enters Display-P3 before you commit a token.

### Can I export the color ramp to Tailwind v4 or design tokens?
The OKLCH Perceptual Color Ramp Studio exports in one click to Tailwind v4 @theme, CSS custom properties with oklch() values plus a hex fallback, and W3C Design Tokens JSON. The exported CSS comment header uses your brand slug, and the token prefix such as --color-emerald-500 comes from the TOKEN_NAME variable, so the output drops straight into a design system.

### How do I check whether my color scale passes WCAG contrast?
Every swatch in the OKLCH Perceptual Color Ramp Studio prints its exact WCAG 2.1 contrast ratio against white and black, with AAA and AA badges on each step. You also see the live ramp applied to real light and dark UI cards, buttons and alerts, so you can judge an accessibility decision in context rather than from a single hex value.

### Can I save palettes and rebrand the studio for my own design system?
The OKLCH Perceptual Color Ramp Studio stores saved palettes in localStorage, so your ramps survive a page reload in the same browser. To rebrand it, set BRAND and BRAND_SLUG to your studio name, TOKEN_NAME to your default token prefix, DEFAULT_HUE to your starter preset label and ENGINE_BADGE to your accuracy descriptor, then rewrite the headlines and labels in the content file to match.

### How do I build an OKLCH perceptual color ramp studio website template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add oklch-perceptual-color-ramp-studio, replace [BRAND], [BRAND_SLUG], [TOKEN_NAME] and [DEFAULT_HUE] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the OKLCH Perceptual Color Ramp Studio website template demo?
The ChromaLoom — OKLCH Perceptual Color Ramp Studio case was built by Gemini 4 Neon in Antigravity. Each build used the published prompt with nothing added.

### What tech stack and pages does the OKLCH Perceptual Color Ramp Studio website template use?
OKLCH Perceptual Color Ramp Studio is a single-page website template tailored for design tool and design, built with React, Tailwind CSS and Vite and canvas animation, live preview and micro-interactions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the OKLCH Perceptual Color Ramp Studio website template free to use?
OKLCH Perceptual Color Ramp Studio is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the OKLCH Perceptual Color Ramp Studio website template work on mobile?
Yes. Every OKLCH Perceptual Color Ramp Studio build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All assets](../../README.md) · [More SaaS, AI & App Sites](../../categories/saas-ai-apps.md) · [OKLCH Perceptual Color Ramp Studio on VibeFather](https://vibefather.ai/templates/oklch-perceptual-color-ramp-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
