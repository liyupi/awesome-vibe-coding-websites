# Editorial Documentary Podcast Network <sup>PRO</sup>

> Warm archival podcast network with live Web Audio player, synced transcript, show catalog, and editions.

<a href="https://vibefather.ai/templates/editorial-documentary-podcast-network?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/editorial-documentary-podcast-network/51b167ff-fac5-4e86-98b1-60076aad4fa6/webp.abe14e90ed.webp" width="100%" alt="Editorial Documentary Podcast Network — Editorial Audio Magazine &amp; Podcast Network built by Claude Opus 5.6"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/editorial-documentary-podcast-network?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

A refined editorial flagship website for an independent documentary audio magazine and investigative podcast network. Crafted on a tactile warm archival cream canvas with deep charcoal ink, terracotta seal highlights, and mineral pine-teal accents, it evokes the poise of an independent print monograph paired with a studio-grade browser listening experience. A persistent global mini player anchored cleanly along the bottom edge synthesizes gentle, show-specific ambient soundscapes and voice-cadence rhythms purely via the Web Audio API, paired with a scrubbable high-DPI HTML5 Canvas waveform, chapter skips, and playback speed control. Above the fold, an asymmetric broadsheet feature hero pairs a bespoke procedural editorial cover illustration with a live synced transcript reader where clicking any timestamped paragraph jumps playback directly to that beat. Visitors can filter four original documentary shows across Architecture, Design, Science, and History, browse multi-season episode ledgers that load live into the global player, compare Monthly and Annual ad-free supporter patronage tiers with an interactive RSS membership modal, and inspect a curated physical showcase of numbered 180g vinyl pressings and sewn print journals with interactive SVG sleeve art and local reservation. All shows, seasons, synced transcripts, tiers, and physical editions live in one structured TypeScript content file with zero external audio files, images, or network requests.

| | |
|---|---|
| Category | [Portfolios, Studios & Blogs](../../README.md#portfolios-studios--blogs) |
| Site type | [Blog](../../types/blog.md), [Landing Page](../../types/landing-page.md) |
| Style | [Editorial](../../styles/editorial.md), [Warm Paper](../../styles/warm-paper.md), [Contemporary Oriental Neo-Zen](../../styles/neo-chinese.md) |
| Effects | Tactile Sound, Micro-interactions, Scroll Animation |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Claude Code |
| Access | Pro — brief, stack and variables are public; [full prompt with VibeFather Pro](https://vibefather.ai/templates/editorial-documentary-podcast-network?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/editorial-documentary-podcast-network?case=51b167ff-fac5-4e86-98b1-60076aad4fa6&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/editorial-documentary-podcast-network/51b167ff-fac5-4e86-98b1-60076aad4fa6/shot_desktop.2c6f0b21ad.webp" width="100%" alt="Editorial Documentary Podcast Network — Documentary Audio Network, built by Claude Opus 5.6 in Claude Code"></a><br>
<b>Documentary Audio Network</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Claude Code · <a href="https://vibefather.ai/templates/editorial-documentary-podcast-network?case=51b167ff-fac5-4e86-98b1-60076aad4fa6&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Podcast network name | Fieldnote Audio |
| `[NETWORK_TAGLINE]` | Editorial masthead descriptor | Independent Documentary Audio & Field Journalism |
| `[FEATURED_SHOW]` | Flagship documentary show title | Timber & Resonance |
| `[ARCHIVIST_PRICE]` | Featured supporter tier monthly rate | $14 |
| `[BUREAU_CITY]` | Editorial studio cities | Montreal & Kyoto |

## How to use it

1. Get the full prompt on the [template page](https://vibefather.ai/templates/editorial-documentary-podcast-network?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) (VibeFather Pro), or read the public part in [prompt.md](prompt.md).
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- An independent investigative podcast: set the brand and tagline to your masthead, swap the four sample shows for your series, and point the supporter modal at your own membership signup.
- A university audio research lab: keep the Architecture, Design, Science and History filters, replace the show catalog with your faculty series and set the bureau city to your campus.
- A print magazine launching an audio arm: use the Vinyl & Print Editions showcase for your own numbered issues and journals, and change the archivist rate to your supporter tier.
- A sound designer's personal studio: set the featured show to your own long-form work, rewrite the transcript beats to match your episodes and keep the warm archival palette.

## FAQ

### How does the Editorial Documentary Podcast Network template play audio without any audio files?
The Editorial Documentary Podcast Network template generates every sound in the browser with the Web Audio API. A persistent mini player along the bottom edge synthesises a low-volume ambient soundscape per discipline, such as warm marimba resonance for Architecture or a soft cello-fifth drone for History, plus a quiet spoken-cadence envelope tied to the current transcript beat. Nothing loads from an external server, and playback only starts when a visitor presses Play.

### Can I replace the sample shows and transcripts with my own podcast episodes?
Yes. All shows, seasons, episode ledgers, synced transcripts, supporter tiers and physical editions live in one structured content file, so you swap the sample four-show catalog for your own documentary series without touching the layout. Rewrite each headline, paragraph and label to match your brand, keep the same length and tone, and update the brand, tagline, featured show, archivist rate and bureau city values in the prompt.

### What does the synced transcript reader do in the Editorial Documentary Podcast Network template?
The synced transcript reader sits in the hero beside the procedural cover illustration and highlights the paragraph that matches the current playback beat. Clicking any timestamped paragraph jumps playback straight to that moment, so a visitor can read along or skip to a passage. The same transcript panel updates when an episode is loaded from the season ledger into the global player.

### Can I use the Editorial Documentary Podcast Network template for a client's podcast network?
The Editorial Documentary Podcast Network template is a Pro template, so commercial and client work is covered by Pro membership. Pro shows the brief, stack and variables publicly and the full prompt to members, and the source code of the demo comes with Pro. Free templates' prompts and every DESIGN.md are licensed for personal, non-commercial use only.

### What is the best way to run the Editorial Documentary Podcast Network prompt in Claude Code?
Run the prompt in Claude Code with your own brand, tagline, featured show, archivist rate and bureau city filled in, then let the agent build the single-page site and check the result in a browser. The demo on this page was built by Claude Opus 5.6 in Claude Code. You can also add the template to a project with npx vibefather add editorial-documentary-podcast-network.

### How do I build an editorial documentary podcast network website template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add editorial-documentary-podcast-network, replace [BRAND], [NETWORK_TAGLINE], [FEATURED_SHOW] and [ARCHIVIST_PRICE] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the Editorial Documentary Podcast Network website template demo?
The Documentary Audio Network case was built by Claude Opus 5.6 in Claude Code. Each build used the published prompt with nothing added.

### What tech stack and pages does the Editorial Documentary Podcast Network website template use?
Editorial Documentary Podcast Network is a single-page website template tailored for personal branding and selling online, built with React and Tailwind CSS and tactile sound, micro-interactions and scroll animation. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the Editorial Documentary Podcast Network website template free to use?
Editorial Documentary Podcast Network is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the Editorial Documentary Podcast Network website template work on mobile?
Yes. Every Editorial Documentary Podcast Network build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More Portfolios, Studios & Blogs](../../README.md#portfolios-studios--blogs) · [Editorial Documentary Podcast Network on VibeFather](https://vibefather.ai/templates/editorial-documentary-podcast-network?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
