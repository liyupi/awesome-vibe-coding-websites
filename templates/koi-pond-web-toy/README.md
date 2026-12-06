# Koi Pond Web Toy

> A code-drawn koi pond with four seasons, night mode, touch ripples and a 25-minute focus timer.

<a href="https://vibefather.ai/templates/koi-pond-web-toy?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/koi-pond-web-toy/1db79b12-d8d9-490c-8d30-93389e2dd89d/webp.c663b1eb9b.webp" width="100%" alt="Koi Pond Web Toy — Interactive Koi Pond Canvas Toy with Seasons built by Claude Fable 5.2 and Claude Opus 5.5"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/koi-pond-web-toy?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文译文](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md)

Koi Pond Web Toy is a single full-screen scene: a garden pond seen from directly above, drawn entirely in code with a small WebGL water shader and Canvas 2D on top. There are no image, video or audio files in the build. Koi swim with a spine-chain body wave, translucent fins and a glide-and-kick rhythm, light caustics crawl across the pond floor, and lily pads, stepping stones and the vermilion rail of a wooden bridge frame the water. The palette is fixed and easy to remember: ink-teal water, vermilion fish, cream type and gold light.

It suits developers and creators who want a shareable canvas demo, a calm page to keep open on a second monitor, or a starting point for their own generative scene. Four seasons cross-fade into each other (spring petals, summer lotus and dragonflies, autumn ginkgo, winter ice and snow), and night mode adds fireflies and wobbling lantern reflections on top of any of them. Three gestures do three distinct things: tap for ripples, press and hold to scatter food and watch the school gather, drag to draw a current the fish follow. A rain toggle seeds the surface with drops, a generative pentatonic soundtrack is synthesized in the browser once you turn it on, and focus mode hides the interface and runs a 25-minute timer that ends on a soft chime.

To adapt it, change the name, tagline, opening season, number of koi and session length through the variables. All copy lives in one content file and every scene parameter sits in a handful of small TypeScript modules, so swapping the fish roster or the seasonal dressing is a contained edit. Quality scales down on phones by capping pixel ratio and thinning fish and particles, and reduced-motion settings calm the whole pond. The default pond is called Emberfin, an invented name.

| | |
|---|---|
| Category | [Games, 3D & Interactive Toys](../../README.md#games-3d--interactive-toys) |
| Site type | [Interactive Toy](../../types/toy.md) |
| Style | [Minimal](../../styles/minimal.md), [Dark](../../styles/dark.md) |
| Effects | Generative / Canvas, Drag & Physics, Micro-interactions |
| Stack | Vite 5 + TypeScript, no UI framework + Vanilla CSS + lucide-static |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Fable 5.2](../../models/claude-fable-5-2.md) in Claude Code, <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.5](../../models/claude-opus-5-5.md) in Claude Code |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/koi-pond-web-toy?case=1db79b12-d8d9-490c-8d30-93389e2dd89d&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/koi-pond-web-toy/1db79b12-d8d9-490c-8d30-93389e2dd89d/shot_desktop.0c803d20a8.webp" width="100%" alt="Koi Pond Web Toy — Autumn koi pond, built by Claude Fable 5.2 in Claude Code"></a><br>
<b>Autumn koi pond</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Fable 5.2 in Claude Code · <a href="https://vibefather.ai/templates/koi-pond-web-toy?case=1db79b12-d8d9-490c-8d30-93389e2dd89d&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/koi-pond-web-toy?case=8efc33b2-f202-41e2-95ec-7e2b006fab13&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/koi-pond-web-toy/8efc33b2-f202-41e2-95ec-7e2b006fab13/shot_desktop.a3b20c2211.webp" width="100%" alt="Koi Pond Web Toy — Summer night study pond, built by Claude Opus 5.5 in Claude Code"></a><br>
<b>Summer night study pond</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.5 in Claude Code · <a href="https://vibefather.ai/templates/koi-pond-web-toy?case=8efc33b2-f202-41e2-95ec-7e2b006fab13&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Name of the pond | Emberfin |
| `[TAGLINE]` | One line under the title | A small pond for long thoughts. |
| `[START_SEASON]` | Season the pond opens in | autumn |
| `[START_NIGHT]` | Open in night mode | off |
| `[KOI_COUNT]` | Number of koi on a desktop screen | 9 |
| `[FOCUS_MINUTES]` | Length of a focus session in minutes | 25 |

