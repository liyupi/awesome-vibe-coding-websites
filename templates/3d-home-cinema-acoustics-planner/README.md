# 3D Home Cinema Acoustics Planner <sup>PRO</sup>

> Three.js architectural home theater and acoustic room studio with 7.1.4/9.2.6 speaker cones, viewing sightlines, 6-band RT60 and BOM export.

<a href="https://vibefather.ai/templates/3d-home-cinema-acoustics-planner?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/3d-home-cinema-acoustics-planner/2225ac01-c151-46d5-994e-38c30ea4ea9e/webp.ab3e254069.webp" width="100%" alt="3D Home Cinema Acoustics Planner — 3D Home Theater &amp; RT60 Acoustics Studio built by GPT-6.3 Astra"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/3d-home-cinema-acoustics-planner?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

An architectural home cinema and acoustic engineering studio pairing a procedural Three.js screening room with real Sabine/Eyring reverberation modeling and SMPTE viewing-angle geometry. Opens in warm pre-show lighting showcasing fluted walnut acoustic diffusers, tiered leather cinema seating, corner bass traps, and translucent 3D overhead speaker dispersion cones. Designers adjust room length, width, and ceiling height, switch between 5.1.2, 7.1.4, and 9.2.6 speaker arrays, toggle 3D sound-coverage cones, first-reflection bounce rays, and viewing-angle sightlines, tune acoustic panel treatments while watching a live 6-band RT60 octave curve and low-frequency room-mode analyzer converge on target studio decay, and export 2x renders, 2D acoustic plans, and AV integrator BOM spec sheets offline.

| | |
|---|---|
| Category | [Interactive Explainers & Slides](../../README.md#interactive-explainers--slides) |
| Site type | [Dashboard](../../types/dashboard.md), [Interactive Explainer](../../types/explainer.md) |
| Style | [Luxury](../../styles/luxury.md), [Dark](../../styles/dark.md), [Editorial](../../styles/editorial.md) |
| Effects | 3D / WebGL, Micro-interactions |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + three + lucide-react |
| Pages | 1 |
| Built with | <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="13" height="13" alt=""></picture> [GPT-6.3 Astra](../../models/gpt-6-3-astra.md) in Codex |
| Access | Pro — brief, stack and variables are public; [full prompt with VibeFather Pro](https://vibefather.ai/templates/3d-home-cinema-acoustics-planner?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/3d-home-cinema-acoustics-planner?case=2225ac01-c151-46d5-994e-38c30ea4ea9e&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/3d-home-cinema-acoustics-planner/2225ac01-c151-46d5-994e-38c30ea4ea9e/shot_desktop.9ce6ac91ea.webp" width="100%" alt="3D Home Cinema Acoustics Planner — KinoArch — 9.2.6 Reference Studio Suite, built by GPT-6.3 Astra in Codex"></a><br>
<b>KinoArch — 9.2.6 Reference Studio Suite</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="12" height="12" alt=""></picture>&nbsp;GPT-6.3 Astra in Codex · <a href="https://vibefather.ai/templates/3d-home-cinema-acoustics-planner?case=2225ac01-c151-46d5-994e-38c30ea4ea9e&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Cinema studio brand | Auralis Cinema |
| `[ROOM_NAME]` | Default room title | Walnut Screening Suite |
| `[ARRAY_SPEC]` | Speaker configuration badge | 7.1.4 Overhead Array |
| `[CURRENCY]` | AV BOM currency | USD |

## How to use it

1. Get the full prompt on the [template page](https://vibefather.ai/templates/3d-home-cinema-acoustics-planner?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) (VibeFather Pro), or read the public part in [prompt.md](prompt.md).
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A residential AV integrator: set BRAND to your firm, ROOM_NAME to the client's room, and export the BOM and integrator proposal as the quote.
- An acoustic consultancy: keep the RT60 curve and bass trap controls, swap the presets for the rooms you assess most, and lead with the 2D plan SVG.
- A luxury home builder: set CURRENCY to your market, adjust the finish schemes to your material palette and show the 3D render alongside the sightline elevation.
- An audiophile planning a private screening room: set ROOM_NAME to your room, tune wall absorption and corner bass traps until the RT60 curve sits in the target corridor.

## FAQ

### How does the 3D Home Cinema Acoustics Planner calculate RT60 reverb time?
The 3D Home Cinema Acoustics Planner uses Sabine and Eyring equations with real absorption coefficients for walnut diffusers, fiberglass absorbers, velvet, carpet and drywall. It plots a 6-band RT60 curve across 125Hz, 250Hz, 500Hz, 1kHz, 2kHz and 4kHz against a shaded target cinema corridor, so changing wall absorption panel percentage, corner bass traps, ceiling cloud diffusers or acoustic carpet visibly moves the curve.

### Can I use the 3D Home Cinema Acoustics Planner to produce an AV integrator spec sheet?
Yes. The 3D Home Cinema Acoustics Planner exports an itemized AV and acoustic millwork bill of materials in your chosen currency, a 2D acoustic plan and sightline elevation as SVG, a 2x studio render PNG, a JSON project save, and a print-ready integrator proposal. Everything exports offline, so you can hand a client a spec sheet without a server or account.

### What speaker arrays and viewing geometry does the 3D Home Cinema Acoustics Planner model?
The 3D Home Cinema Acoustics Planner switches between 5.1.2, 7.1.4 and 9.2.6 arrays, with tower LCR speakers, dual or quad subwoofers, surround and rear dipole monitors and ceiling height channels. It draws translucent 3D speaker dispersion cones, first-reflection wall bounce rays and SMPTE 36 to 45 degree horizontal and vertical sightlines from the reference sweet-spot seat.

### How do I adapt the 3D Home Cinema Acoustics Planner to my own cinema design studio?
Set the BRAND variable to your studio name, ROOM_NAME to your default screening suite, ARRAY_SPEC to your usual channel layout and CURRENCY to your billing currency. Then rewrite the headlines and labels in the content file to match, and replace the four room presets with the configurations you most often quote, such as a compact apartment room or a dual-row estate screening room.

### Can I use the 3D Home Cinema Acoustics Planner for client projects?
The 3D Home Cinema Acoustics Planner is a Pro template. Its brief, stack and variables are public, the full prompt and demo source code come with Pro membership, and commercial or client use requires Pro. Free templates on VibeFather are licensed for personal, non-commercial use only, so a paid integrator project needs the Pro license.

### How do I build a 3D home cinema acoustics planner website template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add 3d-home-cinema-acoustics-planner, replace [BRAND], [ROOM_NAME], [ARRAY_SPEC] and [CURRENCY] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the 3D Home Cinema Acoustics Planner website template demo?
The KinoArch — 9.2.6 Reference Studio Suite case was built by GPT-6.3 Astra in Codex. Each build used the published prompt with nothing added.

### What tech stack and pages does the 3D Home Cinema Acoustics Planner website template use?
3D Home Cinema Acoustics Planner is a single-page website template tailored for selling online and showcasing work, built with React, Tailwind CSS and Three.js and 3d / webgl and micro-interactions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the 3D Home Cinema Acoustics Planner website template free to use?
3D Home Cinema Acoustics Planner is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the 3D Home Cinema Acoustics Planner website template work on mobile?
Yes. Every 3D Home Cinema Acoustics Planner build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More Interactive Explainers & Slides](../../README.md#interactive-explainers--slides) · [3D Home Cinema Acoustics Planner on VibeFather](https://vibefather.ai/templates/3d-home-cinema-acoustics-planner?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
