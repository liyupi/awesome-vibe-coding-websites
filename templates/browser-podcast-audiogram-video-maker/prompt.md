# Browser Podcast Audiogram Video Maker

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build a creator-favorite, zero-backend browser podcast audiogram and animated karaoke-caption video studio for [BRAND], preloaded with [SHOW_TITLE] — '[EPISODE_HEADLINE]' hosted by [HOST_NAME]. Creators can load any local MP3/WAV/M4A/OGG audio clip OR test immediately with 3 built-in rich procedural Web Audio spoken-rhythm and ambient-synth podcast demo tracks with synced word-level transcripts. Users switch across 5 reactive waveform visualizers (Circular Halo, Precision Equalizer Bars, Silk Ribbon, Dual Mirror, Pulse Dot Matrix), edit live word-by-word highlighted kinetic karaoke captions, customize episode cover artwork (4 procedural editorial plates or custom image upload), flip between 16:9 landscape, 9:16 vertical reel, and 1:1 square aspect ratios, dial in custom broadcast brand colors, trim clips on an interactive waveform scrubber, and export watermark-free 60fps MediaRecorder WebM videos (muxing live Web Audio when active) plus crisp 2x high-DPI PNG episode cover cards completely offline in the browser.

- Audience: Podcast hosts, independent audio producers, newsletter creators, social media video editors, and creative studios turning spoken highlights into shareable video clips.
- Goal: Open immediately into a live, visually alive dark editorial broadcast stage where the reactive waveform pulses and word-by-word karaoke captions animate cleanly from the first second, allowing creators to customize, audition with Web Audio, and export WebM video or 2x PNG stills offline.
- Tone: Dark cinematic editorial broadcast — magazine-grade serif elegance paired with precision audio-desk instrumentation, warm vermilion-and-amber stage lighting, and zero visual clutter.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so static hosting works cleanly under any subpath with zero source maps.
  - Configure Tailwind CSS theme tokens for deep vinyl charcoal (#09080C), warm broadcast obsidian (#131118), smoked velvet elevated surface (#1C1924), ivory editorial ink (#F6F1EA), warm muted stone (#9C94A8), signal vermilion (#FF5436), studio amber gold (#F5A623), and acoustic teal (#2DD4BF).
  - Import @fontsource/fraunces (500, 600, 700), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500) directly in src/main.tsx with zero external font CDN calls.
  - Centralize all studio copy, variable defaults ([BRAND], [SHOW_TITLE], [EPISODE_HEADLINE], [HOST_NAME], [EXPORT_PREFIX]), 3 built-in procedural podcast demo track metadata and word-level karaoke scripts, 5 visualizer definitions, 5 broadcast color themes, 4 procedural cover artwork styles, aspect ratio export dimensions, 4 starter template recipes, and keyboard shortcuts inside a single src/content.ts module.
  - Architect the audiogram & audio studio cleanly into modular TypeScript engines: src/studio/demoAudioEngine.ts (zero-external-file Web Audio synthesizer that builds 3 distinct realistic AudioBuffers in code—combining warm studio lo-fi/ambient chord beds with formant-filtered spoken-cadence syllable envelopes matched tightly to each track's word timestamps—plus custom local audio file decodeAudioData loader, waveform peak extractor, AnalyserNode FFT reader, and MediaStreamAudioDestinationNode tap for WebM export), src/studio/visualizers.ts (5 studio-grade Canvas2D reactive waveform renderers: Circular Halo, Precision Equalizer Bars with peak-hold caps, Silk Ribbon multi-harmonic waves, Dual Mirror symmetrical broadcast crest, and Pulse Dot Matrix quantized LED columns), src/studio/coverArtworks.ts (4 crisp 2x high-DPI procedural editorial cover art renderers: Vinyl Grooves, Bauhaus Sunburst, Acoustic Topographic, Nocturne Monogram, plus safe same-origin FileReader cover image cover-cropper), src/studio/captionEngine.ts (word-level timestamp aligner, proportional auto-retimer when user edits transcript text, and 4 animated karaoke render styles: Vermilion Pill, Amber Glow Sweep, Editorial Underline, and Minimal Fade), src/studio/compositor.ts (deterministic 60fps HTML5 Canvas audiogram compositor adapting layout geometry cleanly across 16:9, 9:16, and 1:1 aspect ratios with film-grain texture, ambient radial bloom, cover plate, show header, progress rail, active visualizer, and word-highlighted karaoke captions), and src/studio/exporter.ts (offline 60fps MediaRecorder WebM recorder combining canvas.captureStream(60) with live audio MediaStreamTrack when unmuted/playing + MIME negotiation and 2x high-DPI PNG still exporter).
  - First-Frame Liveness & Audio Policy Rule: NEVER autoplay audible Web Audio before a user gesture. On initial mount, run a smooth 60fps silent preview clock advancing across Track 1 using deterministic spoken-cadence synthetic spectrum frames synced with the karaoke word cues so the live Canvas audiogram is visibly pulsing and highlighting words right away. Clicking 'Play Audio' (or pressing Space) initializes/resumes AudioContext cleanly, unlocks audible playback through AnalyserNode, and toggles sound with a clear volume/mute control in the top bar.
  - Ensure uploaded custom audio files and custom cover images load strictly via ArrayBuffer / FileReader data URLs in browser memory so Canvas2D 2x PNG and 60fps WebM exports never taint or throw CORS errors.
  - Create ASSETS.md at project root documenting all self-hosted Fontsource packages, Lucide icons, and 100% procedural Canvas2D / Web Audio assets.

## Variables
- [BRAND] — Studio brand name (default: "WaveReel Studio"). Fictional podcast audiogram studio name displayed in the header, browser title, and footer.
- [SHOW_TITLE] — Default podcast show name (default: "The Signal Dispatch"). Fictional podcast show title shown on the audiogram canvas badge and cover artwork.
- [EPISODE_HEADLINE] — Default episode title (default: "Designing Interfaces That Breathe With Voice"). Editorial episode headline rendered inside the audiogram layout and editable live.
- [HOST_NAME] — Default host or speaker name (default: "Elena Vance"). Fictional host attribution shown alongside the episode badge and transcript header.
- [EXPORT_PREFIX] — Export filename prefix (default: "wavereel-audiogram"). Lowercase slug prefix used when saving 60fps WebM videos and 2x PNG episode cards.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/browser-podcast-audiogram-video-maker in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/browser-podcast-audiogram-video-maker?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/browser-podcast-audiogram-video-maker · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
