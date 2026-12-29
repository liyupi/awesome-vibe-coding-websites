# Skincare Routine UV Tracker Mobile App <sup>PRO</sup>

> Frosted alabaster skincare routine planner with live ingredient conflict alerts, PAO shelf tracking, and UV timing.

<a href="https://vibefather.ai/templates/skincare-routine-uv-tracker-mobile-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/skincare-routine-uv-tracker-mobile-app/7b99f063-1686-476b-be2b-197214571301/webp.aa10621aca.webp" width="100%" alt="Skincare Routine UV Tracker Mobile App — Alabaster Frosted Glass Skincare Mobile App built by Claude Opus 5.6"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/skincare-routine-uv-tracker-mobile-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

This mobile-first skincare routine and UV companion web app combines a luminous alabaster and frosted daylight glass aesthetic with practical daily ritual tools. Built for indie makers, wellness studios, and product designers prototyping consumer health mobile apps, it opens immediately into a pre-populated daily routine experience with realistic fictional products and live client-side persistence. Users switch seamlessly between morning and evening routines, check off layered steps with soft tactile motion and optional Web Audio feedback, and receive instant warnings when active ingredients such as retinol and glycolic acid clash in the same session. A dedicated ingredient lab evaluates pairs of popular actives across pH compatibility and irritation risk, while the product shelf tracks Period-After-Opening lifespans with clear relative countdown bars and one-tap routine assignment. The UV and skin view anchors daily sun protection around an interactive SVG reapplication timer paired with a dual-curve hydration and barrier comfort sparkline that updates as users log check-ins. On screens 640px and below, the interface fills the viewport edge to edge as a native-feeling mobile shell with a four-tab frosted bottom bar and slide-up sheets. On desktop viewports, the live mobile app sits inside a clean architectural glass showcase stage alongside interactive scenario presets that demonstrate morning UV surges, evening retinol clashes, barrier recovery, and product expiry alerts. Every visual, bottle silhouette, dial, and chart is drawn in SVG and CSS with self-hosted Fontsource typography, making brand and copy adaptation straightforward through a single content file.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../categories/saas-ai-apps.md) |
| Site type | [Mobile App](../../types/mobile-app.md) |
| Style | [Alabaster Sculptural DTC](../../styles/alabaster-beauty.md), [Frosted Daylight Product](../../styles/frosted-daylight.md), [Glass](../../styles/glass.md) |
| Effects | Micro-interactions, Tactile Sound |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 4 |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Claude Code |
| Access | Pro — brief, stack and variables are public; [full prompt & source with VibeFather Pro](https://vibefather.ai/templates/skincare-routine-uv-tracker-mobile-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/skincare-routine-uv-tracker-mobile-app?case=7b99f063-1686-476b-be2b-197214571301&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/skincare-routine-uv-tracker-mobile-app/7b99f063-1686-476b-be2b-197214571301/shot_desktop.38f9cb522b.webp" width="100%" alt="Skincare Routine UV Tracker Mobile App — DewLab Skin AM/PM ritual, built by Claude Opus 5.6 in Claude Code"></a><br>
<b>DewLab Skin AM/PM ritual</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Claude Code · <a href="https://vibefather.ai/templates/skincare-routine-uv-tracker-mobile-app?case=7b99f063-1686-476b-be2b-197214571301&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Brand name | DewLab Skin |
| `[TAGLINE]` | Short subtitle | Calm daily rituals, verified actives & live UV timing |
| `[USER_NAME]` | Member first name | Clara |
| `[SKIN_PROFILE]` | Skin profile badge | Combination · Barrier Focus |
| `[UV_LOCATION]` | Ambient UV zone label | Pacific Coast · Clear Daylight |

## How to use it

1. Get the full prompt on the [template page](https://vibefather.ai/templates/skincare-routine-uv-tracker-mobile-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) (VibeFather Pro), or read the public part in [prompt.md](prompt.md).
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- An indie botanical skincare brand: set the brand name and tagline to your line, replace the sample shelf with your real products and their period-after-opening windows.
- A dermatology or wellness studio: change the skin profile badge to your consultation categories and rewrite the conflict rules to match the actives your practitioners recommend.
- A consumer health app prototype: swap the fictional member name and routines for a demo persona and use the desktop scenario presets to walk stakeholders through UV surges and expiry alerts.
- A product designer's portfolio piece: keep the alabaster glass stage, retitle the brand and location label, and present the conflicts and shelf views as a case study in tactile mobile interaction.

## FAQ

### How does the Skincare Routine UV Tracker Mobile App warn about ingredient clashes?
The Skincare Routine UV Tracker Mobile App checks the steps you tick off in a session and flags active ingredients that conflict, such as retinol and glycolic acid used together. A dedicated conflicts view also evaluates pairs of popular actives for pH compatibility and irritation risk, and the desktop stage includes an evening retinol clash scenario so you can see the warning before you adapt the copy.

### Does the Skincare Routine UV Tracker Mobile App save my routine and product shelf between visits?
The Skincare Routine UV Tracker Mobile App stores routine completions, active toggles, shelf items, UV timer state and skin check-in sessions in the browser's local storage, keyed by your brand name, and includes a one-click reset to defaults. There is no backend or external API, so data stays on the device and does not sync between phones or browsers.

### How do I rebrand the skincare app for my own product line or studio?
Set the brand name, tagline, member first name, skin profile badge and UV location label, then rewrite the sample routines, shelf products and active compatibility rules in the single content file the prompt describes. Every bottle silhouette, dial and chart is drawn in SVG and CSS with self-hosted typography, so changing the content updates the whole app consistently.

### Can I use the Skincare Routine UV Tracker Mobile App for a client project?
Commercial and client work needs a VibeFather Pro membership, which is how this template is offered. Pro members can see the full prompt and download the demo source code, then adapt the brand name, routines and shelf products to the client's skincare line. Free templates and every DESIGN.md are licensed for personal, non-commercial use only.

### What does the UV timer and hydration chart in the skincare app actually track?
The UV and skin view pairs an interactive SVG reapplication timer with a dual-curve sparkline for hydration and barrier comfort that updates as you log check-ins. The ambient UV location label sets the context for the dial, and the desktop scenario deck demonstrates a morning UV surge and barrier recovery, so you can show the full flow without a real weather feed.

### How do I build a skincare routine UV tracker mobile app template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add skincare-routine-uv-tracker-mobile-app, replace [BRAND], [TAGLINE], [USER_NAME] and [SKIN_PROFILE] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the Skincare Routine UV Tracker Mobile App template demo?
The DewLab Skin AM/PM ritual case was built by Claude Opus 5.6 in Claude Code. Each build used the published prompt with nothing added.

### What tech stack and pages does the Skincare Routine UV Tracker Mobile App template use?
Skincare Routine UV Tracker Mobile App is a 4-page website template tailored for data & metrics and health, built with React and Tailwind CSS and micro-interactions and tactile sound. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the Skincare Routine UV Tracker Mobile App template free to use?
Skincare Routine UV Tracker Mobile App is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the Skincare Routine UV Tracker Mobile App template work on mobile?
Yes. Every Skincare Routine UV Tracker Mobile App build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All assets](../../README.md) · [More SaaS, AI & App Sites](../../categories/saas-ai-apps.md) · [Skincare Routine UV Tracker Mobile App on VibeFather](https://vibefather.ai/templates/skincare-routine-uv-tracker-mobile-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
