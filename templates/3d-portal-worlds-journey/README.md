# 3D Portal Worlds Journey

> A hands-off drift through eight code-drawn 3D worlds linked by portals, with generated ambient sound.

<a href="https://vibefather.ai/templates/3d-portal-worlds-journey?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/3d-portal-worlds-journey/358dc16a-c6f4-4ff9-9080-7d8ad849a2f1/webp.8da8adbaea.webp" width="100%" alt="3D Portal Worlds Journey — Ambient 3D Portal Worlds Drawn in Code built by Claude Fable 5.2 and Claude Opus 5.5"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/3d-portal-worlds-journey?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文译文](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md)

3D Portal Worlds Journey is a full-screen, real-time 3D homepage that plays by itself. The camera drifts through eight original worlds, about twenty seconds in each, then flies through a plain capsule-shaped gate into the next: a citrus glasshouse floating in morning fog, a rain-soaked rooftop garden at blue hour, a coral reef hanging in open sky, a salt-flat mirror under a ringed planet, a library whose pages flock like starlings, a concrete canyon with waterfalls of light, an aurora tundra crossed by glass whales, and an orchard of brass clockwork trees. Everything is drawn in code with three.js and small shaders, with no model, texture, image or audio files, so the site loads straight into the first world with no start screen.

It is framed as the homepage of an ambient-visuals studio, with a slide-in drawer for offers, prices, past rooms and a contact address, but it suits anyone who wants a showpiece rather than a brochure: motion designers, creative studios, musicians, sleep and focus apps, or a developer's personal page.

The design gives every world its own fixed palette, light, fog and one signature motion, while the interface stays thin: a wordmark, a title card that fades in and out on a fixed rhythm, a slim world index with a countdown, and three round controls for pause, drag-to-look and sound. Each world has a generated ambient soundscape that stays off until asked for and cross-fades at the gates. Phones get lighter rendering, a bottom bar and a bottom sheet; reduced-motion visitors get a still camera with slow cross-fades.

To adapt it, change the brand, intro line, city and audience variables and the drawer copy follows. Each world is a self-contained module with its own palette, title and caption, so you can retitle, recolor, reorder or cut worlds without touching the engine.

| | |
|---|---|
| Category | [Portfolios, Studios & Blogs](../../README.md#portfolios-studios--blogs) |
| Site type | [Portfolio](../../types/portfolio.md), [Agency](../../types/agency.md) |
| Style | [Aurora](../../styles/aurora.md), [Cinematic](../../styles/cinematic.md) |
| Effects | Generative / Canvas, Page Transitions, 3D / WebGL |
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

- A sleep and focus app: set BRAND to your app name, swap the studio drawer for app features and link the contact address to your support inbox.
- A motion design studio: keep the eight worlds, retitle each to a past project and rewrite the drawer offers and prices for your own commissions.
- A hotel or venue group: set VENUES to your lobbies and halls, name the worlds after your spaces and point CONTACT_EMAIL at your bookings desk.
- A musician or ambient artist: replace the drawer copy with release notes and tour rooms, and retitle the worlds after tracks on your album.

## FAQ

### What is the 3D Portal Worlds Journey template and what does it show?
The 3D Portal Worlds Journey template is a full-screen 3D homepage that plays by itself. The camera drifts through eight code-drawn worlds, about twenty seconds in each, then flies through a capsule-shaped gate into the next. The worlds include a citrus glasshouse, a rain-soaked rooftop garden, a coral reef in open sky, a salt-flat mirror and an aurora tundra crossed by glass whales. Everything is drawn with three.js and small shaders, with no model, texture, image or audio files.

### How do I change the worlds, their names or the order in the 3D Portal Worlds Journey?
Each world in the 3D Portal Worlds Journey is a self-contained module with its own palette, title and caption, so you can retitle, recolor, reorder or cut worlds without touching the engine. The brand, intro line, city and audience variables sit in the content file at the top, and the drawer copy follows them. The camera timing and gate crossings stay as described unless you rewrite the engine.

### Does the 3D Portal Worlds Journey have sound, and can visitors turn it off?
The 3D Portal Worlds Journey gives each world its own generated ambient soundscape. Sound stays off until a visitor asks for it, and it cross-fades at the gates. Three round controls cover pause, drag-to-look and sound, so anyone can mute the journey or stop the camera. The audio is generated in code rather than loaded from files, and no start screen blocks the first world.

### Is there a free 3D website template I can build with an AI coding agent?
Yes. The 3D Portal Worlds Journey template is free, and its prompt and DESIGN.md are free for personal, non-commercial use under CC BY-NC 4.0. You can run the prompt in Claude Code, Codex, Cursor, GitHub Copilot, Windsurf or Gemini CLI and get a working 3D homepage. Commercial or client use needs Pro, which also includes the source code of the demos.

### What should I change first to make the 3D Portal Worlds Journey my own?
Start with the variables at the top of the content file: set BRAND to your studio or product name, TAGLINE to one short intro line, CITY to your home city, VENUES to where your scenes are shown and CONTACT_EMAIL to your address. The wordmark, document title, intro block and Studio drawer copy follow those values. Then retitle or recolor individual worlds in their own modules.

### How do I build a 3D portal worlds journey with AI?
Copy the prompt from this page or run npx vibefather add 3d-portal-worlds-journey, replace [BRAND], [TAGLINE], [VENUES] and [CITY] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the 3D Portal Worlds Journey demo?
The Ambient visuals studio case was built by Claude Fable 5.2 in Claude Code; the Sleep scenes app case was built by Claude Opus 5.5 in Claude Code. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the 3D Portal Worlds Journey template use?
3D Portal Worlds Journey is a single-page site built with Three.js and Plain HTML, with generative / canvas, page transitions and 3d / webgl. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the 3D Portal Worlds Journey template for a client or a business?
The 3D Portal Worlds Journey prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the 3D Portal Worlds Journey template work on mobile?
Yes. Every 3D Portal Worlds Journey build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

## Credits

- Inspired by [Hands-off journey through code-drawn 3D worlds linked by portals, with synthesized ambient sound](https://www.oneusefulthing.org/p/fable-52-and-jagged-agi) by @Ethan Mollick
- Everything in the demos — code, copy and imagery — was generated for VibeFather; nothing was copied from the source of inspiration.

---

[← All templates](../../README.md) · [More Portfolios, Studios & Blogs](../../README.md#portfolios-studios--blogs) · [3D Portal Worlds Journey on VibeFather](https://vibefather.ai/templates/3d-portal-worlds-journey?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
