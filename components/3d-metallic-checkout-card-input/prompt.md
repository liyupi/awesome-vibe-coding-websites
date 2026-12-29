# 3D Metallic Checkout Card Input

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A Pure Studio Stage standalone UI component for [BRAND] centered on a uniform deep obsidian canvas (#07080B) with zero permanent headers, navbars, hero copy, sidebars, or footers. Pairs a sculpted 3D anisotropic metallic payment card (pointer-reactive perspective tilt, directional brushed-metal specular sheen, original laser-etched SVG chip, live fictional network detection for Aurelia / Meridian / Solstice, and smooth 180-degree Y-axis 3D flip on CVV focus revealing a brushed-gold magnetic strip and highlighted CVV window) directly above a compact synchronized checkout input tray (auto-grouped card number, embossed cardholder name, MM/YY expiry, CVV with mask toggle, and local authorization state). Includes subtle user-gesture Web Audio mechanical key clicks and flip acoustics, with mute toggle, finish controls, and a clean copyable shadcn/Tailwind React TypeScript Code drawer folded inside a bottom-right floating corner pill marked with data-vf-stage-chrome.

- Audience: Frontend engineers, design engineers, indie founders, and fintech product teams seeking a drop-in high-conversion luxury card checkout widget.
- Goal: Spotlight one museum-grade 3D metallic checkout card input component on a pure dark studio stage at realistic reusable UI proportions, opening alive and pre-populated with realistic fictional card data so every tilt, live input mirror, network switch, and 180-degree CVV flip feels tactile and effortless.
- Tone: Quiet luxury, dark-mode obsidian, machined champagne-gold metallic precision, and restrained tactile craft.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS 4
- Libraries: react (MIT), react-dom (MIT), lucide-react (ISC), tailwindcss (MIT), @tailwindcss/vite (MIT), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', plugins: [react(), tailwindcss()], and build: { sourcemap: false, minify: 'esbuild' }.
  - Import self-hosted @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx with zero external CDN links.
  - Organize cleanly into modular files: src/content.ts, src/lib/cardNetworks.ts, src/lib/tactileAudio.ts, src/lib/codeExport.ts, src/hooks/useReducedMotion.ts, src/components/MetallicCard3D.tsx, src/components/CheckoutCardInput.tsx, src/components/NetworkMarks.tsx, src/components/StageCornerChrome.tsx, src/components/ControlsPopover.tsx, src/components/CodeDrawer.tsx, src/App.tsx, src/main.tsx, and src/index.css.
  - Pin the outer bottom-right floating corner chrome container (holding the Sound mute toggle, Controls trigger/popover, and Code drawer trigger/slide-over) at fixed bottom-4 right-4 (16px inset) and ALWAYS put the exact HTML attribute data-vf-stage-chrome on that outer fixed wrapper so automated card thumbnails and hover videos cleanly hide corner chrome while keeping it 100% interactive in the live demo.
  - Implement pure 3D CSS perspective transforms on MetallicCard3D.tsx using transform-style: preserve-3d, perspective: 1200px, and backface-visibility: hidden for front and back faces. Drive pointer tilt (--rx, --ry) and anisotropic metallic specular sheen (--sheen-x, --sheen-y, --sheen-angle) via ref-backed CSS custom properties with requestAnimationFrame smoothing so hover motion runs at crisp 60fps without React re-render jank.
  - Implement fictional network detection in src/lib/cardNetworks.ts: prefix '4' maps to Aurelia (champagne gold #D6B676 accent), prefix '5' maps to Meridian (ice platinum #B8C4D8 accent), prefix '6' or '3' maps to Solstice (warm bronze-amber #D48C56 accent), and any other prefix falls back smoothly to Aurelia. Include custom digit auto-grouping (4-4-4-4), MM/YY slash formatting, and local validation helpers.
  - Implement user-gesture-gated Web Audio synthesis in src/lib/tactileAudio.ts with zero external audio files: synthesize a crisp 10ms soft damped mechanical key click (1.9 kHz bandpass noise + 640 Hz micro-transient) on input typing, a smooth 120ms filtered metallic sweep on 180-degree card flip, a crisp 18ms detent click on finish/preset switching, and a gentle dual-harmonic confirmation chord (523 Hz + 784 Hz) on local checkout authorization. Respect a shared muted state controlled from the data-vf-stage-chrome corner pill.
  - Keep src/components/CheckoutCardInput.tsx, MetallicCard3D.tsx, NetworkMarks.tsx, and src/lib/cardNetworks.ts cleanly decoupled from StageCornerChrome so the Code drawer exports a clean, self-contained, zero-CDN shadcn/Tailwind + React TypeScript snippet (MetallicCheckoutCard.tsx) with 1-click copy.

## Variables
- [BRAND] — Fictional card issuer wordmark (default: "Vespera Private"). Short invented luxury financial issuer engraved on the top-left of the metallic card.
- [DEFAULT_NUMBER] — Pre-filled 16-digit fictional card number (default: "4829 6104 7392 8410"). Starts with 4 (Aurelia), 5 (Meridian), or 6 (Solstice) so the card opens alive with a detected fictional network.
- [DEFAULT_HOLDER] — Pre-filled fictional cardholder name (default: "ELENA VANCE"). Uppercase invented cardholder name mirrored onto the metallic card face.
- [DEFAULT_EXPIRY] — Pre-filled MM/YY expiry (default: "08/29"). Two-digit month and future two-digit year formatted as MM/YY (never a 4-digit calendar year).
- [DEFAULT_CVV] — Pre-filled 3-digit security code (default: "482"). Three-digit fictional CVV revealed inside the backlit cutout window when the card flips.
- [PRIMARY_CTA] — Checkout authorization button label (default: "Authorize $240.00"). Compact action label on the metallic confirm button at the bottom of the checkout tray.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-metallic-checkout-card-input in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/components/3d-metallic-checkout-card-input?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-metallic-checkout-card-input · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
