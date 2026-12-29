# Cassette Tape Audio Deck Widget <sup>PRO</sup>

> Tactile late-70s cassette deck with smoked-glass spinning reels, amber CRT VU meters, beveled keys, and live analog Web Audio.

<a href="https://vibefather.ai/templates/cassette-tape-audio-deck-widget?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/cassette-tape-audio-deck-widget/dcabc3fb-27c3-4289-b057-2742933d929c/webp.1e0d4154f0.webp" width="100%" alt="Cassette Tape Audio Deck Widget — Cassette-Futurism Tape Deck &amp; Amber VU UI built by Claude Opus 5.6"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/cassette-tape-audio-deck-widget?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Cassette Tape Audio Deck Widget is a Pure Studio Stage analog-futurist hardware audio player centered on a matte anodized slate canvas with zero surrounding studio headers, marketing copy, or footers. Sculpted with late-70s aerospace industrial precision, the compact brushed-slate enclosure houses a recessed smoked-glass cassette bay displaying an original magnetic cassette shell with two smooth 60fps spinning six-spoked tape reels whose visible dark magnetic tape packs dynamically shift diameter as playback progresses. Above and beside the bay sit a glowing amber CRT phosphor telemetry strip showing the live tabular tape counter — opening poised at 01:24 / 04:00 — paired with dual-channel Left and Right amber phosphor VU level meters that dance organically with live audio output. Five beveled physical transport keys along the lower deck — PLAY, PAUSE, REW, FF, and EJECT — click with mechanical latching depth and synthesized solenoid relay clacks. Pressing PLAY launches a genuine Web Audio warm analog polyphonic chord progression shaped through subtle tape-warmth lowpass filtering and gentle pitch-wow drift (with an instant mute toggle), while REW and FF rapidly spin the spoked spools with high-speed motor feedback, and EJECT smoothly unlatches the smoked-glass cassette door. Crafted in React, TypeScript, and Tailwind CSS with self-hosted Space Grotesk, IBM Plex Sans, and JetBrains Mono fonts and zero external network requests, it neatly folds Mute, Controls, and a copyable shadcn and Tailwind React TypeScript snippet into a collapsed bottom-right corner capsule carrying data-vf-stage-chrome.

