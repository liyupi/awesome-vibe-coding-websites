# 3D Exhibition Booth Configurator <sup>PRO</sup>

> Parametric 3D trade-show booth designer with modular backlit walls, kiosks, sightlines, power/BOM quote and floor spec PNG.

<a href="https://vibefather.ai/templates/3d-exhibition-booth-configurator?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/3d-exhibition-booth-configurator/b357a222-afda-476d-af99-10abbc3493e6/webp.92454d1ca1.webp" width="100%" alt="3D Exhibition Booth Configurator — Parametric 3D Trade Show Booth Designer built by Claude Fable 5.2"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/3d-exhibition-booth-configurator?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文译文](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md)

A parametric Three.js 3D trade-show exhibition booth and conference stand configurator crafted for B2B startups, event marketers, and spatial design studios. Switch instantaneously among four standard convention footprints (3x3m Inline, 6x3m Linear, 6x6m Island, 4x4m Corner), toggle architectural modules in real time (backlit tension brand wall with live editable CanvasTexture headline & tagline, reception demo counter, overhead hanging rig, twin 4K demo kiosks, lounge seating pod, illuminated product plinth, warm timber louver fins), customize flooring and brand accent palettes, overlay meter dimensions and visitor sightlines, calculate build/rental BOM and electrical load (kW), and export a crisp 3D render + 2D top-down floor spec sheet PNG offline.

| | |
|---|---|
| Category | [E-commerce & Product Pages](../../README.md#e-commerce--product-pages) |
| Site type | [Event](../../types/event.md), [E-commerce](../../types/ecommerce.md) |
| Style | [Minimal](../../styles/minimal.md), [Swiss](../../styles/swiss.md) |
| Effects | 3D / WebGL, Micro-interactions |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + three + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Fable 5.2](../../models/claude-fable-5-2.md) in Claude Code |
| Access | Pro — brief, stack and variables are public; [full prompt with VibeFather Pro](https://vibefather.ai/templates/3d-exhibition-booth-configurator?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/3d-exhibition-booth-configurator?case=b357a222-afda-476d-af99-10abbc3493e6&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/3d-exhibition-booth-configurator/b357a222-afda-476d-af99-10abbc3493e6/shot_desktop.a8fe69634b.webp" width="100%" alt="3D Exhibition Booth Configurator — Standform — Hall B Pavilion, built by Claude Fable 5.2 in Claude Code"></a><br>
<b>Standform — Hall B Pavilion</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Fable 5.2 in Claude Code · <a href="https://vibefather.ai/templates/3d-exhibition-booth-configurator?case=b357a222-afda-476d-af99-10abbc3493e6&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Booth studio platform name | Standform |
| `[EXHIBITOR_NAME]` | Exhibitor brand headline on 3D wall | VERIDIAN LABS |
| `[WALL_TAGLINE]` | Booth wall subtitle | Next-Gen Spatial Robotics · Booth 412 |
| `[CITY]` | Exhibition fabrication city | Frankfurt |

## How to use it

1. Get the full prompt on the [template page](https://vibefather.ai/templates/3d-exhibition-booth-configurator?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) (VibeFather Pro), or read the public part in [prompt.md](prompt.md).
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A B2B SaaS startup heading to a conference: set the exhibitor headline to your product name, the wall tagline to your booth number, and enable the twin 4K demo kiosks for live product walkthroughs.
- An exhibition fabrication studio pitching clients: keep the booth studio name as your own, plan each client stand in a different footprint, and export the floor spec sheet as the proposal attachment.
- A hardware company launching a device: switch on the illuminated product plinth and dramatic spotlight lighting, then set the brand accent to your product colour for the backlit wall.
- An event marketer comparing venue options: set the city to the show you are attending, toggle the lounge seating pod and hanging rig on and off, and compare the kW load and BOM before booking.

## FAQ

### How do I change the exhibitor name and tagline on the 3D backlit booth wall?
The 3D Exhibition Booth Configurator renders the backlit tension-fabric brand wall from two variables: the exhibitor headline, default VERIDIAN LABS, and the wall tagline, default Next-Gen Spatial Robotics · Booth 412. Replace those values in the content file and the headline redraws live on the glowing wall and on the hanging rig signage, using whichever brand accent colour you pick.

### What booth footprints and modules can I plan with this template?
The 3D Exhibition Booth Configurator offers four convention footprints: 3x3m Inline, 6x3m Linear, 6x6m Island and 4x4m Corner. On top of the footprint you toggle seven modular components: Backlit Brand Wall, Reception Demo Counter, Hanging Overhead Rig, Twin 4K Demo Kiosks, Lounge Seating Pod, Illuminated Product Plinth and Architectural Timber Louver Wall. Each module carries its own build or rental cost and electrical rating.

### Can the configurator show build costs and power load for a trade-show stand?
Yes. The 3D Exhibition Booth Configurator keeps an itemized bill of materials for build and rental alongside a running electrical load in kW that updates as you switch modules on and off. That makes it a planning tool rather than a picture: you can see how adding the twin demo kiosks or the illuminated plinth changes both the budget line and the power you need to order from the venue.

### How does the exported floor spec sheet work, and can I use it offline?
The 3D Exhibition Booth Configurator exports a 2400x1350 PNG that combines the captured 3D booth perspective with a vector-drawn 2D top-down floor layout, a meter grid, aisle clearance arrows, the electrical kW summary and the itemized BOM table. The export is generated in the browser with no backend or external API, so it works offline and you can hand the file straight to a fabricator.

### How do I adapt the booth configurator for a different brand or exhibition city?
Change the booth studio name, exhibitor headline, wall tagline and exhibition city in the single content file, then rewrite the surrounding copy for your brand. The 3D Exhibition Booth Configurator also lets you swap floor finishes and brand accent colours, and switch between Hall Ambient and Dramatic Spotlight lighting, so the same booth shell can present a hardware startup or a spatial design studio.

### How do I build a 3D exhibition booth configurator website template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add 3d-exhibition-booth-configurator, replace [BRAND], [EXHIBITOR_NAME], [WALL_TAGLINE] and [CITY] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the 3D Exhibition Booth Configurator website template demo?
The Standform — Hall B Pavilion case was built by Claude Fable 5.2 in Claude Code. Each build used the published prompt with nothing added.

### What tech stack and pages does the 3D Exhibition Booth Configurator website template use?
3D Exhibition Booth Configurator is a single-page website template tailored for lead generation and product launches, built with Three.js, Tailwind CSS and React and 3d / webgl and micro-interactions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the 3D Exhibition Booth Configurator website template free to use?
3D Exhibition Booth Configurator is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the 3D Exhibition Booth Configurator website template work on mobile?
Yes. Every 3D Exhibition Booth Configurator build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More E-commerce & Product Pages](../../README.md#e-commerce--product-pages) · [3D Exhibition Booth Configurator on VibeFather](https://vibefather.ai/templates/3d-exhibition-booth-configurator?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
