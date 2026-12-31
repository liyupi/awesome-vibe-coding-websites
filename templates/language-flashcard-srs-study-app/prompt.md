# Spaced-Repetition Language Study App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A focused, warm-paper editorial spaced-repetition (SRS) language study web application built for [BRAND]. It combines tactile 3D-flip vocabulary cards across Japanese, Spanish, French, and German decks with genuine SM-2 Again/Hard/Good/Easy interval scheduling, procedural Web Speech pronunciation playback with a toggleable phonetic and syllable breakdown, an interactive SVG forgetting-and-retention curve paired with a 10-week rolling review heatmap, and a complete deck editor with JSON import/export and localStorage persistence. Delivered as a true three-breakpoint responsive mobile-first web app with a mobile bottom tab bar and an adaptive tablet/desktop editorial rail — never enclosed in a fake phone frame.

- Audience: Self-directed language learners, polyglots, university students, and educators seeking a calm, distraction-free, offline-capable spaced-repetition study studio.
- Goal: Make every review session feel like turning fine archival index cards at a quiet reading desk while giving learners transparent visibility into SM-2 scheduling intervals, phonetic pronunciation, memory retention curves, and portable JSON decks.
- Tone: Calm, literary, attentive, and archival — crisp letterpress clarity, tactile paper depth, zero cartoon mascots, and zero gamified noise.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/newsreader (OFL-1.1), @fontsource/dm-sans (OFL-1.1), @fontsource/ibm-plex-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false, outDir: 'dist' } for clean static subpath hosting with zero source maps.
  - Import @fontsource/newsreader (400, 500, 600, 700), @fontsource/dm-sans (400, 500, 600, 700), and @fontsource/ibm-plex-mono (400, 500, 600) in src/main.tsx; map them in tailwind.config.js to font-serif, font-sans, and font-mono with clean CJK serif fallbacks for Japanese kanji and kana.
  - Centralize all brand strings, learner profile defaults, the 4 preloaded language decks (Japanese, Spanish, French, German — 8 carefully curated realistic cards each, 32 cards total with target term, reading/kana or morphemes, IPA phonetics, syllables, part of speech, English meaning, nuance note, example sentence, example translation, and initial SM-2 metadata), and rolling 10-week heatmap seed counts in a single src/content.ts file.
  - Implement genuine SM-2 scheduling logic in src/lib/srs.ts that computes preview intervals and updated repetitions, easeFactor (floor 1.30), intervalDays, and card status ('new' | 'learning' | 'review' | 'mature') for Again, Hard, Good, and Easy grades.
  - Implement pronunciation playback in src/lib/speech.ts using the browser Web Speech API (window.speechSynthesis with language tags ja-JP, es-ES, fr-FR, de-DE and live 1.0x / 0.7x playback rate), paired with a clean procedural Web Audio API acoustic fallback and subtle paper-flip / rating chimes in src/lib/audio.ts. Never start AudioContext before a user gesture, keep volume gentle (<= 0.08), and expose a persistent mute toggle.
  - Implement hash routing (#/, #/decks, #/retention, #/editor) synced with window.location.hash and versioned localStorage persistence in src/lib/storage.ts covering all decks, SM-2 card state, session review counts, rolling heatmap updates, active deck, phonetic toggle, playback rate, and audio mute state, plus JSON deck import/export and Reset Demo Library.
  - Apply font-variant-numeric: tabular-nums on all SM-2 intervals, ease factors, review counts, and retention chart axes, and honor prefers-reduced-motion: reduce (degrading 3D card rotation into a crisp 150ms cross-fade).

## Variables
- [BRAND] — App brand name (default: "LexiPulse"). Fictional language study app brand displayed in the editorial rail, header mark, and document title.
- [LEARNER_NAME] — Learner first name (default: "Elena"). Fictional learner name displayed in the calm study session header and retention summary.
- [DEFAULT_DECK] — Initial active language deck (default: "Japanese"). Which of the four preloaded language decks opens first on load: Japanese, Spanish, French, or German.
- [DAILY_GOAL] — Daily card review target (default: "25"). Numeric daily target for card reviews used to compute the study goal progress ring and completion bar.
- [TTS_ACCENT_SPEED] — Default pronunciation playback rate (default: "1.0"). Initial speech synthesis playback rate ('1.0' for natural pace or '0.7' for slower articulation); learners can toggle live.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/spaced-repetition-language-study-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/language-flashcard-srs-study-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/language-flashcard-srs-study-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
