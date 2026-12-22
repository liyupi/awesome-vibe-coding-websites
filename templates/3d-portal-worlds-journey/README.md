# 3D Portal Worlds Journey

> A hands-off drift through eight code-drawn 3D worlds linked by portals, with generated ambient sound.

<a href="https://vibefather.ai/templates/3d-portal-worlds-journey?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/3d-portal-worlds-journey/358dc16a-c6f4-4ff9-9080-7d8ad849a2f1/webp.8da8adbaea.webp" width="100%" alt="3D Portal Worlds Journey — Ambient 3D Portal Worlds Drawn in Code built by Claude Fable 5.2 and Claude Opus 5.5"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/3d-portal-worlds-journey?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

3D Portal Worlds Journey is a full-screen, real-time 3D homepage that plays by itself. The camera drifts through eight original worlds, about twenty seconds in each, then flies through a plain capsule-shaped gate into the next: a citrus glasshouse floating in morning fog, a rain-soaked rooftop garden at blue hour, a coral reef hanging in open sky, a salt-flat mirror under a ringed planet, a library whose pages flock like starlings, a concrete canyon with waterfalls of light, an aurora tundra crossed by glass whales, and an orchard of brass clockwork trees. Everything is drawn in code with three.js and small shaders, with no model, texture, image or audio files, so the site loads straight into the first world with no start screen.

It is framed as the homepage of an ambient-visuals studio, with a slide-in drawer for offers, prices, past rooms and a contact address, but it suits anyone who wants a showpiece rather than a brochure: motion designers, creative studios, musicians, sleep and focus apps, or a developer's personal page.

The design gives every world its own fixed palette, light, fog and one signature motion, while the interface stays thin: a wordmark, a title card that fades in and out on a fixed rhythm, a slim world index with a countdown, and three round controls for pause, drag-to-look and sound. Each world has a generated ambient soundscape that stays off until asked for and cross-fades at the gates. Phones get lighter rendering, a bottom bar and a bottom sheet; reduced-motion visitors get a still camera with slow cross-fades.

To adapt it, change the brand, intro line, city and audience variables and the drawer copy follows. Each world is a self-contained module with its own palette, title and caption, so you can retitle, recolor, reorder or cut worlds without touching the engine.

| | |
|---|---|
| Category | [Portfolios, Studios & Blogs](../../README.md#portfolios-studios--blogs) |
| Site type | [Agency](../../types/agency.md), [Portfolio](../../types/portfolio.md) |
| Style | [Cinematic](../../styles/cinematic.md), [Aurora](../../styles/aurora.md) |
| Effects | 3D / WebGL, Generative / Canvas, Page Transitions |
| Stack | Vite 5 + TypeScript + three.js + Vanilla CSS + three + lucide |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Fable 5.2](../../models/claude-fable-5-2.md) in Claude Code, <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.5](../../models/claude-opus-5-5.md) in Claude Code |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/3d-portal-worlds-journey?case=358dc16a-c6f4-4ff9-9080-7d8ad849a2f1&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/3d-portal-worlds-journey/358dc16a-c6f4-4ff9-9080-7d8ad849a2f1/shot_desktop.6ce312a713.webp" width="100%" alt="3D Portal Worlds Journey — Ambient visuals studio, built by Claude Fable 5.2 in Claude Code"></a><br>
<b>Ambient visuals studio</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Fable 5.2 in Claude Code · <a href="https://vibefather.ai/templates/3d-portal-worlds-journey?case=358dc16a-c6f4-4ff9-9080-7d8ad849a2f1&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/3d-portal-worlds-journey?case=0ab93a34-b62a-4676-9c5e-56f58886015c&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/3d-portal-worlds-journey/0ab93a34-b62a-4676-9c5e-56f58886015c/shot_desktop.08d850f596.webp" width="100%" alt="3D Portal Worlds Journey — Sleep scenes app, built by Claude Opus 5.5 in Claude Code"></a><br>
<b>Sleep scenes app</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.5 in Claude Code · <a href="https://vibefather.ai/templates/3d-portal-worlds-journey?case=0ab93a34-b62a-4676-9c5e-56f58886015c&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Studio or product name | Slow Meridian |
| `[TAGLINE]` | Intro line over the first world | Ambient worlds for rooms that need to breathe. |
| `[VENUES]` | Where the worlds are shown | hotel lobbies, concert halls and waiting rooms |
| `[CITY]` | Home city | Lisbon |
| `[CONTACT_EMAIL]` | Contact email | hello@slowmeridian.example |

