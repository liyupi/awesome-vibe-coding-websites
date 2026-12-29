# Claymorphism 3D Wellness App Specimen

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A museum-grade 3D Claymorphism design-style specimen website for [BRAND], a fictional mindful habit and breathing studio. Crafted around plush matte pastel clay surfaces—warm cream (#FBF6F0), pistachio clay (#A7E3C2), coral clay (#FF9F89), sky lilac (#C4B5FD), and buttercream (#FDE68A)—every card, orb, pill, and toggle embodies authentic sculpted clay lighting (multi-layered warm outer drop shadows + crisp inner top-left specular highlight + warm inner bottom-right ambient shading + 32px plush corners). Features an interactive press-and-hold 3D clay breathing orb timer, squishy mood and daily habit check-in tiles persisted to localStorage, a real-time Clay-Depth CSS Token Playground with copyable CSS variables, an interactive clay component anatomy & playable marimba pad strip, and soft gesture-gated Web Audio marimba chimes with a prominent top-bar mute switch.

- Audience: Product designers, creative frontend engineers, indie app makers, and wellness brand founders seeking a tactile, joyful claymorphism design language and interactive showcase.
- Goal: Demonstrate sculptural 3D claymorphism through immediate physical delight—inviting visitors to squeeze the breathing orb, tap squishy habit tiles, tune live clay shadow/specular tokens, and hear soft wooden marimba feedback.
- Tone: Warm, gentle, buoyant, and tactile—specific mindful rituals, breath cadences, and concrete lighting parameters with playful restraint and zero calendar years or hype.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS v4
- Libraries: @tailwindcss/vite (MIT), lucide-react (ISC), @fontsource/fredoka (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', build: { sourcemap: false }, and @tailwindcss/vite alongside @vitejs/plugin-react.
  - Import @fontsource/fredoka (500, 600, 700), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx so every font is self-hosted inside dist/ with zero external CDN requests.
  - Define reusable CSS clay surface classes (.clay-card, .clay-card-pistachio, .clay-card-coral, .clay-card-lilac, .clay-card-butter, .clay-pill, .clay-inset) in src/index.css using multi-layered warm outer drop shadows, inner top-left white specular highlights, inner bottom-right tinted ambient shading, and tactile active squish detents (translateY(3px) scale(0.975)).
  - Add an ultra-subtle inline procedural SVG feTurbulence matte-clay micro-grain overlay (3% opacity, pointer-events: none) so surfaces read as soft unglazed stoneware/polymer clay rather than flat plastic.
  - Build src/lib/marimba.ts using the Web Audio API to synthesize soft wooden marimba notes (sine fundamental + 4x harmonic overtone with short woody attack and gentle exponential decay) triggered strictly after user gesture and controlled by a prominent top-bar Marimba On/Off toggle.
  - Centralize all studio branding, breath cadences, mood reflections, default daily mindful habits, weekly rhythm data, clay token presets, and footer details inside src/content.ts keyed by section, persisting checked habits, custom rituals, completed breath cycles, and mood state in localStorage.

## Variables
- [BRAND] — Mindful studio and wellness app name (default: "MellowCraft Studio"). Fictional mindful habit and breathing studio name shown in the floating header, hero, and studio footer.
- [TAGLINE] — Warm studio thesis subtitle (default: "Sculpted daily rituals, tactile breathing pauses, and gentle habits shaped for calm minds."). Single-sentence description displayed under the hero display headline.
- [PRIMARY_CTA] — Primary hero and header button label (default: "Try Breathing Orb"). Short action label that smoothly scrolls to and highlights the interactive breathing orb.
- [STUDIO_ADDRESS] — Fictional studio street address (default: "48 Linden Terrace, Sunnyside Commons"). Fictional street and neighborhood displayed in the studio colophon.
- [CONTACT_EMAIL] — Fictional studio contact email (default: "care@mellowcraft-studio.example"). Use a fictional .example domain.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/claymorphism-3d-wellness-app-specimen in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/claymorphism-3d-wellness-app-specimen?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/claymorphism-3d-wellness-app-specimen · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
