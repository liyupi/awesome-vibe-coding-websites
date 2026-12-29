# Coastal Tide Swell Planner App <sup>PRO</sup>

> Zero-bezel nautical daylight coastal tide and swell PWA with scrubbable harmonic tide curve, moon-phase dial, and offline break log.

<a href="https://vibefather.ai/templates/coastal-tide-swell-planner-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/coastal-tide-swell-planner-app/4086720e-9916-4971-9b14-2711ff45057a/webp.b0666b4471.webp" width="100%" alt="Coastal Tide Swell Planner App — Zero-Bezel Coastal Tide &amp; Swell PWA built by Gemini 4 Neon"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/coastal-tide-swell-planner-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

A serene, ultra-legible zero-bezel nautical daylight mobile PWA designed for coastal surfers, sea kayakers, tidal foragers, and cold-water swimmers. Framed cleanly at mobile width (`max-w-[430px]` centered on quiet chalk-sand on desktop, true edge-to-edge on `390×844` mobile — zero fake phone bezels or notches!), it renders a **touch-scrubbable 24-hour Harmonic Sinusoidal Tide Curve SVG** (`M2/S2` tidal curve with live water height in `m` or `ft`, rising/falling flow rate, High/Low slack markers, and dawn/dusk golden bands). Pair tidal timing with a live **Swell & Offshore Wind Quality Scorecard** (primary swell period, directional compass arrow, wind speed, water temp, Optimal Window pill), a **Lunar Spring/Neap Coefficient Dial**, **6 Fictional Coastal Breaks**, and an offline `localStorage` **Coastal Session Log**.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../categories/saas-ai-apps.md) |
| Site type | [Mobile App](../../types/mobile-app.md) |
| Style | [Minimal](../../styles/minimal.md), [Daylight](../../styles/daylight.md), [Editorial](../../styles/editorial.md) |
| Effects | SVG Data Viz, Offline PWA |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/gemini.svg" width="13" height="13" alt=""> [Gemini 4 Neon](../../models/gemini-4-neon.md) in Antigravity |
| Access | Pro — brief, stack and variables are public; [full prompt & source with VibeFather Pro](https://vibefather.ai/templates/coastal-tide-swell-planner-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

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

- A surf school on a named beach: set the brand and default break to your beach, then rewrite the six breaks as your lesson spots and link the session log to your booking page.
- A sea-kayak guiding outfit: keep the tide curve and slack markers, rename the swell scorecard to paddling conditions, and set the coast subtitle to your launch point.
- A tidal foraging or wild-swimming group: swap the break names for your coves, keep the lunar spring and neap dial, and use the session log for trip notes.
- A harbour sailing club: replace the surf-focused scorecard labels with wind and tide windows for dinghy launches, and set the default region to your harbour coordinates.

## FAQ

### How does the scrubbable tide curve work in the Coastal Tide Swell Planner App?
The Coastal Tide Swell Planner App draws a harmonic tide curve for a full day as an SVG built from two cosine terms, so the line rises and falls like a real coast. You drag a finger or pointer along it to read the water height in metres or feet at any minute, plus whether the tide is rising or falling, the flow rate, and the high and low slack markers.

### What does the swell and offshore wind scorecard tell me?
The scorecard in the Coastal Tide Swell Planner App pairs the tide window with primary swell period, a directional compass arrow, wind speed and water temperature, then shows an Optimal Window pill for the cleanest stretch of the day. It is a single glance at whether the surf, swim or paddle lines up with the tide rather than four separate checks.

### Can I use the Coastal Tide Swell Planner App for sea kayaking or cold-water swimming, not just surfing?
Yes. The Coastal Tide Swell Planner App was written for surfers, sea kayakers, tidal foragers and cold-water swimmers, so the tide height, rising or falling state and slack markers carry the planning weight. You can rename the breaks and the brand to your own stretch of coast and keep the same layout, curve and session log.

### How do I change the coastal breaks and default location in this template?
Set the brand, default break and coast subtitle in the content file, then rewrite the six fictional coastal breaks with your own spots and their harmonic curve values. The tide curve, compass scorecard and lunar dial read from those entries, so every label and headline that mentions the default break should be rewritten to match.

### Does the Coastal Tide Swell Planner App save sessions without a connection?
The Coastal Session Log stores entries in the browser's local storage, so notes and favourites stay on the device and remain readable offline. There is no backend and no external API, which means nothing syncs between devices and clearing browser data removes the log. The tide and swell figures are computed in the app rather than fetched.

### How do I build a coastal tide swell planner app template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add coastal-tide-swell-planner-app, replace [BRAND], [DEFAULT_BREAK] and [DEFAULT_REGION] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the Coastal Tide Swell Planner App template demo?
The TideGlass — Coastal Tide & Swell Planner PWA case was built by Gemini 4 Neon in Antigravity. Each build used the published prompt with nothing added.

### What tech stack and pages does the Coastal Tide Swell Planner App template use?
Coastal Tide Swell Planner App is a single-page website template tailored for outdoors and utility, built with React, Tailwind CSS and Vite and svg data viz and offline pwa. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the Coastal Tide Swell Planner App template free to use?
Coastal Tide Swell Planner App is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the Coastal Tide Swell Planner App template work on mobile?
Yes. Every Coastal Tide Swell Planner App build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All assets](../../README.md) · [More SaaS, AI & App Sites](../../categories/saas-ai-apps.md) · [Coastal Tide Swell Planner App on VibeFather](https://vibefather.ai/templates/coastal-tide-swell-planner-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
