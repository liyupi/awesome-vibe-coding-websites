---
name: "3D Champagne Tower Midnight Toast Toy"
rounded: "full"
colors:
  deep_midnight_obsidian: "#070910"
  smoked_crystal_glass: "#131722"
  luminous_champagne_gold: "#F2CA6B"
  effervescent_amber_fizz: "#E5A63E"
  refractive_ice_crystal: "#E8F1FA"
  festive_velvet_crimson: "#B62D38"
  ivory_ballroom_ink: "#F8F4EC"
  silver_slate_telemetry: "#9DA7BC"
typography:
  opulent_editorial_serif_for_brand_masthead_toast_card_headline_bottle_crest_and_2x_keepsake_poster: { family: "Cormorant Garamond", weights: [500, 600, 700] }
  expressive_calligraphic_script_for_personal_host_signatures_and_warm_toast_flourishes: { family: "Caveat", weights: [500, 600, 700] }
  crisp_geometric_sans_for_hud_controls_drawer_inputs_cuv_e_selectors_and_mobile_sheets: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  tabular_monospace_for_dynamic_midnight_countdown_numerals_tier_fill_meter_and_webm_recording_timer: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Full-bleed 100vw x 100dvh 3D ballroom champagne tower stage with 16px outer HUD margin on desktop (12px on 390px mobile), 52px floating frosted-crystal top bar, 376px collapsible right-side Toast Atelier drawer, sleek 368px floating dedication card on reveal, and >= 44px touch targets on mobile."
radius: "16px smooth frosted crystal glass rounding on HUD capsules, dedication card, and atelier drawer; 9999px sleek capsules on camera pills and primary celebration triggers; 8px on cuvée swatch tiles and form inputs."
---

# 3D Champagne Tower Midnight Toast Toy — Design System

## Overview
Build a showstopping, ultra-tactile Three.js 3D refractive crystal coupe champagne tower midnight toast celebration studio ('[BRAND]') presented on a mirrored dark-obsidian banquet pedestal, crafted to raise a luminous toast ('[TOAST_HEADLINE]' — '[TOAST_MESSAGE]') dedicated to '[RECIPIENT_NAME]' from '[SENDER_NAME]'. Styled in Deep Midnight Obsidian, Smoked Crystal Glass, Luminous Champagne Gold, Effervescent Amber Fizz, Refractive Ice Crystal highlights, and Festive Velvet Crimson foil accents (zero cheap cartoon visuals), architect a clean multi-module TypeScript project with centralized copy in `src/content.ts`: (1) **Four-Tier Refractive Crystal Coupe Tower & Candlelit Ballroom Stage** — a precision-stacked 4-tier pyramid of 30 sculpted stemmed crystal champagne coupes (`1 + 4 + 9 + 16 = 30`, built via high-segment procedural `LatheGeometry` with curved saucer bowls, slender stems, and beveled bases) rendered with glistening physical crystal speculars, Fresnel rim glints, and bright studio PMREM reflections so the glasses gleam sharply on dark obsidian without ever rendering flat or muddy; the tower rests on an octagonal dark-obsidian and brushed-champagne-gold tiered banquet pedestal displaying shimmering animated golden liquid caustics, surrounded by warm blurred chandelier bokeh orbs and subtle drifting champagne dust in a nocturnal ballroom; (2) **Tactile Cork-Pop Bottle Physics, Pressurized Foam Burst & Gold-Foil Confetti** — a sculpted dark-emerald champagne bottle adorned with champagne-gold foil collar, procedural Canvas2D embossed parchment crest label (`[BRAND]`, zero calendar years), braided brass wire muselet cage, and tapered cork floats ready beside the apex coupe; visitors can **drag upward on the cork** (visibly lifting the cork against elastic wire tension, venting tiny pressurized mist wisps, and charging a glowing golden pressure ring) OR tap **`Pop Cork`** to launch the cork skyward with realistic rotational velocity, exploding into a pressurized champagne foam mist burst and **160+ shimmering 3D gold-foil and velvet-crimson confetti ribbons** drifting gracefully through the warm ballroom spotlights; (3) **Smooth 4-Tier Cascading Golden Champagne Pour & Rising Effervescent Micro-Bubbles** — upon popping the cork (or tapping **`Pour Tower`**), the bottle gracefully arcs and tilts over the apex coupe to pour a curved animated golden liquid stream (custom shader liquid ribbon with travelling specular highlights); as Tier 1 fills to its rim, **4 graceful overflow streams** cascade smoothly into Tier 2, then **9 streams** into Tier 3, then **16 streams** into Tier 4, progressively raising animated golden liquid meniscuses inside all 30 coupes while **600+ instanced rising golden micro-bubbles** stream upward and sparkle along every crystal rim; supports 4 live cuvée finishes (`Brut Imperial Gold`, `Rose Velvet Blush`, `Blanc de Blancs Ice`, `Midnight Amber Reserve`) that morph liquid color, bubble glow, lighting warmth, and bottle label trim instantly; (4) **Interactive `Clink Glasses` Climax, Dynamic Timeless Countdown & `Midnight Toast` Choreography** — tapping **`Clink Glasses`** glides two foreground brimming crystal coupes gently together with a specular crystal starflash, sloshing liquid ripples, golden sparks, and a resonant twin-glass chime while opening the sleek **Midnight Toast Dedication Card**; a crisp dynamic tabular countdown (`DD : HH : MM : SS`) computes remaining time via `new Date()` to the upcoming local midnight New Year without ever printing any calendar year or specific date; pressing **`Midnight Toast`** runs a thrilling 5-second chime countdown before automatically popping the cork, pouring all 4 tiers, showering gold-foil confetti, and clinking glasses; (5) **Collapsible Toast Atelier Drawer, `#wish=` Share Link, Procedural Web Audio Foley & 60fps WebM + 2x PNG Keepsake Export** — collapsible right-side frosted crystal drawer (strictly closed on load) lets users edit `[RECIPIENT_NAME]`, `[SENDER_NAME]`, `[TOAST_HEADLINE]`, `[TOAST_MESSAGE]`, pick cuvée style, adjust bubble/confetti intensity, and generate a compact base64url `#wish=` shareable toast link (`Copy #wish= Link`) that opens with a frosted-glass Midnight Toast Dedication Ribbon; procedural Web Audio API synthesizes punchy pressurized cork pop, cascading liquid pour + sparkling fizz, dual-harmonic cut-crystal clink, and festive harp/bell shimmer with zero external audio files and a top-bar mute toggle; offline exports include crisp 2x high-DPI (`1600x2000`) dark-obsidian & gold collector keepsake PNG poster export (zero calendar years) and real offline 60fps `MediaRecorder` `.webm` celebration reel capture.

