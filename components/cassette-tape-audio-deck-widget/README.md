# Cassette Tape Audio Deck Widget <sup>PRO</sup>

> Tactile late-70s cassette deck with smoked-glass spinning reels, amber CRT VU meters, beveled keys, and live analog Web Audio.

<a href="https://vibefather.ai/components/cassette-tape-audio-deck-widget?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/cassette-tape-audio-deck-widget/dcabc3fb-27c3-4289-b057-2742933d929c/webp.1e0d4154f0.webp" width="100%" alt="Cassette Tape Audio Deck Widget — Cassette-Futurism Tape Deck &amp; Amber VU UI built by Claude Opus 5.6"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/components/cassette-tape-audio-deck-widget?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Cassette Tape Audio Deck Widget is a Pure Studio Stage analog-futurist hardware audio player centered on a matte anodized slate canvas with zero surrounding studio headers, marketing copy, or footers. Sculpted with late-70s aerospace industrial precision, the compact brushed-slate enclosure houses a recessed smoked-glass cassette bay displaying an original magnetic cassette shell with two smooth 60fps spinning six-spoked tape reels whose visible dark magnetic tape packs dynamically shift diameter as playback progresses. Above and beside the bay sit a glowing amber CRT phosphor telemetry strip showing the live tabular tape counter — opening poised at 01:24 / 04:00 — paired with dual-channel Left and Right amber phosphor VU level meters that dance organically with live audio output. Five beveled physical transport keys along the lower deck — PLAY, PAUSE, REW, FF, and EJECT — click with mechanical latching depth and synthesized solenoid relay clacks. Pressing PLAY launches a genuine Web Audio warm analog polyphonic chord progression shaped through subtle tape-warmth lowpass filtering and gentle pitch-wow drift (with an instant mute toggle), while REW and FF rapidly spin the spoked spools with high-speed motor feedback, and EJECT smoothly unlatches the smoked-glass cassette door. Crafted in React, TypeScript, and Tailwind CSS with self-hosted Space Grotesk, IBM Plex Sans, and JetBrains Mono fonts and zero external network requests, it neatly folds Mute, Controls, and a copyable shadcn and Tailwind React TypeScript snippet into a collapsed bottom-right corner capsule carrying data-vf-stage-chrome.

| | |
|---|---|
| Asset kind | [Standalone UI Component](../README.md) |
| Style | Cassette Futurism, Retro, Tactile |
| Effects | Micro-interactions, Tactile Sound |
| Stack | Vite 6 + React 19 + TypeScript + Tailwind CSS 4 + lucide-react + @tailwindcss/vite |
| shadcn CLI | `npx shadcn@latest add https://vibefather.ai/r/cassette-tape-audio-deck-widget.json` |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Claude Code |
| Access | Pro — brief, stack and variables are public; [full prompt & source with VibeFather Pro](https://vibefather.ai/components/cassette-tape-audio-deck-widget?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/components/cassette-tape-audio-deck-widget?case=dcabc3fb-27c3-4289-b057-2742933d929c&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/cassette-tape-audio-deck-widget/dcabc3fb-27c3-4289-b057-2742933d929c/shot_desktop.1f067926d3.webp" width="100%" alt="Cassette Tape Audio Deck Widget — Anodized orbital magnetic tape deck, built by Claude Opus 5.6 in Claude Code"></a><br>
<b>Anodized orbital magnetic tape deck</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Claude Code · <a href="https://vibefather.ai/components/cassette-tape-audio-deck-widget?case=dcabc3fb-27c3-4289-b057-2742933d929c&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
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

1. Install via your Pro `@vibefather` shadcn Registry or get the full prompt on the [component page](https://vibefather.ai/components/cassette-tape-audio-deck-widget?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto).
2. Replace the `[VARIABLES]` with your own brand, labels and palette.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent to adapt to React, Vue, Svelte or plain HTML. [DESIGN.md](DESIGN.md) holds the standalone tokens.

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

### How do I install or reuse the Cassette Tape Audio Deck Widget UI component in my project?
Run npx shadcn@latest add https://vibefather.ai/r/cassette-tape-audio-deck-widget.json for direct React + Tailwind integration, or copy the full Pro prompt (npx vibefather add cassette-tape-audio-deck-widget) and replace [BRAND], [MODEL_CODE], [TAPE_TITLE] and [TAPE_SPEC] inside Claude Code, Cursor, or Codex.

### Does Cassette Tape Audio Deck Widget work with Vue, Svelte, Ant Design, or non-shadcn apps?
Yes. Alongside React/Tailwind source and shadcn Registry JSON, Cassette Tape Audio Deck Widget includes a framework-agnostic prompt and Google Labs DESIGN.md tokens so any AI coding agent can adapt the exact physics, surfaces, and states to your stack.

### Is the Cassette Tape Audio Deck Widget component free or Pro?
You can play with the live Cassette Tape Audio Deck Widget demo and copy its DESIGN.md for free. The complete prompt, downloadable source code, private shadcn Registry access, and commercial client-delivery license come with VibeFather Pro.

---

[← All assets](../../README.md) · [All UI components](../README.md) · [Cassette Tape Audio Deck Widget on VibeFather](https://vibefather.ai/components/cassette-tape-audio-deck-widget?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
