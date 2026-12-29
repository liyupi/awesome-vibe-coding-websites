# Commercial 3D Film Production House

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A flagship dark tactical portfolio website for [BRAND], a commercial 3D motion and product film production house featuring a live procedural Three.js WebGL director reel stage with real-time Shaded/Clay/Wireframe pass switching, hover frame-scrubbing case studies with wireframe breakdown wipes, studio pipeline schematics, and an interactive commercial production budget and timeline estimator.

- Audience: Brand creative directors, hardware and industrial launch teams, creative agencies, and executive producers commissioning flagship 3D launch films.
- Goal: Demonstrate immediate real-time 3D craft and lookdev mastery in the hero, let producers inspect shot-by-shot wireframe breakdowns, and scope realistic production budgets and timelines interactively.
- Tone: Surgical, cinematic, tactical, uncompromising studio telemetry — disciplined precision rather than vague agency fluff.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/syne (OFL-1.1), @fontsource/space-grotesk (OFL-1.1), @fontsource/ibm-plex-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts.
  - Import @fontsource/syne (600, 700, 800), @fontsource/space-grotesk (400, 500, 600, 700), and @fontsource/ibm-plex-mono (400, 500, 600) in src/main.tsx.
  - Centralize studio copy, 3D reel scene definitions, 4 commercial film case studies, pipeline stages, estimator rates, and studio offices in src/content.ts keyed off [BRAND], [BRAND_SLUG], [HEADLINE], [PRIMARY_CTA], and [CONTACT_EMAIL].
  - In src/components/DirectorReelStage.tsx, initialize THREE.WebGLRenderer({ antialias: true, alpha: false, powerPreference: 'default' }) — NEVER pass failIfMajorPerformanceCaveat: true — and wrap context initialization in try/catch with an automatic procedural 2D Canvas 3D-projection wireframe/shaded fallback renderer so the stage is never blank under software rendering.
  - Properly dispose Three.js geometries, materials, and renderer on component unmount and clamp pixelRatio to Math.min(window.devicePixelRatio, 2).

## Variables
- [BRAND] — Studio name (default: "Kestrel Kinetics"). Invented name for the commercial 3D film production house.
- [BRAND_SLUG] — Studio handle (default: "kestrel-kinetics"). Lowercase identifier used in reel IDs and exported brief headers.
- [HEADLINE] — Hero headline (default: "Tactile 3D commercial films engineered for high-stakes launches."). Display headline anchored inside the hero telemetry frame.
- [PRIMARY_CTA] — Primary action CTA (default: "Scope Production"). Primary acid-volt CTA label in header and hero.
- [CONTACT_EMAIL] — Producer email (default: "booking@kestrelkinetics.example"). Executive producer contact email in estimator brief and footer.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/commercial-3d-film-production-house in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/commercial-3d-film-production-house?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/commercial-3d-film-production-house · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