| | |
|---|---|
| Category | [Games, 3D & Interactive Toys](../../README.md#games-3d--interactive-toys) |
| Site type | [Interactive Toy](../../types/toy.md), [Visual Generator](../../types/visual-asset.md) |
| Style | [Cassette Futurism](../../styles/cassette-futurism.md), [Retro](../../styles/retro.md), [Tactile](../../styles/tactile.md) |
| Effects | Micro-interactions, Tactile Sound |
| Stack | Vite 6 + React 19 + TypeScript + Tailwind CSS 4 + lucide-react + @tailwindcss/vite |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Claude Code |
| Access | Pro — brief, stack and variables are public; [full prompt with VibeFather Pro](https://vibefather.ai/templates/cassette-tape-audio-deck-widget?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/cassette-tape-audio-deck-widget?case=dcabc3fb-27c3-4289-b057-2742933d929c&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/cassette-tape-audio-deck-widget/dcabc3fb-27c3-4289-b057-2742933d929c/shot_desktop.1f067926d3.webp" width="100%" alt="Cassette Tape Audio Deck Widget — Anodized orbital magnetic tape deck, built by Claude Opus 5.6 in Claude Code"></a><br>
<b>Anodized orbital magnetic tape deck</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Claude Code · <a href="https://vibefather.ai/templates/cassette-tape-audio-deck-widget?case=dcabc3fb-27c3-4289-b057-2742933d929c&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Fictional Audio Hardware Maker | Vektor Dynamics |
| `[MODEL_CODE]` | Deck Serial / Chassis Designation | CT-78 · ANALOG TRANSPORT |
| `[TAPE_TITLE]` | Cassette Shell Label Title | ORBITAL DRIFT · SIDE A |
| `[TAPE_SPEC]` | Magnetic Tape Formulation Tag | CR-O2 · C-60 · DOLBY OFF |

## How to use it

1. Get the full prompt on the [template page](https://vibefather.ai/templates/cassette-tape-audio-deck-widget?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) (VibeFather Pro), or read the public part in [prompt.md](prompt.md).
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- An indie synth label: set [BRAND] to your imprint, [TAPE_TITLE] to a release name and rewrite the three tape programs to match your tracks.
- A music portfolio for a producer: keep the deck as the landing view, point [TAPE_SPEC] at your studio name and link the code drawer to your contact page.
- A retro audio gear shop: set [MODEL_CODE] to a product serial and swap the EJECT status cue for a link to the product listing.
- An audio design classroom demo: keep the default programs and have students change the filter warmth, reel speeds and VU meter colors to hear the difference.

## FAQ

### Where does the audio come from in the Cassette Tape Audio Deck Widget?
The Cassette Tape Audio Deck Widget makes all of its sound in the browser with the Web Audio API, so there are no audio files to host and no network requests. Pressing PLAY starts a warm polyphonic chord progression built from detuned oscillators through a lowpass filter with slow tape-wow pitch drift. Every transport key adds a short synthesized solenoid relay clack, and REW and FF add a muted motor whirr.

### Can I change the cassette label, brand and deck serial on the Cassette Tape Audio Deck Widget?
Yes. The Cassette Tape Audio Deck Widget prompt exposes four variables: [BRAND] for the maker name stamped on the faceplate, [MODEL_CODE] for the chassis designation printed at the top-right bezel, [TAPE_TITLE] for the title on the cassette shell label behind the smoked glass, and [TAPE_SPEC] for the tape formulation line. The defaults are Vektor Dynamics, CT-78 · ANALOG TRANSPORT, ORBITAL DRIFT · SIDE A and CR-O2 · C-60 · DOLBY OFF.

### What does the amber CRT display and the cassette window actually show during playback?
The Cassette Tape Audio Deck Widget shows a sunken amber CRT telemetry visor with a tabular tape counter that opens at 01:24 / 04:00, a transport status badge, a slim seek bar, and dual-channel Left and Right VU meters with peak-hold dots driven by live audio levels. Behind the smoked-glass bay, two six-spoked reels spin and the visible tape packs shift diameter as the counter moves.

### How do I drop the Cassette Tape Audio Deck Widget into my own React project?
The Cassette Tape Audio Deck Widget demo keeps the deck separate from the corner capsule, and the collapsed corner controls include a code drawer with a copyable shadcn and Tailwind CSS snippet written in React and TypeScript. Copy that snippet into your project, then replace the brand, model code and tape label text with your own. The deck is one page with no header, footer or marketing copy, so it sits on any slate background.

### Can I add my own tape programs or adjust the warmth and flutter of the synth?
The Cassette Tape Audio Deck Widget ships with three selectable tape programs in its Controls popover, and the prompt describes the chord progressions for each one, so you can rewrite those progressions or add a fourth in your own build. The same popover includes a Tape Warmth and Flutter toggle that turns the lowpass filtering and pitch-wow drift on or off, plus a reset that returns the counter to 01:24.

### How do I build a cassette tape audio deck widget website template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add cassette-tape-audio-deck-widget, replace [BRAND], [MODEL_CODE], [TAPE_TITLE] and [TAPE_SPEC] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the Cassette Tape Audio Deck Widget website template demo?
The Anodized orbital magnetic tape deck case was built by Claude Opus 5.6 in Claude Code. Each build used the published prompt with nothing added.

### What tech stack and pages does the Cassette Tape Audio Deck Widget website template use?
Cassette Tape Audio Deck Widget is a single-page website template tailored for fun & play and showcasing work, built with React and Tailwind CSS and micro-interactions and tactile sound. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the Cassette Tape Audio Deck Widget website template free to use?
Cassette Tape Audio Deck Widget is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the Cassette Tape Audio Deck Widget website template work on mobile?
Yes. Every Cassette Tape Audio Deck Widget build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More Games, 3D & Interactive Toys](../../README.md#games-3d--interactive-toys) · [Cassette Tape Audio Deck Widget on VibeFather](https://vibefather.ai/templates/cassette-tape-audio-deck-widget?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
