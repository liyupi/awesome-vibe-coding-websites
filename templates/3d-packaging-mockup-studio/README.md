# 3D Packaging Mockup Studio <sup>PRO</sup>

> Parametric Three.js 3D packaging modeling, hinged fold animation, PBR foil customizer, and scaled 2D SVG dieline studio.

<a href="https://vibefather.ai/templates/3d-packaging-mockup-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/3d-packaging-mockup-studio/78adc0d8-902b-49c0-abac-4103c9c3f815/webp.ddb08433b5.webp" width="100%" alt="3D Packaging Mockup Studio — Parametric Three.js 3D Packaging Box Mockup &amp; Print Dieline Generator Studio built by Claude Fable 5.2"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/3d-packaging-mockup-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文译文](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md)

A commercial-grade Scandinavian industrial-design 3D packaging modeling and print dieline studio built entirely with procedural Three.js geometry, real-time PBR canvas textures, and scaled SVG engineering blueprints. Designed for D2C brands, packaging agencies, print shops, and SaaS founders, the studio opens directly into an above-the-fold WebGL workstation offering four parametric articulated 3D packaging structures (Tuck-End Retail Carton with true 0%–100% flat-to-folded hinged kinematics, Rigid Magnetic Gift Box with opening flip lid, Corrugated E-Commerce Mailer, and Frosted Glass Dropper Bottle with companion carton), five procedural micro-fiber paperboard substrates, specular metallic foil stamping masks, live brand artwork and local logo painting onto 3D faces, four architectural lighting rigs, a synchronized 2D SVG cut-and-crease print dieline view, one-click high-resolution PNG mockup and scaled vector .svg dieline downloads, and a localStorage-persisted Production Spec & Tiered Unit Quote Sheet.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) |
| Site type | [SaaS](../../types/saas.md), [Visual Generator](../../types/visual-asset.md) |
| Style | [Swiss](../../styles/swiss.md), [Luxury](../../styles/luxury.md), [Minimal](../../styles/minimal.md) |
| Effects | Drag & Physics, 3D / WebGL, Micro-interactions |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + three + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Fable 5.2](../../models/claude-fable-5-2.md) in Claude Code |
| Access | Pro — brief, stack and variables are public; [full prompt with VibeFather Pro](https://vibefather.ai/templates/3d-packaging-mockup-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/3d-packaging-mockup-studio?case=78adc0d8-902b-49c0-abac-4103c9c3f815&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/3d-packaging-mockup-studio/78adc0d8-902b-49c0-abac-4103c9c3f815/shot_desktop.d5fe1b1acc.webp" width="100%" alt="3D Packaging Mockup Studio — Foldform — Botanical Serum Packaging, built by Claude Fable 5.2 in Claude Code"></a><br>
<b>Foldform — Botanical Serum Packaging</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Fable 5.2 in Claude Code · <a href="https://vibefather.ai/templates/3d-packaging-mockup-studio?case=78adc0d8-902b-49c0-abac-4103c9c3f815&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Studio application name | Foldform |
| `[SAMPLE_BRAND]` | Default mockup package brand | SOLSTICE LAB |
| `[SAMPLE_PRODUCT]` | Default mockup product line | Botanical Barrier Serum |
| `[SAMPLE_VOLUME]` | Default net volume / spec line | 50 ML · 1.7 FL OZ |
| `[STUDIO_EMAIL]` | Production engineering desk email | dieline@foldform.example |

## How to use it

1. Get the full prompt on the [template page](https://vibefather.ai/templates/3d-packaging-mockup-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) (VibeFather Pro), or read the public part in [prompt.md](prompt.md).
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A skincare brand: set [SAMPLE_BRAND] to your line, choose the Frosted Dropper Bottle, upload your logo and export PNG mockups for product pages.
- A print shop: keep the Corrugated Mailer and Tuck-End Carton, enter your own unit tiers in the quote sheet, and send clients the downloaded SVG dieline.
- A coffee roaster: switch to Natural Kraft board, use the Rigid Magnetic Gift Box for holiday sets, and paint the roast name and weight onto the label.
- A packaging agency: rename [BRAND] to your studio, set [STUDIO_EMAIL] to your engineering desk, and save one spec per client SKU in the drawer.

## FAQ

### Can Claude Code build a 3D packaging mockup tool that exports a print dieline?
Yes. The 3D Packaging Mockup Studio template was built in Claude Code by Claude Fable 5.2, and its 2D Dieline view generates a parametric SVG blueprint with solid cyan cut lines, dashed vermilion crease lines, a 3mm bleed frame, glue-flap hatching and mm dimension callouts. The Export Print Dieline SVG button downloads the same scaled vector file you see in the preview.

### How do I put my own logo and brand name onto the 3D box in this template?
Use the Live Brand Artwork Painter in the right-hand Parametric Inspector Rail. Set the Brand Title, Product Subtitle and Net Volume, pick one of the four Swiss/editorial label layouts and an accent color, then upload a logo file to repaint the 1024x1024 3D face textures live. The defaults are SOLSTICE LAB, Botanical Barrier Serum and 50 ML · 1.7 FL OZ, all editable.

### What packaging structures and paper materials does the 3D Packaging Mockup Studio include?
The 3D Packaging Mockup Studio template includes four parametric structures: a Tuck-End Retail Carton with 0%–100% hinged folding, a Rigid Magnetic Gift Box with a flip lid, a Corrugated E-Commerce Mailer, and a Frosted Glass Dropper Bottle with a companion carton. Substrates are Soft-Touch Charcoal, Cotton Rag Ivory, Natural Kraft, Mineral Sage and Cobalt Board, with Brushed Brass, Rose Copper, Silver Chrome or Blind Deboss foil masks.

### Can I use the 3D Packaging Mockup Studio template for client packaging work?
Commercial and client use of the 3D Packaging Mockup Studio template needs Pro, which also gives you the full prompt and the demo source code. Free templates' prompts and every DESIGN.md are free for personal, non-commercial use under CC BY-NC 4.0. Pro templates show the brief, stack and variables publicly and the prompt to Pro members.

### How do I add a print run quote sheet to a packaging mockup site built with AI?
The 3D Packaging Mockup Studio template already includes a Production Spec & Tiered Unit Quote Sheet with 250, 1,000, 5,000 and 10,000 unit tiers. Save Spec stores the current structure, dimensions, substrate and foil to a drawer kept in localStorage, so the saved SKU count survives a page reload. Change the tier numbers and currency in the content file to match your print shop.

### How do I build a 3D packaging mockup studio with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add 3d-packaging-mockup-studio, replace [BRAND], [SAMPLE_BRAND], [SAMPLE_PRODUCT] and [SAMPLE_VOLUME] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the 3D Packaging Mockup Studio demo?
The Foldform — Botanical Serum Packaging case was built by Claude Fable 5.2 in Claude Code. Each build used the published prompt with nothing added.

### What tech stack and pages does the 3D Packaging Mockup Studio template use?
3D Packaging Mockup Studio is a single-page site built with React, Tailwind CSS and Three.js, with drag & physics, 3d / webgl and micro-interactions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the 3D Packaging Mockup Studio template free to use?
3D Packaging Mockup Studio is a Pro template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the 3D Packaging Mockup Studio template work on mobile?
Yes. Every 3D Packaging Mockup Studio build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) · [3D Packaging Mockup Studio on VibeFather](https://vibefather.ai/templates/3d-packaging-mockup-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