## How to use it

1. Copy [prompt.md](prompt.md), or run `npx vibefather add koi-pond-web-toy` in your project.
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A freelance designer: set BRAND to your studio name and TAGLINE to a short line about your practice, then link the pond from your portfolio as a calm interstitial page.
- A study or coworking space: set FOCUS_MINUTES to a shared session length, open on summer at night, and keep the pond on a lobby screen as a quiet background.
- A meditation or journaling creator: set BRAND to your publication, choose winter as START_SEASON, and point readers to the focus timer as a writing prompt.
- A generative art hobbyist: raise KOI_COUNT toward 16, swap the fish roster and seasonal dressing in the scene modules, and share season and rain links as small artworks.

## FAQ

### What can visitors actually do on the Koi Pond Web Toy page?
Visitors tap the water for ripples, press and hold to scatter food and watch the koi school gather, and drag to draw a current the fish follow. They can cross-fade between spring, summer, autumn and winter, toggle night mode for fireflies and lantern reflections, switch on rain, and start a 25-minute focus timer that hides the interface and ends on a soft chime.

### Is the Koi Pond Web Toy free to use and share?
The Koi Pond Web Toy prompt and its DESIGN.md are free for personal, non-commercial use under CC BY-NC 4.0, so you can build the pond and share the result as a personal project. Commercial or client work needs Pro, which also gives you the full prompt and the source code of the demos.

### Which settings can I change in the Koi Pond Web Toy template?
The Koi Pond Web Toy template exposes six variables: BRAND for the pond name, TAGLINE for the line under the title, KOI_COUNT for the number of fish from 4 to 16, START_SEASON for the opening season, START_NIGHT to open in night mode, and FOCUS_MINUTES for the length of a focus session from 1 to 90 minutes. All copy sits in one content file.

### Can I link someone straight to a specific season or night mode in the pond?
Yes. The Koi Pond Web Toy reads three optional query parameters on load: season, night and rain. Setting them overrides the START_SEASON and START_NIGHT variables, so you can share a link that opens on a winter pond at night or a rainy summer afternoon, and the state stays linkable.

### How do I adapt the Koi Pond Web Toy for a personal desk page or a small brand?
Change BRAND and TAGLINE to your own name or studio, pick the season and night state you want the pond to open on, and set FOCUS_MINUTES to the session length you actually work in. The palette and scene stay as designed, and the fish roster and seasonal dressing are contained edits in small TypeScript modules.

### How do I build a koi pond web toy with AI?
Copy the prompt from this page or run npx vibefather add koi-pond-web-toy, replace [BRAND], [TAGLINE], [START_SEASON] and [START_NIGHT] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the Koi Pond Web Toy demo?
The Autumn koi pond case was built by Claude Fable 5.2 in Claude Code; the Summer night study pond case was built by Claude Opus 5.5 in Claude Code. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the Koi Pond Web Toy template use?
Koi Pond Web Toy is a single-page site built with Plain HTML, with generative / canvas, drag & physics and micro-interactions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the Koi Pond Web Toy template for a client or a business?
The Koi Pond Web Toy prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the Koi Pond Web Toy template work on mobile?
Yes. Every Koi Pond Web Toy build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

## Credits

- Inspired by [Code-drawn koi pond web toy with switchable seasons, night mode and a focus timer](https://www.24vids.com/video/never-seen-a-model-this-powerfulclaude-fable-5-just-helped-me-build-this-whole-p-tw-2072648308846370897) by @ann_nnng
- Everything in the demos — code, copy and imagery — was generated for VibeFather; nothing was copied from the source of inspiration.

---

[← All templates](../../README.md) · [More Games, 3D & Interactive Toys](../../README.md#games-3d--interactive-toys) · [Koi Pond Web Toy on VibeFather](https://vibefather.ai/templates/koi-pond-web-toy?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