- Audience: New Year party hosts, luxury hospitality and event planners, creative gift senders, and anyone raising an unforgettable interactive digital midnight toast.
- Tone: Opulent midnight black-tie glamour: sparkling cut crystal refraction, warm champagne-gold effervescence, candlelit obsidian depth, crisp acoustic delight, and joyous celebratory elegance.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Deep Midnight Obsidian** `#070910` — Primary candlelit ballroom viewport backdrop, pedestal core, and deep dark-luxury vignette.
- **Smoked Crystal Glass** `#131722` — Translucent frosted glass HUD top bar, toast dock, dedication card, and collapsible atelier drawer.
- **Luminous Champagne Gold** `#F2CA6B` — Primary liquid champagne highlight, brass cork wire, active hairline borders, and golden confetti foil.
- **Effervescent Amber Fizz** `#E5A63E` — Rich cascading liquid streams, warm chandelier bokeh glints, and glowing tower caustics.
- **Refractive Ice Crystal** `#E8F1FA` — Crisp cut-crystal coupe rim Fresnel highlights, starflash clink glints, and foam sparkle.
- **Festive Velvet Crimson** `#B62D38` — Bottle crest seal accent, crimson foil confetti ribbons, and celebratory Midnight Toast accent warmth.
- **Ivory Ballroom Ink** `#F8F4EC` — High-contrast primary display serif titles, countdown numerals, and readable HUD copy.
- **Silver Slate Telemetry** `#9DA7BC` — Secondary status captions, cuvée labels, and inactive control copy maintaining WCAG AA legibility.

## Typography
- **Opulent editorial serif for brand masthead, toast card headline, bottle crest, and 2x keepsake poster** — Cormorant Garamond (OFL), weights 500/600/700. Self-host the font files.
- **Expressive calligraphic script for personal host signatures and warm toast flourishes** — Caveat (OFL), weights 500/600/700. Self-host the font files.
- **Crisp geometric sans for HUD controls, drawer inputs, cuvée selectors, and mobile sheets** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Tabular monospace for dynamic midnight countdown numerals, tier fill meter, and WebM recording timer** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100vw x 100dvh 3D ballroom champagne tower stage with 16px outer HUD margin on desktop (12px on 390px mobile), 52px floating frosted-crystal top bar, 376px collapsible right-side Toast Atelier drawer, sleek 368px floating dedication card on reveal, and >= 44px touch targets on mobile.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural Three.js sculpted 30-coupe 4-tier crystal tower, emerald-obsidian champagne bottle with Canvas2D embossed parchment crest, animated GLSL golden liquid pour streams and rising effervescent bubbles, chandelier bokeh spheres, gold-foil confetti, and crisp Lucide/SVG ornaments — zero external media URLs.

## Shapes
- Border radius: 16px smooth frosted crystal glass rounding on HUD capsules, dedication card, and atelier drawer; 9999px sleek capsules on camera pills and primary celebration triggers; 8px on cuvée swatch tiles and form inputs. (token: `full`)

