# Scuba & Freedive Logbook Mini-App <sup>PRO</sup>

> Ocean-grade scuba and freedive logbook with scrubbable SVG depth telemetry, SAC calculator, and reef map.

<a href="https://vibefather.ai/templates/scuba-freedive-logbook-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/scuba-freedive-logbook-mini-app/486a8345-2ad9-4693-aaff-a0fb63ad7828/webp.a70bb4a431.webp" width="100%" alt="Scuba &amp; Freedive Logbook Mini-App — Dark Ocean Dive Logbook &amp; Telemetry Web App built by GPT-6.3 Astra"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/scuba-freedive-logbook-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Scuba & Freedive Logbook Mini-App is a responsive, mobile-first marine telemetry web application built for recreational divers, freedivers, dive masters, and developers building tactile data-rich web apps. Set against a deep abyssal navy canvas accented with bioluminescent cyan depth curves, thermocline amber temperature traces, kelp emerald tank pressure gauges, and reef coral reserve warnings, the interface behaves like a genuine dive instrument across phone, tablet, and desktop viewports without wrapping the screen in a fake phone bezel. On compact screens it docks a five-destination bottom tab bar with touch-friendly hit targets and slide-up sheets; on tablet and desktop it expands into a left navigation rail paired with a spacious split telemetry workspace. The home screen opens directly on an interactive multi-axis SVG dive profile where users scrub pointer, touch, or playback timelines to inspect synchronized depth, ambient pressure, water temperature, tank gas consumption, safety-stop ceilings, and marine sighting pins. Dedicated views add a procedural SVG bathymetric reef dive-site map with visibility and current filters, an engineering workbench for SAC/RMV air consumption, wetsuit ballast weight, and Nitrox MOD/EAD planning, a collectible marine wildlife field guide with custom layered SVG species badges, and a diver credentials view with tactile buddy endorsement stamps. All seed dives, sites, species, and copy live in a single src/content.ts module, mutations persist automatically to localStorage, and divers can export their full logbook as JSON or CSV offline. Swap the five template variables to tailor the brand, diver profile, home sea region, and certification specialty in minutes.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../categories/saas-ai-apps.md) |
| Site type | [Mobile App](../../types/mobile-app.md), [Dashboard](../../types/dashboard.md) |
| Style | [Dark](../../styles/dark.md), [Cinematic](../../styles/cinematic.md), [Minimal](../../styles/minimal.md) |
| Effects | Micro-interactions, Generative / Canvas, Tactile Sound |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 5 |
| Built with | <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="13" height="13" alt=""></picture> [GPT-6.3 Astra](../../models/gpt-6-3-astra.md) in Codex |
| Access | Pro — brief, stack and variables are public; [full prompt & source with VibeFather Pro](https://vibefather.ai/templates/scuba-freedive-logbook-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/scuba-freedive-logbook-mini-app?case=486a8345-2ad9-4693-aaff-a0fb63ad7828&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/scuba-freedive-logbook-mini-app/486a8345-2ad9-4693-aaff-a0fb63ad7828/shot_desktop.c3c7002dde.webp" width="100%" alt="Scuba &amp; Freedive Logbook Mini-App — Tropical Reef Dive Log, built by GPT-6.3 Astra in Codex"></a><br>
<b>Tropical Reef Dive Log</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="12" height="12" alt=""></picture>&nbsp;GPT-6.3 Astra in Codex · <a href="https://vibefather.ai/templates/scuba-freedive-logbook-mini-app?case=486a8345-2ad9-4693-aaff-a0fb63ad7828&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | App brand name | Pelagic Log |
| `[BRAND_SLUG]` | Lowercase identifier slug | pelagic-log |
| `[DIVER_NAME]` | Primary diver display name | Nadia Solis |
| `[HOME_SEA]` | Home diving region | Coral Sea Atolls |
| `[CERT_LEVEL]` | Diver specialty title | Deep & Nitrox Specialty |

## How to use it

1. Get the full prompt on the [template page](https://vibefather.ai/templates/scuba-freedive-logbook-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) (VibeFather Pro), or read the public part in [prompt.md](prompt.md).
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A dive center: set [BRAND] to the shop name, [HOME_SEA] to your local coast, and swap the seed dives for your instructors' recent trips.
- A freediving club: change [CERT_LEVEL] to your club's depth rating and trim the seed logbook to apnea sessions with breath-hold notes.
- A marine naturalist: keep the wildlife field guide and reef map, replace the seed species badges with the sightings common to your home reef.
- A dive travel operator: set [HOME_SEA] to your destination atolls and use the reef site map and export files as a trip preview for guests.

## FAQ

### Can I use the Scuba & Freedive Logbook Mini-App for a dive shop or client project?
Commercial and client use of the Scuba & Freedive Logbook Mini-App requires a Pro membership. Pro gives you the full prompt, the source code of the demo, and the right to adapt the logbook for a paying client, such as a dive center or a marine guide. The brief, stack and variables are visible to everyone, and every DESIGN.md is free for personal, non-commercial use.

### Where do I change the diver name, home sea and certification on the logbook?
The Scuba & Freedive Logbook Mini-App exposes five variables: [BRAND] for the app name, [BRAND_SLUG] for the storage key and export filenames, [DIVER_NAME] for the credential card, [HOME_SEA] for the bathymetric reef map, and [CERT_LEVEL] for the specialty badge. All seed dives, sites, species and copy sit in one content module, so a single edit updates every screen.

### Does the dive logbook save my entries if I close the browser?
The Scuba & Freedive Logbook Mini-App stores logged dives, buddy endorsement stamps, bookmarked reef sites, cataloged species, unit preference and the sound toggle in localStorage. There is no backend, so everything stays on the device you used. You can export the full logbook as JSON or CSV for a backup, and a one-click reset returns the app to its seed dives.

### How does the depth profile scrubber and the SAC calculator work?
The home screen of the Scuba & Freedive Logbook Mini-App opens on an interactive multi-axis SVG dive profile. Scrubbing or playing the timeline steps through depth, ambient pressure, water temperature, tank gas consumption, safety-stop ceilings and sighting pins together. The engineering workbench handles SAC and RMV air consumption, wetsuit ballast weight, and Nitrox MOD and EAD planning.

### Can the logbook run offline and be hosted as static files?
The Scuba & Freedive Logbook Mini-App builds to static files with no server code and no external APIs, so it can be hosted on any static host or subpath. Hash routing keeps deep links such as the reef sites, calculators, species and profile views from returning a 404 on refresh. Sound effects use the Web Audio API and only play after a user gesture, with a mute toggle in the header.

### How do I build a scuba & freedive logbook Mini-App template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add scuba-freedive-logbook-mini-app, replace [BRAND], [BRAND_SLUG], [DIVER_NAME] and [HOME_SEA] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the Scuba & Freedive Logbook Mini-App template demo?
The Tropical Reef Dive Log case was built by GPT-6.3 Astra in Codex. Each build used the published prompt with nothing added.

### What tech stack and pages does the Scuba & Freedive Logbook Mini-App template use?
Scuba & Freedive Logbook Mini-App is a 5-page website template tailored for data & metrics and fun & play, built with React and Tailwind CSS and micro-interactions, generative / canvas and tactile sound. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the Scuba & Freedive Logbook Mini-App template free to use?
Scuba & Freedive Logbook Mini-App is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the Scuba & Freedive Logbook Mini-App template work on mobile?
Yes. Every Scuba & Freedive Logbook Mini-App build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All assets](../../README.md) · [More SaaS, AI & App Sites](../../categories/saas-ai-apps.md) · [Scuba & Freedive Logbook Mini-App on VibeFather](https://vibefather.ai/templates/scuba-freedive-logbook-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
