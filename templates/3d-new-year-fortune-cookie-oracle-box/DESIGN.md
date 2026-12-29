---
name: "3D New-Year Fortune Cookie Oracle Box"
rounded: "full"
colors:
  warm_obsidian_lacquer: "#0E0B0A"
  smoked_walnut_glass: "#1C1513"
  warm_mulberry_paper: "#F5EAD6"
  champagne_gold_leaf: "#E8C476"
  toasted_biscuit_amber: "#D9933B"
  festive_crimson_wax: "#B8322E"
  ivory_silk_ink: "#F9F3E8"
  charcoal_espresso_ink: "#231A16"
typography:
  editorial_luxury_serif_for_brand_masthead_fortune_slip_headlines_voucher_title_and_2x_keepsake_poster_display: { family: "Cormorant Garamond", weights: [500, 600, 700] }
  warm_handwritten_signature_script_for_sender_sign_offs_and_personal_gift_dedication_accents: { family: "Caveat", weights: [500, 600, 700] }
  refined_ui_sans_for_studio_controls_gift_customizer_fields_ritual_mode_pills_and_mobile_sheets: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  tabular_monospace_for_fortune_seal_numerals_lucky_hex_palette_badges_voucher_redemption_code_and_recording_timer: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Full-bleed 100vw x 100dvh 3D candlelit tabletop stage with 16px outer HUD margin on desktop (12px on 390px mobile), 52px floating top header, 376px collapsible right-side gift studio drawer, 380px floating warm-paper fortune reveal card anchored cleanly to the right/lower-center after reveal, and >= 44px touch targets on mobile."
radius: "14px soft tactile rounding on frosted glass HUD capsules and customizer drawer, 4px crisp stationery deckle-edged geometry on the unfolded Warm Mulberry Paper fortune slip, 9999px refined capsules on ritual mode and camera pills, and 8px on glaze swatch chips."
---

# 3D New-Year Fortune Cookie Oracle Box — Design System

