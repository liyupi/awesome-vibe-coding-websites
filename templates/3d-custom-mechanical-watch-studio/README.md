# 3D Custom Mechanical Watch Studio <sup>PRO</sup>

> Interactive Three.js 3D mechanical watch studio with PBR alloys, 4Hz sweep, engraving, and bespoke drawer.

<a href="https://vibefather.ai/templates/3d-custom-mechanical-watch-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/3d-custom-mechanical-watch-studio/25686135-a2e0-4c0a-b6ae-87be3c763341/webp.57d099a791.webp" width="100%" alt="3D Custom Mechanical Watch Studio — Three.js 3D Mechanical Watch Configurator built by Claude Opus 5.6 and GPT-6.3 Astra"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/3d-custom-mechanical-watch-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

3D Custom Mechanical Watch Studio is an interactive haute horlogerie storefront and real-time Three.js wristwatch configurator crafted in a dark editorial and industrial visual language. Centered above the fold is a procedural 3D PBR mechanical timepiece illuminated by studio softbox reflections, featuring an animated 4Hz sweeping seconds hand, curved anti-reflective sapphire crystal, knurled winding crown, and a transparent exhibition caseback revealing a spinning tungsten rotor, oscillating balance wheel, ruby bearings, and brass gear train. Collectors orbit freely or snap between Dial Front, Crown Profile, Exhibition Back, and Macro Escapement views while customizing case alloys (Brushed Grade-5 Titanium, 18K Warm Rose Gold, Bead-Blasted Ceramic Black), procedural dial textures (Sunburst Midnight Navy, Guilloche Warm Ivory, Smoked Forest Emerald), bezel profiles, strap materials, and live laser-engraved caseback rim inscriptions that update directly on the 3D mesh. An optional Web Audio toggle synthesizes a soft 28,800 vph mechanical escapement tick purely in code. Below the configurator stage, the storefront unfolds with an interactive Caliber technical blueprint, metallurgy finishing showcases that jump straight to matching 3D presets, and a four-stage atelier production overview. Every bespoke configuration calculates live pricing and saves persistently into a slide-over Commission Drawer with an offline downloadable specification card—zero external 3D models, zero HDRI CDNs, zero calendar years, and zero backend dependencies.

