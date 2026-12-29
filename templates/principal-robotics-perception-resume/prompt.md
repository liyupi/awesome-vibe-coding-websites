# Principal Robotics Perception Resume

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build a dual-mode Swiss precision-engineering interactive web CV and strict A4 ATS print-ready resume for [BRAND], a [ROLE_TITLE] currently leading perception at [PRIMARY_LAB] in [LOCATION], featuring an interactive LiDAR/SLAM architecture drawer, sensor-fusion latency budgets, filterable publications and patents, open-source C++ and Rust crates, and a 1-click Print / Save PDF mode toggle.

- Audience: Principal robotics engineers, SLAM and computer vision researchers, autonomous systems leads, and technical recruiters or engineering VPs evaluating senior perception talent.
- Goal: Present hard real-time perception benchmarks, sensor-fusion architectures, patents, and C++ systems with unmistakable Swiss clarity on screen while guaranteeing an immaculate, ATS-friendly 1–2 page monochrome A4 PDF straight from browser Print.
- Tone: Rigorous, measured, Swiss-editorial, data-grounded, and quietly authoritative.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so relative assets work cleanly from any static path with no source maps.
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx and configure Tailwind fontFamily tokens display, sans, and mono.
  - Centralize 100% of candidate identity, metrics, career roles (using tenure durations rather than calendar years), perception architecture specs, publications, patents, open-source crates, skill matrix, and education inside src/content.ts so users can customize every field in two minutes.
  - Create a dedicated src/print.css imported after Tailwind that defines @page { size: A4 portrait; margin: 12mm 14mm; } and strict @media print rules: forces white background and crisp black text, hides all .no-print interactive controls/drawers/dark viewports, switches layout to a clean single-column ATS flow, and prevents awkward splits with break-inside: avoid on experience, system, and publication blocks.
  - Implement an interactive top-bar mode state ('web' | 'ats-print') so users can preview the exact single-column A4 ATS sheet live on screen before clicking 'Print / Save PDF' (window.print()).

## Variables
- [BRAND] — Candidate Full Name (default: "Dr. Henrik Lindholm"). Full name displayed in the Swiss masthead and A4 ATS print header
- [ROLE_TITLE] — Target Engineering Role (default: "Principal Robotics & SLAM Perception Engineer"). Headline role title beneath the candidate name
- [LOCATION] — Location & Availability (default: "Zurich, Switzerland · Open to Relocation"). City, country, and mobility summary
- [CONTACT_EMAIL] — Contact Email (default: "henrik@lindholm-perception.example"). Primary contact address in the contact drawer and ATS print header
- [PRIMARY_LAB] — Current Organization (default: "Helvetia Autonomous Systems"). Invented current robotics laboratory or engineering company (never use a real company name)
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/principal-robotics-perception-resume in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/principal-robotics-perception-resume?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/principal-robotics-perception-resume · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