## Overview
Build a museum-grade, ultra-tactile Three.js 3D New Year fortune cookie and brushed-brass oracle cylinder gift studio ('[BRAND]') presented on a candlelit luxury lacquer tabletop, crafted to reveal bespoke timeless New Year fortunes and an interactive wax-sealed secret gift voucher ('[GIFT_TITLE]' — '[GIFT_NOTE]') addressed to '[RECIPIENT_NAME]' from '[SENDER_NAME]'. Styled in Warm Obsidian lacquer, tactile Warm Mulberry Paper, Champagne Gold leaf, Toasted Biscuit Amber, and Festive Crimson wax-seal tones (zero cheap cartoon visuals), architect a clean multi-module TypeScript project with centralized copy in `src/content.ts`: (1) **Candlelit Lacquer Gift Tabletop & Votive Atmosphere** — an octagonal dark walnut and warm-obsidian presentation tray resting on an architectural table surface, lined with a procedural Canvas2D woven crimson-and-gold brocade silk runner, flanked by two sculpted low brushed-brass votive candles with custom GLSL flickering teardrop flames casting real animated warm golden light, subtle rising golden candlelight dust motes, and a soft champagne-gold studio rim light; (2) **Dual Switchable Tactile 3D Hero Objects** — visitors toggle seamlessly between **Cookie Mode** (default hero state) and **Oracle Tube Mode**: in **Cookie Mode**, a high-craft procedurally sculpted 3D folded fortune cookie composed of two articulated toasted-wafer halves (custom curved folded-shell geometry with procedural Canvas2D baked-wafer pore bump/roughness map, caramelized folded rim, shimmering champagne-gold leaf flakes, and a crimson-bordered silk fortune slip tip peeking out of the crease) sits proudly on the silk tray; dragging outward horizontally across the cookie visibly builds pull-apart tension with subtle elastic flex, fracture seam glow, and a circular tension halo before snapping cleanly in two (or tapping `Crack Cookie` / double-clicking triggers an immediate tactile snap), sending both cookie halves tumbling with damped tray bounce physics alongside 48+ flying 3D golden crumbs and metallic gold-leaf confetti while a glowing folded warm-paper silk slip levitates and unfurls; in **Oracle Tube Mode**, an heirloom embossed brushed-brass cylindrical fortune stick shaker with fluted crown, geometric engraved relief band, knurled weighted foot, and 18 slender varnished bamboo-and-gold-tipped oracle sticks responds to vertical/diagonal pointer drag-shaking (or the `Shake Oracle` trigger), physically tilting and agitating the sticks with spring physics until one glowing crimson-tipped oracle stick rises above the rim, arcs gracefully onto the silk mat, and triggers the silk fortune slip unfurl; (3) **Bespoke Silk Fortune Slip & Interactive Crimson Wax-Sealed Gift Voucher** — upon cracking the cookie or drawing an oracle stick, a crisp, tactile Warm Mulberry Paper (`#F5EAD6`) fortune card glides into refined side-aligned focus (never blocking the whole 3D aftermath) revealing one of 12 original timeless New Year fortunes (auspicious seal numeral, headline, poetic two-sentence guidance, a 3-swatch Lucky Palette with hex tags, and an auspicious ritual prompt), plus a sealed **Secret Gift Voucher** section closed by a clickable sculpted crimson wax seal (`Break Wax Seal`) that snaps open to reveal `[GIFT_TITLE]`, `[GIFT_NOTE]`, recipient `[RECIPIENT_NAME]`, and sender `[SENDER_NAME]`, alongside `Fresh Cookie` / `Draw Again` to reset cleanly on the tray; (4) **Collapsible Gift Customizer Drawer & Shareable `#gift=` Link** — closed by default on page load so the 3D candlelit stage shines unobstructed; lets senders personalize `[RECIPIENT_NAME]`, `[SENDER_NAME]`, custom or randomized fortune selection, `[GIFT_TITLE]`, `[GIFT_NOTE]`, 4 tactile hero surface finishes (`Champagne Gold Leaf`, `Crimson Lacquer Glaze`, `Toasted Sesame Wafer`, `Midnight Espresso Gold`), 4 crimson wax-seal crests (`Starburst`, `Lantern`, `Compass`, `Clover`), and default ritual mode (`Cookie` or `Oracle Tube`), then generates a compact base64url `#gift=` link (`Copy #gift= Link`) that opens with a bespoke warm-paper gift invitation ribbon inviting the recipient to crack or shake to uncover their custom message and secret voucher; (5) **Procedural Web Audio Tactile Foley, 2x PNG Keepsake Poster & 60fps WebM Export** — zero external audio files (synthesizes crisp biscuit snap + crumb scatter patter, resonant brushed-brass cylinder rattle + bamboo clatter, silk paper unfurl whisper, wax-seal break pop, and warm bronze harmonic chime purely via the Web Audio API with an instant top-bar mute toggle), offline 2x high-DPI (`1600x2000`) warm-paper & obsidian keepsake fortune poster `.png` export (combining a live 3D scene capture, champagne-gold double border, fortune guidance, lucky palette, wax seal, and optional gift voucher — zero calendar years/dates), and real offline 60fps `MediaRecorder` `.webm` reveal reel capture.

