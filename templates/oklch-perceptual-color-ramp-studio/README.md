# OKLCH Perceptual Color Ramp Studio <sup>PRO</sup>

> Tactile OKLCH color-space palette studio with live 2D sRGB/P3 gamut Canvas, 11-shade WCAG contrast badges, and Tailwind v4 @theme export.

<a href="https://vibefather.ai/templates/oklch-perceptual-color-ramp-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/oklch-perceptual-color-ramp-studio/cae29c4f-8c04-4eff-a885-cfb31593a689/webp.f690f8f481.webp" width="100%" alt="OKLCH Perceptual Color Ramp Studio — OKLCH Perceptual Color Palette Studio built by Gemini 4 Neon"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/oklch-perceptual-color-ramp-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文译文](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md)

A color-neutral daylight Swiss perceptual color-system studio built for design-system authors and Tailwind v4 developers. Engineered around genuine **OKLCH → OKLab → Linear sRGB → Hex** mathematics (`src/lib/oklchMath.ts`), it renders a live interactive **2D Lightness × Chroma HTML5 Canvas Gamut Map** displaying exact smooth sRGB & Display-P3 boundary envelopes for any selected Hue (`0°–360°`), generates a perceptually uniform 11-step `50–950` shade scale with customizable **Hue Shift Curve** (warm highlights / cool shadows), **Chroma Peak Bell**, and **Auto sRGB Gamut Clamping**, prints exact **WCAG 2.1 Contrast Ratios (`AAA / AA`)** against White and Black on every single swatch, previews the live ramp on real Light & Dark UI cards/buttons/alerts, and provides 1-click production export for **Tailwind v4 `@theme`**, **CSS Custom Properties (`oklch()` + Hex fallback)**, and **W3C Design Tokens JSON**, plus `localStorage` Saved Palettes.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) |
| Site type | [Tactile UI](../../types/tactile-ui.md) |
| Style | [Minimal](../../styles/minimal.md), [Swiss](../../styles/swiss.md), [Light](../../styles/light.md) |
| Effects | Micro-interactions, Live Preview, Canvas Animation |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/gemini.svg" width="13" height="13" alt=""> [Gemini 4 Neon](../../models/gemini-4-neon.md) in Antigravity |
| Access | Pro — brief, stack and variables are public; [full prompt with VibeFather Pro](https://vibefather.ai/templates/oklch-perceptual-color-ramp-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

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

- A design-system team: set the token name to your product prefix, build each brand scale, and export the Tailwind v4 @theme block straight into your theme file.
- An accessibility auditor: use the WCAG badges on every swatch to flag pairs that fail AA against white or black before handing the palette to developers.
- A Display-P3 product team: keep the gamut map open to see where vivid chroma leaves sRGB, then decide which tokens need a P3-only variant.
- A freelance brand designer: rename the brand and slug, save several client ramps in localStorage, and export JSON tokens as the deliverable.

## FAQ

### What does the OKLCH Perceptual Color Ramp Studio actually generate for me?
The OKLCH Perceptual Color Ramp Studio generates an 11-step 50–950 shade scale from a chosen hue, plotted on a live Lightness × Chroma Canvas gamut map. Each step shows its WCAG 2.1 contrast ratio against white and black with AAA or AA badges, and the ramp previews on light and dark UI cards, buttons and alerts. You export the result as Tailwind v4 @theme, CSS custom properties with oklch() and a hex fallback, or W3C Design Tokens JSON.

### How do the hue shift curve and chroma peak bell change my color scale?
The Hue Shift Curve in the OKLCH Perceptual Color Ramp Studio drifts hue across the ramp so highlights lean warm and shadows lean cool, which keeps a scale from looking flat. The Chroma Peak Bell controls where saturation peaks along the 50–950 range instead of letting it fall off linearly. Both are adjustable before you export, so the same starting hue can produce a softer or more vivid token set.

### What happens when my chosen color falls outside the sRGB gamut?
The OKLCH Perceptual Color Ramp Studio shows the exact sRGB and Display-P3 boundary envelopes on its Canvas gamut map, so you can see where vivid chroma leaves sRGB. Auto sRGB Gamut Clamping then binary-searches the maximum in-gamut chroma for each lightness and hue pair, which preserves the perceived lightness and hue rather than shifting the color. The result stays usable in browsers limited to sRGB.

### Can I save palettes and come back to them later in the studio?
Saved palettes in the OKLCH Perceptual Color Ramp Studio are stored in your browser through localStorage, so they persist between visits on the same device and browser. There is no account or backend, which also means saved ramps do not follow you to another machine. Export the Tailwind v4 @theme, CSS or JSON tokens for anything you need to keep long term or share with a team.

### What should I change first after building this color studio from the prompt?
Set the brand name, brand slug and default token name variables first, since the token name becomes the CSS prefix in your exported @theme block. Then choose the default hue preset and rewrite the engine badge to describe your own color-space approach. The studio keeps a neutral white and slate proofing frame by default, so leave that alone if you want your color scale to stay the focus.

### How do I build an OKLCH perceptual color ramp studio website template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add oklch-perceptual-color-ramp-studio, replace [BRAND], [BRAND_SLUG], [TOKEN_NAME] and [DEFAULT_HUE] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the OKLCH Perceptual Color Ramp Studio website template demo?
The ChromaLoom — OKLCH Perceptual Color Ramp Studio case was built by Gemini 4 Neon in Antigravity. Each build used the published prompt with nothing added.

### What tech stack and pages does the OKLCH Perceptual Color Ramp Studio website template use?
OKLCH Perceptual Color Ramp Studio is a single-page website template tailored for design tool and developer tools, built with Tailwind CSS, React and Vite and micro-interactions, live preview and canvas animation. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the OKLCH Perceptual Color Ramp Studio website template free to use?
OKLCH Perceptual Color Ramp Studio is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the OKLCH Perceptual Color Ramp Studio website template work on mobile?
Yes. Every OKLCH Perceptual Color Ramp Studio build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) · [OKLCH Perceptual Color Ramp Studio on VibeFather](https://vibefather.ai/templates/oklch-perceptual-color-ramp-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
