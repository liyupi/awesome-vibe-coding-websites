# Podcast & Audio Player App <sup>PRO</sup>

> Midnight plum responsive podcast PWA with Web Audio playback, chapters, and drag queue.

<a href="https://vibefather.ai/templates/podcast-audio-player-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/podcast-audio-player-app/b5d82b80-cb7a-41b3-9cb4-85cfc6ca36ae/webp.eb2e2eb65b.webp" width="100%" alt="Podcast &amp; Audio Player App — Dark Mobile-First Podcast Player PWA built by GLM-5.4 and Gemini 4 Neon"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/podcast-audio-player-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Podcast & Audio Player App is a responsive mobile-first audio listening PWA crafted for independent podcast networks, audio essayists, and listener apps. On mobile screens under 768px it behaves like a native audio app with a bottom four-tab bar covering Listen Now, Library, Discover, and Queue, paired with a persistent bottom mini-player and an expandable full-screen Now Playing sheet. On tablets and desktops it expands cleanly into a left navigation sidebar, wide show workspace, and persistent live Up Next queue rail without any artificial phone frame. The player ships with genuinely playable Web Audio API synthesized demo segments—an ambient intro pad and a warm talk-rhythm pulse—so play/pause, scrubbing, -15s/+30s skip buttons, 0.75x–2.0x speed presets, volume control, and sleep timer countdowns work completely offline. Six cohesive stylized 3D podcast cover artworks anchor the shows across a rich midnight plum (#120F1D) and elevated violet (#1C172B) surface system accented with warm lilac (#A78BFA) and coral pink (#F472B6). Subscriptions, episode bookmarks, queue ordering, and playback preferences persist in localStorage. Swap the brand, listener name, featured show, and default playback speed in src/content.ts to tailor the player to any audio catalog.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../categories/saas-ai-apps.md) |
| Site type | [Mobile App](../../types/mobile-app.md) |
| Style | [Dark](../../styles/dark.md), [Editorial](../../styles/editorial.md), [Aurora](../../styles/aurora.md) |
| Effects | Micro-interactions, Drag & Physics, Page Transitions |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 1 |
| Built with | <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/zcode.svg"><img src="https://vibefather.ai/icons/tools/zcode.svg" width="13" height="13" alt=""></picture> [GLM-5.4](../../models/glm-5-4.md) in ZCode, <img src="https://vibefather.ai/icons/tools/gemini.svg" width="13" height="13" alt=""> [Gemini 4 Neon](../../models/gemini-4-neon.md) in Antigravity |
| Access | Pro — brief, stack and variables are public; [full prompt & source with VibeFather Pro](https://vibefather.ai/templates/podcast-audio-player-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/podcast-audio-player-app?case=b5d82b80-cb7a-41b3-9cb4-85cfc6ca36ae&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/podcast-audio-player-app/b5d82b80-cb7a-41b3-9cb4-85cfc6ca36ae/shot_desktop.32b9396cad.webp" width="100%" alt="Podcast &amp; Audio Player App — Nocturne soundscapes &amp; audio essays, built by GLM-5.4 in ZCode"></a><br>
<b>Nocturne soundscapes &amp; audio essays</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/zcode.svg"><img src="https://vibefather.ai/icons/tools/zcode.svg" width="12" height="12" alt=""></picture>&nbsp;GLM-5.4 in ZCode · <a href="https://vibefather.ai/templates/podcast-audio-player-app?case=b5d82b80-cb7a-41b3-9cb4-85cfc6ca36ae&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/podcast-audio-player-app?case=2779ba9b-a795-4625-9ea9-9ba42d66f46c&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/podcast-audio-player-app/2779ba9b-a795-4625-9ea9-9ba42d66f46c/shot_desktop.f5b3cf10a3.webp" width="100%" alt="Podcast &amp; Audio Player App — Indie design &amp; tech podcast network, built by Gemini 4 Neon in Antigravity"></a><br>
<b>Indie design &amp; tech podcast network</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/gemini.svg" width="12" height="12" alt="">&nbsp;Gemini 4 Neon in Antigravity · <a href="https://vibefather.ai/templates/podcast-audio-player-app?case=2779ba9b-a795-4625-9ea9-9ba42d66f46c&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Podcast app name | LoomCast |
| `[LISTENER_NAME]` | Listener display name | Nora Quinn |
| `[FEATURED_SHOW]` | Featured hero podcast | Signal & Craft |
| `[DEFAULT_SPEED]` | Default playback speed | 1.0x |
| `[QUEUE_TAGLINE]` | App subtitle | Independent voices on design, cities & sound |

## How to use it

1. Get the full prompt on the [template page](https://vibefather.ai/templates/podcast-audio-player-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) (VibeFather Pro), or read the public part in [prompt.md](prompt.md).
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- An independent podcast network: set BRAND to your network name, FEATURED_SHOW to your flagship, and rewrite the Discover shows and cover artworks for your roster.
- An audio essayist: keep the midnight plum palette, set LISTENER_NAME to your audience greeting and swap chapter labels for your essay sections and reading order.
- A sound design studio: point QUEUE_TAGLINE at your practice, replace the synthesized demo segments with your own soundscape clips and keep the sleep timer for ambient listening.
- A creator launching a listening companion: set DEFAULT_SPEED to your preferred pace and rework the Library bookmarks around your back catalogue and subscriber tiers.

## FAQ

### Is there a real playable audio demo in the Podcast & Audio Player App template, or is it just a mockup?
The Podcast & Audio Player App template ships with genuinely playable Web Audio API synthesized demo segments, an ambient intro pad and a warm talk-rhythm pulse, so play and pause, scrubbing, the -15s and +30s skip buttons, the 0.75x to 2.0x speed presets, volume and the sleep timer all work offline with no external audio files. You can replace the synthesized segments with your own episode audio later.

### How do I change the app name, listener name and featured show in the Podcast & Audio Player App?
The Podcast & Audio Player App template keeps all copy in one content file, so you set BRAND, LISTENER_NAME, FEATURED_SHOW, DEFAULT_SPEED and QUEUE_TAGLINE there and the header, greeting, Listen Now hero and player pick them up. If your values differ from the defaults, rewrite every headline, label and paragraph for them in the same tone and structure. Layout, colors, type and motion stay as described.

### Can I use the Podcast & Audio Player App template for a client podcast network?
Commercial and client use of the Podcast & Audio Player App template needs a Pro plan, because the template is a Pro one: its brief, stack and variables are public and the full prompt plus the demo source code come with Pro. Free templates' prompts and every DESIGN.md are licensed for personal, non-commercial use under CC BY-NC 4.0, so a paid client project is not covered by that.

### How does the drag queue work in the Podcast & Audio Player App template?
The Podcast & Audio Player App template lets listeners reorder episodes in the Up Next queue by dragging, and it keeps the new order in localStorage along with subscriptions, episode bookmarks, playback speed and sleep timer preferences. On desktop the queue sits in a persistent rail beside the show workspace; on mobile it lives in the Queue tab behind the bottom mini-player, so the same order survives a reload on either screen.

### How do I install the Podcast & Audio Player App template and run it locally?
Run npx vibefather add podcast-audio-player-app to pull the Podcast & Audio Player App template into your project, then follow the setup notes: the build outputs static files with no backend or external APIs, fonts and the six cover artworks are bundled locally, and the Web Audio engine resumes the audio context on click. The demos were built by Gemini 4 Neon in Antigravity and GLM-5.4 in ZCode, so either agent can carry the edits.

### How do I build a podcast & audio player app template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add podcast-audio-player-app, replace [BRAND], [LISTENER_NAME], [FEATURED_SHOW] and [DEFAULT_SPEED] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the Podcast & Audio Player App template demo?
The Nocturne soundscapes & audio essays case was built by GLM-5.4 in ZCode; the Indie design & tech podcast network case was built by Gemini 4 Neon in Antigravity. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the Podcast & Audio Player App template use?
Podcast & Audio Player App is a single-page website template tailored for fun & play and showcasing work, built with React and Tailwind CSS and micro-interactions, drag & physics and page transitions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the Podcast & Audio Player App template free to use?
Podcast & Audio Player App is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the Podcast & Audio Player App template work on mobile?
Yes. Every Podcast & Audio Player App build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All assets](../../README.md) · [More SaaS, AI & App Sites](../../categories/saas-ai-apps.md) · [Podcast & Audio Player App on VibeFather](https://vibefather.ai/templates/podcast-audio-player-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
