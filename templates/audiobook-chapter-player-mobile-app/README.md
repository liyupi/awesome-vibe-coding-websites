# Audiobook Chapter Player Mobile App

> Mobile-first audiobook library & chapter player PWA with Web Audio previews, speed/sleep controls, clip bookmarks, and shelves.

<a href="https://vibefather.ai/templates/audiobook-chapter-player-mobile-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/audiobook-chapter-player-mobile-app/5e04fd83-e364-4a95-a8fa-c91900401a6e/webp.78e6099473.webp" width="100%" alt="Audiobook Chapter Player Mobile App — Mobile-First Audiobook Chapter Player PWA built by MiniMax M4 and Kimi K3.1 Pro"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/audiobook-chapter-player-mobile-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文译文](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md)

A warm evening literary audiobook library and chapter listening PWA (viewport IS the app — zero fake phone bezel) in deep espresso walnut, warm vellum, burnished amber, and soft ivory. Pairs six cohesive minimalist book-cover photographs with playable Web Audio synthesized chapter soundscapes, 0.8x–2.5x playback speed, sleep timer, timestamped clip bookmarks, weekly listening stats, and localStorage persistence.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) |
| Site type | [Mobile App](../../types/mobile-app.md), Media Player |
| Style | [Editorial](../../styles/editorial.md), [Dark](../../styles/dark.md), [Warm](../../styles/warm.md) |
| Effects | Tactile Sound, Micro-interactions, Mobile PWA |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/minimax.svg" width="13" height="13" alt=""> [MiniMax M4](../../models/minimax-m4.md) in MiniMax Code, <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/kimi.svg"><img src="https://vibefather.ai/icons/tools/kimi.svg" width="13" height="13" alt=""></picture> [Kimi K3.1 Pro](../../models/kimi-k3-1-pro.md) in Kimi Code |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/audiobook-chapter-player-mobile-app?case=5e04fd83-e364-4a95-a8fa-c91900401a6e&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/audiobook-chapter-player-mobile-app/5e04fd83-e364-4a95-a8fa-c91900401a6e/shot_desktop.c91ce67aac.webp" width="100%" alt="Audiobook Chapter Player Mobile App — Vesper Audio — Evening Chapter Listening App, built by MiniMax M4 in MiniMax Code"></a><br>
<b>Vesper Audio — Evening Chapter Listening App</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/minimax.svg" width="12" height="12" alt="">&nbsp;MiniMax M4 in MiniMax Code · <a href="https://vibefather.ai/templates/audiobook-chapter-player-mobile-app?case=5e04fd83-e364-4a95-a8fa-c91900401a6e&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/audiobook-chapter-player-mobile-app?case=6262ed74-73ba-4805-b807-bf1b5d00f026&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/audiobook-chapter-player-mobile-app/6262ed74-73ba-4805-b807-bf1b5d00f026/shot_desktop.ebb8b3d746.webp" width="100%" alt="Audiobook Chapter Player Mobile App — Folio &amp; Hum — Literary Audiobook PWA, built by Kimi K3.1 Pro in Kimi Code"></a><br>
<b>Folio &amp; Hum — Literary Audiobook PWA</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/kimi.svg"><img src="https://vibefather.ai/icons/tools/kimi.svg" width="12" height="12" alt=""></picture>&nbsp;Kimi K3.1 Pro in Kimi Code · <a href="https://vibefather.ai/templates/audiobook-chapter-player-mobile-app?case=6262ed74-73ba-4805-b807-bf1b5d00f026&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Audiobook app name | Folio & Hum |
| `[LISTENER_NAME]` | Member display name | Nora Vance |
| `[TAGLINE]` | Editorial app subtitle | Unabridged chapters for quiet evenings. |
| `[DAILY_GOAL_MIN]` | Daily listening target | 45 min / day |
| `[SUPPORT_EMAIL]` | Listener support email | care@foliohum.example |

## How to use it

