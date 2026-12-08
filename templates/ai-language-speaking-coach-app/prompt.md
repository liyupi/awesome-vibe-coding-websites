# AI Language Speaking Coach App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A warm, responsive mobile-first AI language speaking & conversational roleplay PWA for [BRAND] practicing [TARGET_LANGUAGE] ([LEARNER_LEVEL]). CRITICAL: NEVER draw a fake phone bezel or device mockup around the app — the browser viewport itself IS the app (at <768px mobile: sticky 4-tab bottom navigation bar with >=44px touch targets for Practice, Scenarios, Review, Progress + zero horizontal overflow; at >=768px tablet/desktop: crisp 240px left navigation rail + spacious split workspace). Warm tactile edtech palette: oat linen paper (#FBF9F5), pure card white (#FFFFFF), deep ink slate (#151922), vibrant coral-tangerine (#EA580C), fluent emerald (#0D9488), and grammar-tip indigo (#4F46E5). Opens directly into a rich, pre-populated live conversation session (never empty on load): (1) Practice Tab: Active Roleplay Chat Stage (default 'Ordering Espresso & Pastry in Lisbon' or [DEFAULT_SCENARIO]) showing coach bubble with native phrase + transliteration/translation toggle + Web Speech API 'Listen' playback button (gracefully falls back to animated speaking pulse if browser voices unavailable), inline Grammar & Natural Phrasing Upgrade Card highlighting how to sound more natural, quick-reply suggested response chips + simulated 'Hold to Speak / Send Turn' input advancing a realistic multi-turn roleplay adapter cleanly in code (zero backend), plus 'Save to Phrasebook' star button on any turn; (2) Scenarios Tab: 6 curated real-world roleplay packs (Cafe Order, Technical Interview, Airport Check-in, Doctor Visit, Apartment Viewing, Dinner Reservation) filterable by difficulty (A2 / B1 / B2) — clicking any scenario starts it immediately inside Practice; (3) Review Tab: Interactive Spaced-Repetition Phrasebook & Pronunciation Cards pre-seeded with 8 phrases + every user-starred phrase persisted in localStorage, supporting flip-to-reveal translation, Web Speech audio playback, and 'Got It / Practice Again' mastery toggles; (4) Progress Tab: Live SVG Daily Streak Ring (e.g. '12-Day Streak · 18 / 20 min goal'), 7-day weekday activity bars, Speaking Fluency / Vocabulary / Pronunciation SVG skill meters, and Target Language switcher (Spanish / Japanese / French / German) updating starter dialogue cleanly.

- Audience: Self-taught language learners, expats, travelers, and edtech product teams building conversational AI speaking coaches.
- Goal: Deliver a joyful, tactile, zero-bezel responsive language-practice PWA that works seamlessly on both 390px phones and 1440px desktops with real Web Speech playback and localStorage persistence.
- Tone: Encouraging, crisp, focused, warm — modern calm coaching without cartoonish clutter.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts.
  - Import @fontsource/plus-jakarta-sans (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx.
  - Implement src/lib/mockCoachAdapter.ts providing realistic multi-turn roleplay branches, inline grammar/phrasing upgrades, and safe window.speechSynthesis playback wrapper with visual fallback.
  - Centralize scenarios, multi-language starter phrasebooks, and learner progress metrics in src/content.ts; persist active conversation, starred phrases, and streak stats in localStorage.

## Variables
- [BRAND] — Language coach app name (default: "Parla"). Fictional AI speaking coach brand name
- [TARGET_LANGUAGE] — Default language practiced (default: "Spanish"). Default learning language
- [LEARNER_LEVEL] — Learner proficiency tier (default: "B1 Intermediate"). CEFR level badge
- [DEFAULT_SCENARIO] — Opening roleplay title (default: "Morning Cafe Order"). Active conversation scenario on initial load
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/ai-language-speaking-coach-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/ai-language-speaking-coach-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/ai-language-speaking-coach-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