## Components
- Ballroom Header, Dynamic Countdown & Camera Bar (Fixed 52px floating Smoked Crystal Glass bar (`rgba(19, 23, 34, 0.76)` with `backdrop-filter: blur(16px)` and 1px champagne-gold hairline) inset 12px–16px from viewport edges.)
- Full-Bleed 3D Crystal Champagne Tower & Cork-Pop Stage (Unobstructed full-viewport 3D canvas with a delicate bottom-left telemetry pill tracking tower fill status and active cuvée (e.g., `BRUT IMPERIAL GOLD · 30 COUPES · 0% → 100%`).)
- Celebration Ritual & Midnight Toast Dock (Centered floating translucent crystal capsule 16px above the desktop bottom edge; collapses gracefully on 390px mobile into a clean full-width thumb-friendly dock with >= 44px touch targets and zero horizontal overflow.)
- Midnight Toast Dedication Card (Sleek 368px frosted glass card docked on desktop right edge (`right: 20px; top: 84px`) without blocking the central crystal tower; becomes a crisp dismissible bottom card on 390px mobile.)
- Toast Atelier Customizer, Cuvee Selector & Export Drawer (376px floating frosted crystal drawer on desktop right edge (`top: 76px; bottom: 84px`); responsive scrollable bottom sheet below 768px.)
- Shared `#wish=` Midnight Toast Invitation Ribbon (Compact max-w-md frosted dark-crystal card bordered in `#F2CA6B` champagne gold positioned above the bottom dock without concealing the sculpted crystal pyramid.)

## Do's and Don'ts
- Don't: NEVER display any four-digit calendar year or specific calendar month/day date stamps anywhere in the UI, bottle label, toast dedication card, share ribbons, or exported PNG/WebM files; compute the live countdown dynamically via new Date() to the next local midnight New Year.
- Don't: Never use real champagne houses, alcohol brands, logos, copyrighted characters, or external third-party artwork anywhere in the scene or copy.
- Don't: Never load fonts, scripts, icons, textures, or audio files from external CDNs; bundle every dependency inside dist/ and synthesize cork pop, pressurized fizz, cascading pour, crystal clink, and celebration chimes purely via the Web Audio API.
- Don't: Never play Web Audio prior to a user interaction gesture; always display an immediate mute/unmute toggle in the top header bar.
- Don't: Never use <a href='./'> or <a href='.'> for brand reset or navigation links; use <button type='button'> or href='#top' so static object-storage hosting never hits bare-directory 404 errors.
- Don't: Never open the Toast Atelier Drawer by default on page load; keep the initial desktop (1440x900) and mobile (390x844) views unobstructed, sparkling, and zero-overflow with the 4-tier crystal champagne tower centered in dramatic ballroom lighting.
- Don't: Never let crystal coupes render as muddy black shapes in WebGL or software rendering; craft crisp Fresnel rim highlights, calibrated studio PMREM reflections, specular lighting, and glowing internal liquid shaders so every tier reads unmistakably as sparkling cut crystal.
- Don't: Never set failIfMajorPerformanceCaveat: true on WebGLRenderer, cap pixelRatio to Math.min(window.devicePixelRatio, 1.5), and keep shaders & instanced bubble counts GPU-friendly so live interaction and headless capture run smoothly.
- Don't: Never ship source maps, backend APIs, or external analytics; never mention VibeFather in copy or variable defaults except the optional [CREDIT] footer link.

## Motion
- Interactive drag-up cork-pop physics with elastic wire-cage resistance, swelling pressurized vapor, rotational cork launch, foam spray, and 160+ fluttering 3D gold-foil confetti ribbons.
- Choreographed 4-tier cascading golden liquid pour: smooth bottle tilt arcs golden streams progressively from Tier 1 (1 coupe) → Tier 2 (4 coupes) → Tier 3 (9 coupes) → Tier 4 (16 coupes) as glowing meniscuses rise and 600+ instanced micro-bubbles fizz upward.
- Tactile Clink Glasses celebration animation gently bringing two foreground brimming crystal coupes into contact with a refractive starflash glint, sloshing liquid wave, and golden spark burst.
- Seamless 5-second Midnight Toast countdown triggering synchronized cork pop, full 4-tier golden pour, gold-foil confetti shower, and crystal clink climax.
- Damped 1.2s camera easing across Tower Hero, Cork & Apex, Crystal Cascade, and Banquet Orbit; honors prefers-reduced-motion by calming chandelier drift, bubble velocity, and panel transitions.

## Imagery
100% procedural Three.js sculpted 30-coupe 4-tier crystal tower, emerald-obsidian champagne bottle with Canvas2D embossed parchment crest, animated GLSL golden liquid pour streams and rising effervescent bubbles, chandelier bokeh spheres, gold-foil confetti, and crisp Lucide/SVG ornaments — zero external media URLs.

## Tone
Opulent midnight black-tie glamour: sparkling cut crystal refraction, warm champagne-gold effervescence, candlelit obsidian depth, crisp acoustic delight, and joyous celebratory elegance.

---
— Prompt by VibeFather · https://vibefather.ai/t/3d-champagne-tower-midnight-toast-toy · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
