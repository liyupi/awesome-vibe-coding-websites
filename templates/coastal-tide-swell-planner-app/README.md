# Coastal Tide Swell Planner App <sup>PRO</sup>

> Zero-bezel nautical daylight coastal tide and swell PWA with scrubbable harmonic tide curve, moon-phase dial, and offline break log.

<a href="https://vibefather.ai/templates/coastal-tide-swell-planner-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/coastal-tide-swell-planner-app/4086720e-9916-4971-9b14-2711ff45057a/webp.b0666b4471.webp" width="100%" alt="Coastal Tide Swell Planner App — Zero-Bezel Coastal Tide &amp; Swell PWA built by Gemini 4 Neon"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/coastal-tide-swell-planner-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文译文](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md)

A serene, ultra-legible zero-bezel nautical daylight mobile PWA designed for coastal surfers, sea kayakers, tidal foragers, and cold-water swimmers. Framed cleanly at mobile width (`max-w-[430px]` centered on quiet chalk-sand on desktop, true edge-to-edge on `390×844` mobile — zero fake phone bezels or notches!), it renders a **touch-scrubbable 24-hour Harmonic Sinusoidal Tide Curve SVG** (`M2/S2` tidal curve with live water height in `m` or `ft`, rising/falling flow rate, High/Low slack markers, and dawn/dusk golden bands). Pair tidal timing with a live **Swell & Offshore Wind Quality Scorecard** (primary swell period, directional compass arrow, wind speed, water temp, Optimal Window pill), a **Lunar Spring/Neap Coefficient Dial**, **6 Fictional Coastal Breaks**, and an offline `localStorage` **Coastal Session Log**.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) |
| Site type | [Mobile App](../../types/mobile-app.md) |
| Style | [Editorial](../../styles/editorial.md), [Minimal](../../styles/minimal.md), [Daylight](../../styles/daylight.md) |
| Effects | SVG Data Viz, Offline PWA |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/gemini.svg" width="13" height="13" alt=""> [Gemini 4 Neon](../../models/gemini-4-neon.md) in Antigravity |
| Access | Pro — brief, stack and variables are public; [full prompt with VibeFather Pro](https://vibefather.ai/templates/coastal-tide-swell-planner-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/coastal-tide-swell-planner-app?case=4086720e-9916-4971-9b14-2711ff45057a&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/coastal-tide-swell-planner-app/4086720e-9916-4971-9b14-2711ff45057a/shot_desktop.bbf1a6386c.webp" width="100%" alt="Coastal Tide Swell Planner App — TideGlass — Coastal Tide &amp; Swell Planner PWA, built by Gemini 4 Neon in Antigravity"></a><br>
<b>TideGlass — Coastal Tide &amp; Swell Planner PWA</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/gemini.svg" width="12" height="12" alt="">&nbsp;Gemini 4 Neon in Antigravity · <a href="https://vibefather.ai/templates/coastal-tide-swell-planner-app?case=4086720e-9916-4971-9b14-2711ff45057a&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Coastal tide planner app name | TideGlass |
| `[DEFAULT_BREAK]` | Default coastal spot name | Driftwood Cove |
| `[DEFAULT_REGION]` | Coastal coordinates subtitle | West Headland · 43.8°N |

## How to use it

1. Get the full prompt on the [template page](https://vibefather.ai/templates/coastal-tide-swell-planner-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) (VibeFather Pro), or read the public part in [prompt.md](prompt.md).
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A surf school on a named beach: set BRAND to the school, DEFAULT_BREAK to your main break, and rewrite the Optimal Window copy around lesson times.
- A sea kayak guiding company: keep the tide curve and compass, replace the swell scorecard labels with paddling windows and swap the break list for launch points.
- A cold-water swim club: set DEFAULT_REGION to your bay, use the water temperature and lunar dial as the daily briefing, and log swims in the session notes.
- A tidal foraging guide: rename the six breaks to flat and rockpool spots, keep the m/ft toggle, and use the session log for catch notes.

## FAQ

### How does the scrubbable tide curve in the Coastal Tide Swell Planner App work?
The Coastal Tide Swell Planner App renders a 24-hour harmonic tide curve as an SVG built from two cosine terms, so the line rises and falls like a real tidal day. You drag a pointer or finger along the curve to read the water height in metres or feet at that minute, whether the tide is rising or falling and at what rate, plus the High and Low slack markers and the dawn and dusk golden bands.

### Can I change the breaks, brand name and coast in the Coastal Tide Swell Planner App?
Yes. The Coastal Tide Swell Planner App prompt exposes three variables: BRAND for the app name, DEFAULT_BREAK for the spot loaded first, and DEFAULT_REGION for the coordinate subtitle. The six fictional coastal breaks and all headlines sit in one content file, so you replace the default names with your own breaks and rewrite the copy to match, keeping the layout, colours and motion as described.

### Does the Coastal Tide Swell Planner App save sessions without a signal?
The Coastal Tide Swell Planner App stores its coastal session log in the browser's localStorage, so notes and favourites stay on the device without a backend or external API. That suits a headland or beach with weak reception. The tide and swell figures are computed locally from deterministic harmonic curves rather than fetched live, so nothing breaks when the connection drops.

### What is the swell and wind scorecard in the Coastal Tide Swell Planner App?
The Coastal Tide Swell Planner App pairs the tide curve with a swell and offshore wind quality scorecard showing primary swell period, a directional compass arrow, wind speed, water temperature and an Optimal Window pill for the cleanest stretch of the day. A lunar spring and neap coefficient dial sits alongside it, so you can judge tide range against the moon phase before picking a window.

### Can I use the Coastal Tide Swell Planner App for a client project or a surf shop?
The Coastal Tide Swell Planner App is a Pro template. Pro members see the full prompt, stack and variables publicly and get the demo source code, and commercial or client use needs Pro. Free templates' prompts and every DESIGN.md are free for personal, non-commercial use under CC BY-NC 4.0. The demo was built with Gemini 4 Neon in Antigravity, and you can rebuild it in Claude Code, Codex, Cursor or Windsurf.

### How do I build a coastal tide swell planner app template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add coastal-tide-swell-planner-app, replace [BRAND], [DEFAULT_BREAK] and [DEFAULT_REGION] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the Coastal Tide Swell Planner App template demo?
The TideGlass — Coastal Tide & Swell Planner PWA case was built by Gemini 4 Neon in Antigravity. Each build used the published prompt with nothing added.

### What tech stack and pages does the Coastal Tide Swell Planner App template use?
Coastal Tide Swell Planner App is a single-page website template tailored for utility and outdoors, built with Tailwind CSS, React and Vite and svg data viz and offline pwa. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the Coastal Tide Swell Planner App template free to use?
Coastal Tide Swell Planner App is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the Coastal Tide Swell Planner App template work on mobile?
Yes. Every Coastal Tide Swell Planner App build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) · [Coastal Tide Swell Planner App on VibeFather](https://vibefather.ai/templates/coastal-tide-swell-planner-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
