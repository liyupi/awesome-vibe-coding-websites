# Pilates Reformer Class Booking Mini-App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A serene, warm-paper minimal editorial Pilates reformer studio class booking and posture wellness mini-app for [BRAND] in [NEIGHBORHOOD]. Built with a true three-breakpoint responsive app shell (mobile bottom tab bar and slide-up sheets under 768px; tablet/desktop left navigation rail and persistent booking summary rail at 768px and above), relative-weekday live schedule filtering, an interactive 8-reformer architectural studio floorplan spot picker, instructor bios, an interactive 5-axis SVG posture self-assessment radar chart, and class-pack credit balance with waitlist management persisted in localStorage.

- Audience: Boutique Pilates members booking weekly reformer spots, wellness enthusiasts tracking posture and mobility alignment, and independent studio founders launching a calm modern booking experience.
- Goal: Allow members to filter weekly classes by discipline and relative weekday, pick their exact numbered oak reformer machine on an interactive floorplan, manage class-pack credits and waitlists, and log guided posture self-assessments with instant local persistence.
- Tone: Calm, architectural, grounded editorial wellness — warm human guidance with precise movement cues and zero aggressive fitness hype.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/newsreader (OFL-1.1), @fontsource/dm-sans (OFL-1.1), @fontsource/ibm-plex-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build.sourcemap: false for clean static hosting under any subpath.
  - Import @fontsource/newsreader (400, 500, 600, plus 400 italic), @fontsource/dm-sans (400, 500, 600, 700), and @fontsource/ibm-plex-mono (400, 500) in src/main.tsx.
  - Define warm-paper editorial color tokens, font families (serif: Newsreader, sans: DM Sans, mono: IBM Plex Mono), and hairline stone shadows in tailwind.config.ts.
  - Centralize all brand variables, weekly class timetable, 8 reformer machine spot metadata, instructor profiles, posture dimensions, class-pack pricing, and initial seeded bookings in a single src/content.ts file.
  - Implement browser persistence inside src/lib/storage.ts using versioned localStorage keys (alba_bookings_v1, alba_credits_v1, alba_waitlist_v1, alba_posture_v1) with safe fallback defaults so first load always renders populated bookings, credits, and posture data.
  - Implement optional subtle tactile sound cues inside src/lib/sound.ts using Web Audio API (gentle wooden marimba tap on spot selection and calm harmonic fifth chime on class confirmation), unlocked strictly after first user gesture with a clear mute/unmute toggle.
  - Use hash-based client routing (#/classes, #/floorplan, #/posture, #/passes) defaulting cleanly to #/classes when opened at index.html.

## Variables
- [BRAND] — Studio brand name (default: "Alba Form Studio"). Fictional name of the boutique Pilates reformer studio used in navigation, passes, and document title.
- [NEIGHBORHOOD] — Neighborhood & city (default: "Cobble Hill, Brooklyn"). Displayed in the location badge, studio header, and arrival guide.
- [TAGLINE] — Editorial studio tagline (default: "Sunlit oak reformers, mindful alignment & unhurried movement"). Concise positioning line displayed in the Classes hero frame.
- [ADDRESS] — Studio street address (default: "214 Verandah Place, Garden Floor"). Fictional street address shown in the navigation rail and booking confirmation cards.
- [STUDIO_EMAIL] — Studio concierge email (default: "concierge@albaform.example"). Fictional contact address displayed in studio arrival notes and credit support.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/pilates-reformer-class-booking-mini-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/pilates-reformer-class-booking-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/pilates-reformer-class-booking-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
