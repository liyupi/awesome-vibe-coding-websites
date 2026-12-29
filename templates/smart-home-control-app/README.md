# Smart Home Control App <sup>PRO</sup>

> Dark frosted connected-home PWA with live lighting sliders, circular thermostat dial, and scenes.

<a href="https://vibefather.ai/templates/smart-home-control-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/smart-home-control-app/ca93c67d-0aff-4829-8ddc-fd85de297421/webp.a1946adca3.webp" width="100%" alt="Smart Home Control App — Dark Connected Smart Home Control PWA built by GLM-5.4 and Gemini 4 Neon"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/smart-home-control-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Smart Home Control App is a tactile, dark-slate connected home controller PWA engineered for real-time room control across phones, tablets, and desktops. Built with true three-breakpoint responsiveness and zero fake phone shells, mobile screens under 768px display a fixed bottom four-tab bar (Home, Rooms, Scenes, Energy) with horizontal room pills, while larger screens open into a persistent left navigation rail and an architectural bento dashboard. Residents control Living Room, Bedroom, Kitchen, and Studio devices directly: smooth brightness and color-temperature light sliders emit live ambient warm-amber (#FBBF24) to cool-cyan (#38BDF8) glow feedback on each card, while an interactive circular SVG thermostat dial lets users drag or step target temperature across Eco, Heat, and Cool climate modes. One-tap automation Scenes—Morning, Focus, Cinema, and Sleep—cascade coordinated state changes across lights, smart locks, motorized blinds, and climate simultaneously. An Energy view visualizes real-time-feeling hourly kilowatt draw in an interactive SVG area chart paired with per-room load breakdown, and every toggle persists cleanly in localStorage. Customize the home brand, residence name, resident greeting, and climate unit inside src/content.ts.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../categories/saas-ai-apps.md) |
| Site type | [Mobile App](../../types/mobile-app.md) |
| Style | [Dark](../../styles/dark.md), [Bento Grid](../../styles/bento.md), [Glass](../../styles/glass.md) |
| Effects | Micro-interactions, Page Transitions |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 1 |
| Built with | <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/zcode.svg"><img src="https://vibefather.ai/icons/tools/zcode.svg" width="13" height="13" alt=""></picture> [GLM-5.4](../../models/glm-5-4.md) in ZCode, <img src="https://vibefather.ai/icons/tools/gemini.svg" width="13" height="13" alt=""> [Gemini 4 Neon](../../models/gemini-4-neon.md) in Antigravity |
| Access | Pro — brief, stack and variables are public; [full prompt & source with VibeFather Pro](https://vibefather.ai/templates/smart-home-control-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/smart-home-control-app?case=ca93c67d-0aff-4829-8ddc-fd85de297421&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/smart-home-control-app/ca93c67d-0aff-4829-8ddc-fd85de297421/shot_desktop.be62ee32bb.webp" width="100%" alt="Smart Home Control App — Coastal timber cabin home automation, built by GLM-5.4 in ZCode"></a><br>
<b>Coastal timber cabin home automation</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/zcode.svg"><img src="https://vibefather.ai/icons/tools/zcode.svg" width="12" height="12" alt=""></picture>&nbsp;GLM-5.4 in ZCode · <a href="https://vibefather.ai/templates/smart-home-control-app?case=ca93c67d-0aff-4829-8ddc-fd85de297421&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/smart-home-control-app?case=ce8adbe3-08d5-491b-a87c-0d63812d7638&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/smart-home-control-app/ce8adbe3-08d5-491b-a87c-0d63812d7638/shot_desktop.e21a44f987.webp" width="100%" alt="Smart Home Control App — Connected loft smart home controller, built by Gemini 4 Neon in Antigravity"></a><br>
<b>Connected loft smart home controller</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/gemini.svg" width="12" height="12" alt="">&nbsp;Gemini 4 Neon in Antigravity · <a href="https://vibefather.ai/templates/smart-home-control-app?case=ce8adbe3-08d5-491b-a87c-0d63812d7638&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Smart home app name | LumaNest |
| `[HOME_NAME]` | Residence name | Alder Ridge Loft |
| `[RESIDENT_NAME]` | Resident greeting name | Marcus Vance |
| `[DEFAULT_TEMP]` | Initial thermostat setpoint | 71°F |
| `[AIR_QUALITY]` | Indoor air quality badge | AQI 18 · Pure |

## How to use it

1. Get the full prompt on the [template page](https://vibefather.ai/templates/smart-home-control-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) (VibeFather Pro), or read the public part in [prompt.md](prompt.md).
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A boutique hotel group: set the brand and residence name per suite, rename the four rooms to your suite types and relabel the scenes as guest presets.
- An IoT hardware startup: keep the thermostat dial and light sliders, swap the energy chart labels for your own device metrics and use the app as a product demo.
- A smart-home installer: set the residence name to each client property, adjust the default temperature and air quality badge per install, and walk clients through scenes.
- An interior design studio: rebrand with your studio name, rename rooms to project spaces and use the lighting sliders to present warm and cool schemes to clients.

## FAQ

### What can I actually control in the Smart Home Control App template?
The Smart Home Control App template controls lights, climate, smart locks and motorized blinds across four rooms: Living Room, Bedroom, Kitchen and Studio. Light sliders adjust brightness and color temperature with live warm-amber to cool-cyan glow on each card, the circular thermostat dial steps through Eco, Heat and Cool modes, and one-tap Scenes cascade changes across every device at once.

### How do I change the home name, resident greeting and thermostat default?
Edit the content file that holds the template copy: set the brand name, residence name, resident greeting, default thermostat setpoint and air quality badge to your own values, then rewrite the headlines and labels to match. The Smart Home Control App template keeps all copy in one content file so you can swap it without touching the layout or components.

### Does the Smart Home Control App save my device settings after a refresh?
Yes. Every light, lock, blind and scene change in the Smart Home Control App template persists in localStorage, so toggles and slider positions survive a page refresh. The template has no backend and no external APIs, which means the saved state lives in that browser only and is not shared between devices or visitors.

### Can I use the Smart Home Control App template for a client project?
The Smart Home Control App template is a Pro template, so commercial and client work needs Pro. Pro members see the full prompt and get the demo source code. The published brief, stack and variables are visible to everyone, and every DESIGN.md is free for personal, non-commercial use under CC BY-NC 4.0.

### Can I run the Smart Home Control App prompt in Claude Code or Cursor?
Yes. The Smart Home Control App prompt is plain build instructions, so you can paste it into Claude Code, Codex, Cursor, Windsurf, GitHub Copilot, Gemini CLI or any other coding agent. The two live demos were built by Gemini 4 Neon in Antigravity and GLM-5.4 in ZCode, and you can compare those runs on the site.

### How do I build a smart home control app template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add smart-home-control-app, replace [BRAND], [HOME_NAME], [RESIDENT_NAME] and [DEFAULT_TEMP] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the Smart Home Control App template demo?
The Coastal timber cabin home automation case was built by GLM-5.4 in ZCode; the Connected loft smart home controller case was built by Gemini 4 Neon in Antigravity. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the Smart Home Control App template use?
Smart Home Control App is a single-page website template tailored for data & metrics and fun & play, built with React and Tailwind CSS and micro-interactions and page transitions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the Smart Home Control App template free to use?
Smart Home Control App is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the Smart Home Control App template work on mobile?
Yes. Every Smart Home Control App build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All assets](../../README.md) · [More SaaS, AI & App Sites](../../categories/saas-ai-apps.md) · [Smart Home Control App on VibeFather](https://vibefather.ai/templates/smart-home-control-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