## How to use it

1. Copy [prompt.md](prompt.md), or run `npx vibefather add 3d-portal-worlds-journey` in your project.
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A sleep and focus app: set BRAND to your product, retitle the worlds as scenes and link the drawer offer to your app's trial signup.
- A motion designer's portfolio: use your name as BRAND, cut worlds down to your strongest three and rewrite the drawer as project credits.
- A hotel or venue: set VENUES to your spaces, retitle worlds after your rooms and point CONTACT_EMAIL at your bookings inbox.
- A musician's release page: set TAGLINE to the album line, retitle worlds after tracks and put the listen link in the Studio drawer.

## FAQ

### Is there a free 3D website template I can build with AI?
Yes. The 3D Portal Worlds Journey is a free template on VibeFather, a full-screen real-time 3D homepage built with three.js and small shaders. Its prompt and DESIGN.md are free for personal, non-commercial use under CC BY-NC 4.0. Commercial and client work needs Pro, which also unlocks the full prompt and the demo source code.

### What do the eight worlds in the 3D Portal Worlds Journey look like?
The 3D Portal Worlds Journey drifts through eight code-drawn scenes: a citrus glasshouse in morning fog, a rain-soaked rooftop garden at blue hour, a coral reef hanging in open sky, a salt-flat mirror under a ringed planet, a library whose pages flock like starlings, a concrete canyon with waterfalls of light, an aurora tundra crossed by glass whales, and an orchard of brass clockwork trees. Each has its own palette, light, fog and one signature motion.

### How do I change the worlds, titles or colors in the 3D Portal Worlds Journey?
Each world in the 3D Portal Worlds Journey is a self-contained module with its own palette, title and caption, so you can retitle, recolor, reorder or cut worlds without touching the engine. Brand, tagline, city, venues and contact email sit in the content file, and the Studio drawer copy follows those variables. The camera drift and gate transitions stay as written.

### Does the 3D Portal Worlds Journey have sound, and can visitors turn it off?
The 3D Portal Worlds Journey generates an ambient soundscape for each world, and sound stays off until a visitor asks for it. The three round controls handle pause, drag-to-look and sound, and the soundscapes cross-fade at the gates. Visitors who prefer reduced motion get a still camera with slow cross-fades instead of the full drift.

### Can I use the 3D Portal Worlds Journey as a personal page instead of a studio site?
The 3D Portal Worlds Journey is framed as an ambient-visuals studio homepage, but the brief says it suits anyone who wants a showpiece rather than a brochure, including motion designers, musicians, sleep and focus apps and a developer's personal page. Set the brand, tagline, city and venues variables, then rewrite the drawer offers and client list to match.

### How do I build a 3D portal worlds journey website template with AI?
Copy the prompt from this page or run npx vibefather add 3d-portal-worlds-journey, replace [BRAND], [TAGLINE], [VENUES] and [CITY] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the 3D Portal Worlds Journey website template demo?
The Ambient visuals studio case was built by Claude Fable 5.2 in Claude Code; the Sleep scenes app case was built by Claude Opus 5.5 in Claude Code. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the 3D Portal Worlds Journey website template use?
3D Portal Worlds Journey is a single-page website template tailored for showcasing work and fun & play, built with Three.js and Plain HTML and 3d / webgl, generative / canvas and page transitions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the 3D Portal Worlds Journey website template for a client or a business?
The 3D Portal Worlds Journey website template prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the 3D Portal Worlds Journey website template work on mobile?
Yes. Every 3D Portal Worlds Journey build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

## Credits

- Inspired by [Hands-off journey through code-drawn 3D worlds linked by portals, with synthesized ambient sound](https://www.oneusefulthing.org/p/fable-52-and-jagged-agi) by @Ethan Mollick
- Everything in the demos — code, copy and imagery — was generated for VibeFather; nothing was copied from the source of inspiration.

---

[← All templates](../../README.md) · [More Portfolios, Studios & Blogs](../../README.md#portfolios-studios--blogs) · [3D Portal Worlds Journey on VibeFather](https://vibefather.ai/templates/3d-portal-worlds-journey?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
