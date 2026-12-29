# Mobile Voice Chat Input Waveform Bar

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build a standalone, zero-chrome Mobile Voice Chat Input Waveform Bar UI component for [BRAND] centered on a clean pure solid light studio canvas (#F6F7F9). Pairs a compact playable voice-message preview stack above a smoothly morphing mobile messaging composer capsule for [RECIPIENT_NAME] that transitions seamlessly between text input (with an expanding '+' 4-tile frosted attachment tray: Photo, Location, File, Poll) and live voice-recording mode featuring 60fps oscillating emerald waveform bars, live monospace elapsed timer, pointer-tracked slide-left-to-cancel vivid coral trash lock, slide-up hands-free lock, and playable scrubbable voice-note bubbles. Includes a compact floating Controls & Code pill strictly at fixed bottom-4 right-4 tagged with data-vf-stage-chrome.

- Audience: Frontend developers, mobile web product teams, and interaction designers looking for a tactile drop-in messaging input bar with live voice waveform recording, attachment tray morphing, and interactive audio bubble playback.
- Goal: Present a museum-grade mobile messaging input bar opening directly in its signature high-recognition live waveform state paired with a playable recorded voice bubble on a zero-chrome studio stage, supporting hold-to-talk slide-to-cancel gestures, attachment sending, waveform scrubbing, and one-click TSX export.
- Tone: Frosted daylight craft — clean porcelain surfaces, crisp emerald acoustic energy, high-contrast graphite slate, and butter-smooth capsule morphs.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts so dist/ runs cleanly as static files from any subpath.
  - Import @fontsource/plus-jakarta-sans (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) directly in src/main.tsx.
  - Centralize sample messages, pre-recorded waveform amplitudes, attachment tile specs, and variable bindings ([BRAND], [RECIPIENT_NAME], [SAMPLE_PROMPT], [INPUT_PLACEHOLDER]) in src/content.ts.
  - Implement the standalone reusable component in src/components/VoiceChatInputBar.tsx using 60fps requestAnimationFrame procedural acoustic envelope synthesis for live waveform bars (never triggering browser microphone permission popups), unified Pointer Events for hold-to-talk slide-left-to-cancel and slide-up hands-free lock, smooth spring capsule morphing, and interactive click-to-scrub voice bubble playback.
  - Synthesize soft Web Audio API recording start/stop chirps, trash cancel ticks, send pops, and subtle harmonic voice-note playback pulses in src/audio.ts (starts only after user gesture, toggleable in Controls).
  - Provide a clean copyable standalone VoiceChatInputBar.tsx source snippet in src/codeSnippet.ts for the bottom-right Code drawer.

## Variables
- [BRAND] — Fictional workspace label (default: "Verve Audio"). Displayed in the HTML <title> and inside the Code drawer header comment.
- [RECIPIENT_NAME] — Conversation contact name (default: "Owen Mercer"). Used inside the input placeholder and subtle voice-note metadata.
- [SAMPLE_PROMPT] — Incoming message preview text (default: "Can you share the final booth mix notes before soundcheck?"). Short natural message displayed above the playable voice bubble.
- [INPUT_PLACEHOLDER] — Text composer placeholder string (default: "Message Owen Mercer..."). Shown inside the text composer when idle.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/mobile-voice-chat-input-waveform-bar in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/components/mobile-voice-chat-input-waveform-bar?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/mobile-voice-chat-input-waveform-bar · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