- Audience: Thoughtful New Year gift senders, boutique luxury and hospitality brands, creative studios, and anyone crafting an unforgettable tactile digital fortune keepsake.
- Tone: Warm candlelit heirloom luxury: tactile toasted gold-leaf craft, brushed brass patina, handmade mulberry paper warmth, festive crimson wax seals, and unhurried celebratory intimacy.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Warm Obsidian Lacquer** `#0E0B0A` — Primary candlelit studio backdrop, lacquered table ground, and deep vignette framing.
- **Smoked Walnut Glass** `#1C1513` — Translucent frosted HUD bars, ritual control dock, and collapsible customizer drawer surface.
- **Warm Mulberry Paper** `#F5EAD6` — Tactile unfolded fortune slip card, secret gift voucher parchment surface, and 2x keepsake poster mat.
- **Champagne Gold Leaf** `#E8C476` — Brushed-brass cylinder highlights, cookie gold-leaf accents, active hairline borders, and celebratory glints.
- **Toasted Biscuit Amber** `#D9933B` — Warm baked fortune cookie crust tone, flickering votive candlelight core, and flying crumb highlights.
- **Festive Crimson Wax** `#B8322E` — Embossed wax seal stamp, brocade silk runner border, and primary Crack / Shake action button warmth.
- **Ivory Silk Ink** `#F9F3E8` — High-contrast primary HUD text, brand masthead, and active control labels on dark glass.
- **Charcoal Espresso Ink** `#231A16` — Crisp high-contrast editorial serif and body ink printed onto the Warm Mulberry Paper fortune slip and keepsake poster.

## Typography
- **Editorial luxury serif for brand masthead, fortune slip headlines, voucher title, and 2x keepsake poster display** — Cormorant Garamond (OFL), weights 500/600/700. Self-host the font files.
- **Warm handwritten signature script for sender sign-offs and personal gift dedication accents** — Caveat (OFL), weights 500/600/700. Self-host the font files.
- **Refined UI sans for studio controls, gift customizer fields, ritual mode pills, and mobile sheets** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Tabular monospace for fortune seal numerals, lucky hex palette badges, voucher redemption code, and recording timer** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100vw x 100dvh 3D candlelit tabletop stage with 16px outer HUD margin on desktop (12px on 390px mobile), 52px floating top header, 376px collapsible right-side gift studio drawer, 380px floating warm-paper fortune reveal card anchored cleanly to the right/lower-center after reveal, and >= 44px touch targets on mobile.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural Three.js sculpted 3D fortune cookie halves, fluted brushed-brass oracle cylinder, 18 bamboo fortune sticks, candlelit walnut lacquer tray, Canvas2D baked-wafer bump/roughness & woven brocade silk textures, procedural studio reflection environment, and crisp inline SVG wax seals + Lucide icons — zero external media URLs.

## Shapes
- Border radius: 14px soft tactile rounding on frosted glass HUD capsules and customizer drawer, 4px crisp stationery deckle-edged geometry on the unfolded Warm Mulberry Paper fortune slip, 9999px refined capsules on ritual mode and camera pills, and 8px on glaze swatch chips. (token: `full`)

## Components
- Atelier Header & Camera Perspective Bar (Fixed 52px floating Smoked Walnut Glass bar (`rgba(28, 21, 19, 0.78)` with `backdrop-filter: blur(14px)` and 1px champagne-gold hairline border) inset 12px–16px from viewport edges.)
- Full-Bleed 3D Candlelit Fortune Cookie & Brass Oracle Stage (Unobstructed full-viewport 3D canvas with a small bottom-left tactile telemetry pill showing the active ritual finish and remaining/drawn count (e.g., `CHAMPAGNE GOLD LEAF · 12 ORACLES READY`).)
- Tactile Ritual Mode Switcher & Action Dock (Centered floating translucent capsule 16px above the desktop bottom edge; adapts into a clean, thumb-friendly full-width bottom ritual dock on 390px mobile with >= 44px touch targets and zero horizontal overflow.)
- Warm Mulberry Paper Silk Fortune Slip & Wax-Sealed Gift Voucher Card (Refined 380px floating warm-paper stationery card docked neatly on the right side of the desktop canvas (`right: 20px; top: 84px`) so the cracked 3D cookie/crumbs or brass oracle remain clearly visible on the left; converts to a dismissible scrollable bottom card on 390px mobile.)
- Gift Customizer, Finish Atelier & Export Drawer (376px floating frosted glass drawer on desktop right edge (`top: 76px; bottom: 84px`) with comfortable scroll padding; smooth responsive bottom sheet below 768px.)
- Shared `#gift=` Recipient Welcome Ribbon (Compact max-w-md frosted dark-walnut ribbon with champagne-gold hairline accent positioned neatly above the bottom dock without obscuring the hero 3D cookie or brass cylinder.)