1. Copy [prompt.md](prompt.md), or run `npx vibefather add audiobook-chapter-player-mobile-app` in your project.
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- An indie audiobook publisher: set BRAND to your imprint, swap the six covers and chapter lists for your catalogue, and keep the clip bookmarks for sample highlights.
- A fiction podcast studio: rename the shelves to Season and Queue, replace narrator credits with hosts, and link SUPPORT_EMAIL to your listener inbox.
- A sleep and meditation audio app: set DAILY_GOAL_MIN to a nightly target, rewrite chapters as sessions, and leave the sleep timer and speed pills as they are.
- A personal reading journal: set LISTENER_NAME to yourself, fill Notes with quote bookmarks, and use the weekly chart to track your own listening.

## FAQ

### Does the audiobook app actually play audio, or is it just a mockup player?
The Audiobook Chapter Player Mobile App plays real sound in the browser. Its chapter engine uses the Web Audio API to synthesize calming ambient chapter tones, so there are no external MP3 or WAV files to host. Pressing Play starts audio on the user tap, the waveform bars animate while it runs, and playback speed, sleep timer, mute, skip and scrubber controls all act on that synthesized audio.

### How do I turn this template into my own audiobook or podcast app?
Set BRAND, TAGLINE, LISTENER_NAME, DAILY_GOAL_MIN and SUPPORT_EMAIL to your own values, then replace the six sample literary audiobooks, chapter lists, narrator credits and cover photographs with your catalogue. All copy, image paths and links sit in one content file, so the swap does not touch the player components. Keep the shelf filters, speed pills and bookmark controls as they are and rewrite the headlines and synopses for your titles.

### Where are the listening progress, shelves and clip bookmarks stored?
The Audiobook Chapter Player Mobile App stores shelf choices, weekly listening minutes and timestamped clip bookmarks in the browser via localStorage. Nothing is sent to a server, because the template ships with no backend and no external APIs. That means a listener's library and notes live on that device and browser only, and clearing site data resets them to the pre-seeded sample state.

### Can I add my own audio files instead of the synthesized chapter previews?
Yes. The Audiobook Chapter Player Mobile App starts from Web Audio synthesized previews, and you can point the player at your own chapter audio by extending the content and audio engine files. The transport controls, scrubber, speed pills, sleep timer and clip bookmarks are already wired to a single active playback source, so they carry over to hosted chapter files without changing the layout or the four-tab navigation.

### Does the player work offline as an installed app on a phone?
The Audiobook Chapter Player Mobile App is built as a mobile-first PWA with a native-feeling bottom tab bar and a docked mini-player, and it builds to static files in dist. The template does not include a service worker, so offline use and home-screen installation need that piece added yourself. Once served, the layout fills the viewport on phones and expands to a left rail with split player and chapter panes on desktop.

### How do I build an audiobook chapter player mobile app template with AI?
Copy the prompt from this page or run npx vibefather add audiobook-chapter-player-mobile-app, replace [BRAND], [LISTENER_NAME], [TAGLINE] and [DAILY_GOAL_MIN] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the Audiobook Chapter Player Mobile App template demo?
The Vesper Audio — Evening Chapter Listening App case was built by MiniMax M4 in MiniMax Code; the Folio & Hum — Literary Audiobook PWA case was built by Kimi K3.1 Pro in Kimi Code. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the Audiobook Chapter Player Mobile App template use?
Audiobook Chapter Player Mobile App is a single-page website template tailored for listen audio and personal library, built with Tailwind CSS, React and Vite and tactile sound, micro-interactions and mobile pwa. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the Audiobook Chapter Player Mobile App template for a client or a business?
The Audiobook Chapter Player Mobile App template prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the Audiobook Chapter Player Mobile App template work on mobile?
Yes. Every Audiobook Chapter Player Mobile App build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) · [Audiobook Chapter Player Mobile App on VibeFather](https://vibefather.ai/templates/audiobook-chapter-player-mobile-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
