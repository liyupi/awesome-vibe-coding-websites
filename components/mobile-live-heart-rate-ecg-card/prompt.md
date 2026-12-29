# Mobile Live Heart-Rate ECG Card

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure zero-chrome standalone Mobile Live Wearable ECG & Heart-Rate Monitor Widget for [BRAND] ('[WIDGET_TITLE]', resting baseline [DEFAULT_BPM] BPM, HRV [DEFAULT_HRV], recovery [RECOVERY_SCORE]) centered cleanly on an obsidian studio canvas (#090B10). Features a real-time 60fps HTML5 Canvas phosphor P-QRS-T ECG sweep with glowing persistence cursor, an animated rolling tabular BPM odometer synchronized with a systolic pulsing heart icon, interactive Rest / Brisk / Peak heart-zone simulator pills, and a compact scrubbable 6h recovery sparkline — paired with ONE compact dark-glass Controls & Code pill strictly at fixed bottom-4 right-4 tagged with data-vf-stage-chrome.

- Audience: Design engineers, biometric UI specialists, and frontend developers building real-time Canvas oscilloscope visualizations and dark precision-volt mobile widgets in React and TypeScript.
- Goal: Deliver one singular, museum-grade dark precision-volt live ECG & heart-rate monitor widget at authentic mobile proportions with zero outer chrome, authentic mathematical P-QRS-T Canvas phosphor persistence, smooth zone transitions, scrubbable 6h recovery sparkline, and copyable self-contained TSX/CSS snippets.
- Tone: Precision dark SaaS instrumentation infused with electric volt telemetry, crisp medical oscilloscope rigor, high-contrast obsidian depth, and organic cardiac pulse craft.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false, target: 'es2020' } so static assets resolve cleanly on any subpath with zero source maps.
  - Import @fontsource/space-grotesk (500, 600, 700) and @fontsource/jetbrains-mono (400, 500, 600, 700) in src/main.tsx and map sans/display and mono in tailwind.config.ts.
  - Centralize all default variables ([BRAND], [WIDGET_TITLE], [DEFAULT_BPM], [DEFAULT_HRV], [RECOVERY_SCORE]), the 3 heart-zone simulator presets (Rest: [DEFAULT_BPM] BPM / Electric Volt #C8FF2E / Zone 1; Brisk: 118 BPM / Instrument Cyan #38BDF8 / Zone 3; Peak: 166 BPM / Signal Coral #FB7185 / Zone 5), 25-point 6-hour relative recovery series ('-6h' through 'Now'), and clean copyable TSX & CSS snippets inside src/content.ts.
  - Implement an authentic Gaussian-sum P-QRS-T cardiac waveform generator and 60fps high-DPI HTML5 Canvas phosphor sweep renderer in src/components/EcgCanvas.tsx: pre-populate the entire ring buffer on mount so frame 0 already renders a complete razor-sharp ECG trace, advance the luminous cursor smoothly left-to-right with a narrow dark erase gap ahead of the beam and exponential luminance decay behind it, and trigger an R-peak callback each heartbeat to synchronize the heart icon pulse and optional subtle Web Audio cardiac beep.
  - Implement a zero-dependency Web Audio API cardiac monitor pulse synthesizer in src/lib/ecgAudio.ts (strictly muted/inactive until the user explicitly toggles sound on after a user gesture) synthesizing a gentle filtered medical sine blip on R-peak crossings and subtle UI zone-switch clicks.
  - Build an animated vertical-rolling tabular digit odometer in src/components/BpmOdometer.tsx and a pointer-scrubbable SVG 6h recovery sparkline in src/components/RecoverySparkline.tsx, honoring `@media (prefers-reduced-motion: reduce)` with crisp static calibrated traces and immediate numeric transitions.

## Variables
- [BRAND] — Fictional biometric wearable brand (default: "VeloPulse"). Short invented biometric sensor brand shown subtly in the widget top header.
- [WIDGET_TITLE] — ECG widget header title (default: "Live ECG Monitor"). Concise instrument title beside the Lead I telemetry badge.
- [DEFAULT_BPM] — Default resting heart rate (BPM) (default: "64"). Starting resting heart rate integer rendered on the pulsing BPM odometer on load.
- [DEFAULT_HRV] — Default resting HRV readout (default: "74 ms"). Baseline heart-rate variability value displayed beside recovery score.
- [RECOVERY_SCORE] — Default readiness recovery percentage (default: "92%"). Highlighted Electric Volt readiness metric shown in the upper telemetry pair.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/mobile-live-heart-rate-ecg-card in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/components/mobile-live-heart-rate-ecg-card?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/mobile-live-heart-rate-ecg-card · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