| | |
|---|---|
| Category | [E-commerce & Product Pages](../../README.md#e-commerce--product-pages) |
| Site type | [E-commerce](../../types/ecommerce.md), [Landing Page](../../types/landing-page.md) |
| Style | [Editorial](../../styles/editorial.md), [Dark](../../styles/dark.md), [Industrial](../../styles/industrial.md) |
| Effects | 3D / WebGL, Micro-interactions, Tactile Sound |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + three + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Claude Code, <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="13" height="13" alt=""></picture> [GPT-6.3 Astra](../../models/gpt-6-3-astra.md) in Codex |
| Access | Pro — brief, stack and variables are public; [full prompt with VibeFather Pro](https://vibefather.ai/templates/3d-custom-mechanical-watch-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/3d-custom-mechanical-watch-studio?case=25686135-a2e0-4c0a-b6ae-87be3c763341&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/3d-custom-mechanical-watch-studio/25686135-a2e0-4c0a-b6ae-87be3c763341/shot_desktop.3284923f42.webp" width="100%" alt="3D Custom Mechanical Watch Studio — Alpine Horology Atelier, built by Claude Opus 5.6 in Claude Code"></a><br>
<b>Alpine Horology Atelier</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Claude Code · <a href="https://vibefather.ai/templates/3d-custom-mechanical-watch-studio?case=25686135-a2e0-4c0a-b6ae-87be3c763341&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/3d-custom-mechanical-watch-studio?case=17b415c2-d91d-4d42-b94a-c0301fff4090&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/3d-custom-mechanical-watch-studio/17b415c2-d91d-4d42-b94a-c0301fff4090/shot_desktop.572be5eb6a.webp" width="100%" alt="3D Custom Mechanical Watch Studio — Nordic Instrument Watch Studio, built by GPT-6.3 Astra in Codex"></a><br>
<b>Nordic Instrument Watch Studio</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="12" height="12" alt=""></picture>&nbsp;GPT-6.3 Astra in Codex · <a href="https://vibefather.ai/templates/3d-custom-mechanical-watch-studio?case=17b415c2-d91d-4d42-b94a-c0301fff4090&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Horology maison name | Atelier Varenne |
| `[MODEL_NAME]` | Flagship timepiece reference | Chronométrie No. 04 |
| `[CALIBER]` | In-house movement caliber | AV-09 |
| `[ATELIER_CITY]` | Invented atelier locale | Val-de-Brie |
| `[DEFAULT_ENGRAVING]` | Default caseback engraving | POUR L'ÉTERNITÉ · NO. 04 |

## How to use it

1. Get the full prompt on the [template page](https://vibefather.ai/templates/3d-custom-mechanical-watch-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) (VibeFather Pro), or read the public part in [prompt.md](prompt.md).
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- An independent watchmaker: set BRAND to your atelier, CALIBER to your movement and DEFAULT_ENGRAVING to your standard inscription, then link the Commission Drawer to your enquiry inbox.
- A luxury e-commerce brand launching a flagship: set MODEL_NAME to the new reference, use the metallurgy showcases as preset entry points, and route saved commissions to your checkout.
- A bespoke hardware atelier: keep the dark industrial tone, swap the dial textures for your own material finishes and rewrite the atelier production stages to describe your workshop.
- A design studio pitching configurators to clients: change BRAND and ATELIER_CITY, then use the Macro Escapement view and Caliber blueprint as the centrepiece of your proposal demo.

## FAQ

### Can I use the 3D Custom Mechanical Watch Studio template for a client's watch brand?
The 3D Custom Mechanical Watch Studio template's prompt and DESIGN.md are free for personal, non-commercial use under CC BY-NC 4.0. Client work and any commercial use need VibeFather Pro, which also unlocks the full prompt and the demo source code. The template is a Pro template, so the brief, stack and variables are public while the complete prompt is reserved for Pro members.

### What can visitors actually customize on the 3D watch configurator?
Visitors to the 3D Custom Mechanical Watch Studio can switch between three case alloys (Brushed Grade-5 Titanium, 18K Warm Rose Gold and Bead-Blasted Ceramic Black), three procedural dial textures (Sunburst Midnight Navy, Guilloche Warm Ivory and Smoked Forest Emerald), bezel profiles and strap materials. They can also type a live laser-engraved inscription that appears on the exhibition caseback rim, and orbit or snap to Dial Front, Crown Profile, Exhibition Back and Macro Escapement views.

### Does the 3D watch configurator need external 3D models, HDRI files or a backend?
No. The 3D Custom Mechanical Watch Studio builds the entire timepiece procedurally with Three.js, including the dial textures, brushed metal roughness maps, tachymeter bezel numerals and the live caseback engraving ring, so there are no external GLTF models, HDRI files or texture requests. Pricing, saved commissions and the optional Web Audio escapement tick all run in the browser, with saved configurations kept in localStorage and no server code.

### How do I change the brand name, watch model and caliber shown on the site?
Set BRAND to your horology maison name, MODEL_NAME to your flagship reference, CALIBER to your movement designation, ATELIER_CITY to your atelier locale and DEFAULT_ENGRAVING to the initial caseback inscription. The 3D Custom Mechanical Watch Studio prompt keeps all copy in one content file, so after changing the variables you rewrite the headlines, paragraphs and labels to match your brand while the layout, colors and motion stay the same.

### Where do saved watch commissions go and what does the specification card include?
Every bespoke configuration in the 3D Custom Mechanical Watch Studio calculates live pricing and saves persistently into a slide-over Commission Drawer, stored in the browser with localStorage. From there visitors can download an offline specification card that records their chosen alloy, dial, bezel, strap and engraving. No payment processing or order database is included, so connect the drawer to your own ordering or enquiry process.

### How do I build a 3D custom mechanical watch studio website template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add 3d-custom-mechanical-watch-studio, replace [BRAND], [MODEL_NAME], [CALIBER] and [ATELIER_CITY] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the 3D Custom Mechanical Watch Studio website template demo?
The Alpine Horology Atelier case was built by Claude Opus 5.6 in Claude Code; the Nordic Instrument Watch Studio case was built by GPT-6.3 Astra in Codex. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the 3D Custom Mechanical Watch Studio website template use?
3D Custom Mechanical Watch Studio is a single-page website template tailored for selling online and product launches, built with React, Tailwind CSS and Three.js and 3d / webgl, micro-interactions and tactile sound. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the 3D Custom Mechanical Watch Studio website template free to use?
3D Custom Mechanical Watch Studio is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the 3D Custom Mechanical Watch Studio website template work on mobile?
Yes. Every 3D Custom Mechanical Watch Studio build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More E-commerce & Product Pages](../../README.md#e-commerce--product-pages) · [3D Custom Mechanical Watch Studio on VibeFather](https://vibefather.ai/templates/3d-custom-mechanical-watch-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
