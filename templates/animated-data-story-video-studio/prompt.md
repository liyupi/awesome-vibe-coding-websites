# Animated Data Story Video Studio

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build a crisp, publication-grade Animated Data Story Video Studio for [STUDIO_NAME], preloaded with '[STORY_TITLE]' ('[CHART_MODES]', '[FORMAT_LABEL]'). Designed like a serene Swiss editorial newsroom + motion bay (`#F7F5F0` warm archival paper studio shell OR selectable dark canvas themes inside the video stage, with ultra-clean tabular numbers and zero visual clutter): (1) **4 Genuine 60fps Canvas2D Animated Chart Engines** — `Racing Horizontal Bars` (butter-smooth spring Y-axis rank overtaking, dynamic scaling axis gridlines, subtle glow pulse when a leader overtakes #1, animated tabular counter + large watermarked Stage badge), `Self-Drawing Multi-Series Line Story` (smooth tip drawing with luminous leader dots, auto-avoiding end labels, and milestone vertical annotation pins), `Animated Bubble Trajectory` (interpolated X/Y/Radius bubbles with translucent motion tails), and `Stacked Share Area Flow` (fluid animated area ribbons showing shifting market share); (2) **5 Compelling Preloaded Data Stories (Zero Real Brands, Zero Calendar Dates!)** — `Compute Efficiency Index` (invented labs: Helios, Kestrel, Vektor, Solis, Meridian, Boreal across `Phase 1 → Phase 12`), `Global EV Adoption Curve` (`Q1 → Q12` across regions), `Enterprise SaaS ARR Expansion` (`Cycle 1 → Cycle 12` across product lines), `Edge Cloud Throughput Benchmark`, and `Clean Grid Generation Mix` — each with an opening Title Slate, 2 timed Mid-Story Callout Annotations (e.g. 'Helios overtakes lead at Phase 7'), and a crisp Closing Source/CTA Slate; (3) **Live Inline Data & Story Editor** — edit title, subtitle, unit suffix (`TFLOPS`, `$M ARR`, `GW`, `%`), series names/colors, and numeric table cells live with immediate preview recomputation + CSV paste/import; (4) **4 Publication Visual Themes** (`Swiss Ivory Print`, `Financial Terminal Dark`, `Editorial Salmon Paper`, `Keynote Midnight`), plus instant `16:9 YouTube / 9:16 Reels / 1:1 LinkedIn` framing reflow; (5) **Subtle Broadcast Audio Cues (Web Audio)** — crisp soft woodblock/marimba tick on stage progression and subtle resonant bell chime whenever a series takes #1 lead (with Mute toggle); and (6) **Real Offline Export** — genuine `MediaRecorder` `.webm` video (visuals + audio ticks!), 2x High-DPI Publication `.png` snapshot, and editable `.csv` / `.json` project export.

- Audience: Data journalists, SaaS marketers, LinkedIn/YouTube creators, startup founders, and financial analysts.
- Goal: Deliver a razor-sharp, immediately practical animated data-story video studio that converts visitors at first glance with effortless editing and broadcast-grade WebM output.
- Tone: Authoritative Swiss data journalism: crisp tabular numerals, effortless overtaking physics, refined newsroom restraint.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/newsreader (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false }.
  - Bundle @fontsource/newsreader (500, 600, 700), @fontsource/inter (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) locally in src/main.tsx.
  - Architect 14+ modular TypeScript files across src/charts/ (dataTypes.ts, interpolation.ts smooth cubic & spring Y-rank overtaking solver, barRaceRenderer.ts, lineStoryRenderer.ts, bubbleOrbitRenderer.ts, stackedAreaRenderer.ts, storyDirector.ts intro/body/callout/outro sequence orchestrator on high-DPI Canvas2D across 16:9/9:16/1:1), src/audio/ (tickAudio.ts Web Audio stage ticks & #1 overtake chime with MediaStreamDestination), src/presets/ (stories.ts with 5 rich 12-stage datasets using zero real brand names or calendar years), src/store/ (storyStore.ts with live table editing & CSV import/export), src/exporters/ (webmExporter.ts), and src/components/ (TopBar.tsx, ChartStage.tsx, DataTableDrawer.tsx, StyleInspector.tsx, StoryTimeline.tsx, ExportModal.tsx).
  - Open pre-scrubbed at an exciting mid-race climax frame (e.g. Phase 8, ~62% progress) with bold Swiss-editorial racing bars mid-overtake, crisp callout annotation visible, and tabular numbers aligned so the initial QA screenshot looks immediately publication-ready!
  - Verify all 4 chart modes, all 5 stories, all 4 themes, 16:9/9:16/1:1 ratios, inline table editing, Play/Scrub transport, and Export modal at 1440x900, 1920x1080, and 390x844 mobile in Playwright.

## Variables
- [STUDIO_NAME] — Studio brand name (default: "KinoChart"). Invented data-video studio name
- [STORY_TITLE] — Default data story (default: "Compute Efficiency Index · Stage Race"). Initial chart story headline
- [CHART_MODES] — Supported chart types (default: "Bar Race · Line · Bubble · Area"). Summary of animated chart engines
- [FORMAT_LABEL] — Export ratio specs (default: "16:9 · 9:16 · 1:1 WebM"). Video format badge
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/animated-data-story-video-studio in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/animated-data-story-video-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/animated-data-story-video-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