## Do's and Don'ts
- Don't: NEVER display any four-digit calendar year or specific calendar month/day date stamps anywhere in the UI, fortune slips, gift vouchers, 3D scene, share ribbons, or exported PNG/WebM files; keep every blessing and voucher timeless.
- Don't: Never use real commercial brands, logos, copyrighted characters, or third-party assets anywhere in copy, sample vouchers, or visuals.
- Don't: Never load fonts, scripts, icons, textures, or audio files from external CDNs; bundle every dependency inside dist/ and synthesize biscuit crack, brass cylinder rattle, bamboo clatter, silk unfurl, wax-seal snap, and bronze chimes purely with the Web Audio API.
- Don't: Never play Web Audio before a user interaction gesture; always provide a clearly visible mute/unmute button in the top header bar.
- Don't: Never use <a href='./'> or <a href='.'> for brand reset or navigation links; use <button type='button'> or href='#top' so static object-storage hosting never hits bare-directory 404 errors.
- Don't: Never open the Gift Customizer Drawer by default on page load; keep the initial desktop (1440x900) and mobile (390x844) views unobstructed, dramatic, and zero-overflow with the gilded 3D fortune cookie centered in warm candlelight.
- Don't: Never build the fortune cookie out of crude primitive spheres or untextured toruses; sculpt distinct articulated folded biscuit halves with realistic baked-wafer micro-texture, gold-leaf glints, and physical crack-apart crumb physics.
- Don't: Never set failIfMajorPerformanceCaveat: true on WebGLRenderer, cap pixelRatio to Math.min(window.devicePixelRatio, 1.5), and keep shaders lightweight so live interaction and headless capture stay crisp and fluid.
- Don't: Never ship source maps, backend API calls, or external analytics; never mention VibeFather in copy or variable defaults except the optional [CREDIT] footer link.

## Motion
- Interactive pointer pull-apart tension physics on the 3D fortune cookie: horizontal drag stretches the fold seam with damped elastic resistance, warm amber seam glow, and crisp snap threshold releasing tumbling cookie halves and 48+ bouncing golden crumbs.
- Responsive drag-to-shake spring oscillation on the embossed brushed-brass oracle cylinder, rattling 18 bamboo-and-gold oracle sticks with realistic angular clatter until the chosen crimson-tipped stick arcs onto the silk tray.
- Smooth 60fps organic candle flame shader modulation subtly shifting specular highlights across brushed brass, gold leaf, and silk brocade.
- Tactile 320ms warm-paper silk slip unfurl and interactive crimson wax-seal snap animation revealing the hidden sender gift voucher.
- Damped 1.2s camera easing across Tabletop Hero, Macro Biscuit, Candlelit Orbit, and Overhead Tray; full prefers-reduced-motion support settling candle flicker, floating dust motes, and transitions into crisp immediate states.

## Imagery
100% procedural Three.js sculpted 3D fortune cookie halves, fluted brushed-brass oracle cylinder, 18 bamboo fortune sticks, candlelit walnut lacquer tray, Canvas2D baked-wafer bump/roughness & woven brocade silk textures, procedural studio reflection environment, and crisp inline SVG wax seals + Lucide icons — zero external media URLs.

## Tone
Warm candlelit heirloom luxury: tactile toasted gold-leaf craft, brushed brass patina, handmade mulberry paper warmth, festive crimson wax seals, and unhurried celebratory intimacy.

---
— Prompt by VibeFather · https://vibefather.ai/t/3d-new-year-fortune-cookie-oracle-box · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
