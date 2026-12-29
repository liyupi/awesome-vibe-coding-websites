# Mechanical Film Camera Shot Log App <sup>PRO</sup>

> Tactile zero-bezel analog film shot logbook with rotary dials, stock cards, and offline PNG contact sheets.

<a href="https://vibefather.ai/templates/mechanical-film-camera-shot-log-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/mechanical-film-camera-shot-log-app/3f34f4d9-11b6-4eae-bad9-203ecff1c182/webp.799cf89c93.webp" width="100%" alt="Mechanical Film Camera Shot Log App — Tactile Analog Film Shot Log &amp; Contact Sheet built by Claude Opus 5.6"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/mechanical-film-camera-shot-log-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Mechanical Film Camera Shot Log App is a responsive, zero-bezel mobile-first web application crafted for analog photographers who shoot fully mechanical 35mm and 120 medium-format cameras. Because classic mechanical bodies do not record EXIF metadata, photographers need a fast, low-glare field logbook that feels as deliberate as turning an aperture ring. Built in matte vulcanite leatherette dark surfaces with brushed raw brass index ticks, luminous rangefinder amber readouts, and darkroom safelight vermilion accents, the app adapts seamlessly from a one-handed phone layout with a native bottom tab bar and slide-up drawers to a spacious split darkroom workbench with an adaptive left rail on tablets and desktops, never wrapping the screen in a fake phone bezel. On the main shot-logging deck, users step through tactile rotary detent wheel pickers for aperture, shutter speed, focal length, and EV compensation while viewing a live mechanical frame counter, sunny-16 exposure cue, lighting tags, and push-pull lab instructions. Optional Web Audio API synthesis delivers crisp mechanical dial clicks and cloth-curtain shutter sounds behind a top-bar mute switch. A film-stock catalog displays original synthetic stock palette cards with color rendition swatches, grain profiles, and chemistry badges, while the contact-sheet view renders perforated proof strips with an 8x optical loupe inspector, vermilion grease-pencil keeper circles, and genuine offline Canvas 2D high-DPI PNG contact-sheet export. All rolls, frames, and preferences persist locally in localStorage, and swapping camera bodies, photographer identity, lab name, and copy takes minutes through a single centralized data module.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../categories/saas-ai-apps.md) |
| Site type | [Mobile App](../../types/mobile-app.md), [Visual Generator](../../types/visual-asset.md) |
| Style | [Dark](../../styles/dark.md), [Retro](../../styles/retro.md), [Minimal](../../styles/minimal.md) |
| Effects | Micro-interactions, Tactile Sound, Generative / Canvas |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 4 |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Claude Code |
| Access | Pro — brief, stack and variables are public; [full prompt & source with VibeFather Pro](https://vibefather.ai/templates/mechanical-film-camera-shot-log-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/mechanical-film-camera-shot-log-app?case=3f34f4d9-11b6-4eae-bad9-203ecff1c182&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/mechanical-film-camera-shot-log-app/3f34f4d9-11b6-4eae-bad9-203ecff1c182/shot_desktop.f99b2dd500.webp" width="100%" alt="Mechanical Film Camera Shot Log App — 35mm &amp; 120 street film log, built by Claude Opus 5.6 in Claude Code"></a><br>
<b>35mm &amp; 120 street film log</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Claude Code · <a href="https://vibefather.ai/templates/mechanical-film-camera-shot-log-app?case=3f34f4d9-11b6-4eae-bad9-203ecff1c182&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | App Name | Shutterleaf |
| `[PHOTOGRAPHER]` | Photographer Name | Nadia Okafor |
| `[PRIMARY_BODY]` | Primary Camera Body | Kestrel M4 Rangefinder |
| `[HOME_LAB]` | Preferred Film Lab | Northpier Darkroom Co-op |

## How to use it

1. Get the full prompt on the [template page](https://vibefather.ai/templates/mechanical-film-camera-shot-log-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) (VibeFather Pro), or read the public part in [prompt.md](prompt.md).
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A street photographer's field log: set the photographer name and primary camera body, then load your own rolls and lighting tags to match your shooting routine.
- A community darkroom: swap the brand and preferred film lab for your co-op, then edit the synthetic film stocks to the emulsions you actually process.
- A film-stock review channel: rename the brand, replace the stock cards and color rendition swatches with the emulsions you are testing, and export contact sheets as episode stills.
- A photography workshop kit: set the brand to your school, preload starter rolls and sample frames so students practice logging aperture, shutter speed and push-pull notes.

## FAQ

### Can I use the Mechanical Film Camera Shot Log App for a paid client project?
No. The Mechanical Film Camera Shot Log App is a Pro template, and Pro membership covers commercial and client use. The brief, stack and variables are shown publicly, while the full prompt and the demo source code are available to Pro members. Free templates and every DESIGN.md on VibeFather are licensed for personal, non-commercial use only.

### Does the Mechanical Film Camera Shot Log App need a server or internet connection to log frames?
The Mechanical Film Camera Shot Log App runs entirely in the browser with no backend, no server code and no external APIs. Rolls, frames and preferences are saved in localStorage under a namespace derived from your brand name, and the contact-sheet export is drawn offline with Canvas 2D, so logging and exporting work without a connection.

### How do I change the photographer name, camera body and lab name in the Mechanical Film Camera Shot Log App?
All default content lives in one centralized data module, so changing the brand name, photographer name, primary camera body and preferred film lab updates the rail header, top bar, roll headers, push-pull tickets and contact-sheet margins at once. The prompt tells your agent to rewrite every headline and label for your values at the same length and tone.

### What does the contact-sheet export in the Mechanical Film Camera Shot Log App produce?
The Mechanical Film Camera Shot Log App renders perforated proof strips with an 8x optical loupe inspector and vermilion grease-pencil keeper circles, then exports a printable high-DPI PNG contact sheet offline. The export uses only code-drawn vector geometry and bundled fonts, so it never taints the canvas and carries your photographer name and lab name in the margins.

### How do I install the Mechanical Film Camera Shot Log App into my own project?
Run npx vibefather add mechanical-film-camera-shot-log-app to pull the Mechanical Film Camera Shot Log App into your project. It is built with Vite, React, TypeScript and Tailwind CSS, builds to static files, and uses hash routing so every view, including the shot log, rolls, contact sheet and film stocks, works from a static index.html under any subpath.

### How do I build a mechanical film camera shot log app template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add mechanical-film-camera-shot-log-app, replace [BRAND], [PHOTOGRAPHER], [PRIMARY_BODY] and [HOME_LAB] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the Mechanical Film Camera Shot Log App template demo?
The 35mm & 120 street film log case was built by Claude Opus 5.6 in Claude Code. Each build used the published prompt with nothing added.

### What tech stack and pages does the Mechanical Film Camera Shot Log App template use?
Mechanical Film Camera Shot Log App is a 4-page website template tailored for showcasing work and data & metrics, built with React and Tailwind CSS and micro-interactions, tactile sound and generative / canvas. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the Mechanical Film Camera Shot Log App template free to use?
Mechanical Film Camera Shot Log App is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the Mechanical Film Camera Shot Log App template work on mobile?
Yes. Every Mechanical Film Camera Shot Log App build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All assets](../../README.md) · [More SaaS, AI & App Sites](../../categories/saas-ai-apps.md) · [Mechanical Film Camera Shot Log App on VibeFather](https://vibefather.ai/templates/mechanical-film-camera-shot-log-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
