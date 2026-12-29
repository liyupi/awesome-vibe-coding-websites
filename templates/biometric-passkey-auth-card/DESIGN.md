---
name: "Biometric Passkey Auth Card"
rounded: "full"
colors:
  deep_midnight_obsidian: "#060912"
  refractive_dark_glass: "#0D1322"
  recessed_optic_well: "#080D18"
  glass_rim_slate: "#1E2942"
  pure_quartz_white: "#F8FAFC"
  cool_indigo_muted: "#8B9BB8"
  aurora_electric_cyan: "#38BDF8"
  aurora_prism_violet: "#818CF8"
  verified_unlock_emerald: "#10B981"
  retry_alert_rose: "#F43F5E"
typography:
  card_heading_verification_phase_titles_controls_headings: { family: "Plus Jakarta Sans", weights: [500, 600, 700] }
  primary_verify_trigger_hardware_key_retry_pills_stage_chrome: { family: "Inter", weights: [400, 500, 600] }
  account_email_pill_ecdsa_p_256_badge_nonce_signature_tsx_code: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Full-viewport 100dvh centered flexbox studio stage positioning ONE refractive dark-glass passkey authentication card dead-center on uniform #060912 with generous midnight obsidian breathing room on all four sides. At 1440x900 desktop, the centered auth card maintains realistic reusable modal dimensions: width 428px (max-w-[428px] w-full), internal padding 28px, vertical rhythm stacking compact identity header -> 164px concentric biometric optic ring + dynamic status/handshake strip -> full-width 48px 'Verify with Passkey' primary button -> compact 2-column quick toggle footer ('Hardware Key' & 'Simulate Retry') for a sculpted total card height of ~510px that sits effortlessly within 900px height with zero clipping. At 390x844 mobile, the card adapts cleanly inside calc(100vw - 24px) with comfortable touch targets (>= 44px) and strictly 0px horizontal overflow. Outer bottom-right corner chrome pins strictly at 16px inset (bottom-4 right-4)."
radius: "24px refractive dark-glass card shell, 9999px concentric biometric optic ring, identity pill, cryptographic handshake badge, and corner stage chrome capsule, 14px primary Verify trigger button, 12px Hardware Key & Simulate Retry quick toggles, 16px Controls popover, 14px left radius on Code drawer."
---

# Biometric Passkey Auth Card — Design System

## Overview
A Pure Studio Stage standalone UI component for [BRAND] centered on a uniform deep midnight obsidian solid canvas (#060912) with zero permanent headers, navbars, marketing copy, sidebars, or footers. Displays a refractive dark-glass passwordless passkey authentication card featuring: (1) a beveled translucent obsidian-glass card surface (#0D1322 with crisp specular top-edge border and subtle internal aurora ambient gradient strictly clipped by overflow-hidden inside the card so the outer #060912 canvas stays 100% uniform pure solid); (2) a centered glowing concentric vector SVG fingerprint and rotating optical reticle verification ring that responds dynamically to every phase of authentication (and morphs smoothly into a sleek geometric FIDO key token sensor when 'Hardware Key' mode is selected); (3) a clean account identity strip displaying [BRAND], user email ([USER_EMAIL]), local enclave label ([DEVICE_LABEL]), and cryptographic spec pill ([KEY_ALGO]); (4) an interactive primary 'Verify with Passkey' button that smoothly orchestrates a deterministic multi-stage verification sequence: Scanning (biometric horizontal scan wave sweeping across illuminated ridges) -> Cryptographic Handshake (glowing ephemeral challenge-signature badge '0x9A4F…C2E1 · Signed') -> Emerald Verified Lock-Unlock Burst (unlocked shield morph, radiating emerald ring ripple, 'Verified · Session Unlocked' status, and 'Verify Again' replay action); (5) clean in-card quick toggles for 'Hardware Key' mode and 'Simulate Retry' (triggers a tactile horizontal shake detent and rose-amber retry banner with instant re-verify); and (6) soft gesture-gated Web Audio crystalline verification chimes, with Sound Mute, Controls popover, and copyable shadcn/Tailwind React TypeScript Code drawer folded inside a bottom-right corner pill tagged with data-vf-stage-chrome.

- Audience: Security engineers, SaaS product designers, fintech builders, and frontend developers designing elevated passwordless passkey and WebAuthn authentication flows.
- Tone: Luminous dark-glass optical security — serene midnight depth, crisp aurora refraction contained inside the glass, tactile precision, and trustworthy emerald confirmation.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Deep Midnight Obsidian** `#060912` — Full-bleed 100dvh uniform pure solid studio backdrop canvas with zero outer gradients
- **Refractive Dark Glass** `#0D1322` — Primary centered passkey authentication card surface with crisp specular inner highlight
- **Recessed Optic Well** `#080D18` — Account identity capsule, cryptographic handshake badge bed, and secondary toggle well
- **Glass Rim Slate** `#1E2942` — Crisp 1px refractive glass card border, concentric reticle hairlines, and corner chrome edge
- **Pure Quartz White** `#F8FAFC` — Card headline, primary status copy, and high-contrast verification button text
- **Cool Indigo Muted** `#8B9BB8` — Account subtitle, inactive toggle labels, and helper status descriptions
- **Aurora Electric Cyan** `#38BDF8` — Concentric fingerprint ridge glow, sweeping biometric scan beam, and internal top aurora sheen
- **Aurora Prism Violet** `#818CF8` — Secondary internal glass aurora refraction, cryptographic key handshake accent, and active Hardware Key highlight
- **Verified Unlock Emerald** `#10B981` — Emerald verified lock-unlock burst, radiating success ring, and unlocked shield checkmark
- **Retry Alert Rose** `#F43F5E` — Simulate Retry error aura, shake state ring accent, and retry alert indicator

## Typography
- **Card heading, verification phase titles & Controls headings** — Plus Jakarta Sans (OFL), weights 500/600/700. Self-host the font files.
- **Primary Verify trigger, Hardware Key / Retry pills & stage chrome** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Account email pill, ECDSA P-256 badge, nonce signature & TSX code** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-viewport 100dvh centered flexbox studio stage positioning ONE refractive dark-glass passkey authentication card dead-center on uniform #060912 with generous midnight obsidian breathing room on all four sides. At 1440x900 desktop, the centered auth card maintains realistic reusable modal dimensions: width 428px (max-w-[428px] w-full), internal padding 28px, vertical rhythm stacking compact identity header -> 164px concentric biometric optic ring + dynamic status/handshake strip -> full-width 48px 'Verify with Passkey' primary button -> compact 2-column quick toggle footer ('Hardware Key' & 'Simulate Retry') for a sculpted total card height of ~510px that sits effortlessly within 900px height with zero clipping. At 390x844 mobile, the card adapts cleanly inside calc(100vw - 24px) with comfortable touch targets (>= 44px) and strictly 0px horizontal overflow. Outer bottom-right corner chrome pins strictly at 16px inset (bottom-4 right-4).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% precision code-rendered refractive dark-glass layers, custom geometric inline SVG concentric fingerprint ridges, rotating optic reticle arcs, hardware key emblem, animated scan wave, and Lucide vector icons (zero photographs, zero third-party logos, zero external network assets).

## Shapes
- Border radius: 24px refractive dark-glass card shell, 9999px concentric biometric optic ring, identity pill, cryptographic handshake badge, and corner stage chrome capsule, 14px primary Verify trigger button, 12px Hardware Key & Simulate Retry quick toggles, 16px Controls popover, 14px left radius on Code drawer. (token: `full`)

## Components
- Pure Midnight Obsidian Studio Stage (min-h-[100dvh] w-full bg-[#060912] flex items-center justify-center p-3 sm:p-8 overflow-x-hidden relative.)
- Refractive Glass Header & Account Identity Pill (Card wrapper: relative w-full max-w-[428px] rounded-[24px] border border-[#1E2942] bg-[#0D1322] p-6 sm:p-7 overflow-hidden shadow-[0_30px_72px_-20px_rgba(0,0,0,0.92),inset_0_1px_0_rgba(255,255,255,0.08)].)
- Glowing Concentric Vector Fingerprint & Optic Ring (Flex column items-center justify-center py-5 relative; fixed-height status badge strip (min-h-[56px]) prevents vertical card bounce across phases.)
- Primary Passkey Trigger & Quick State Toggles (Space-y-3 mt-2; primary button h-12 w-full rounded-[14px]; quick toggles sit in grid grid-cols-2 gap-2.5 with h-10 rounded-[12px] buttons.)
- Corner Stage Chrome Pill (data-vf-stage-chrome) (Outer wrapper carries data-vf-stage-chrome and pins fixed bottom-4 right-4 z-30.)
- Floating Controls Popover & Copyable TSX Code Drawer (Controls popover: fixed bottom-[64px] right-4 z-40 w-[296px] max-w-[calc(100vw-24px)] rounded-[16px] border border-[#1E2942] bg-[#0D1322] p-4 shadow-[0_24px_60px_-14px_rgba(0,0,0,0.88)]. Code drawer: fixed right-0 top-0 bottom-0 z-50 w-full max-w-[560px] flex flex-col border-l border-[#1E2942] bg-[#060912] text-[#F8FAFC]; both close on Escape or outside click.)

## Do's and Don'ts
- Don't: Do NOT omit the exact HTML attribute data-vf-stage-chrome on the outer fixed bottom-right floating corner chrome wrapper (pinned at 16px inset via bottom-4 right-4).
- Don't: Do NOT render any permanent top navbar, page heading, marketing paragraph, sidebar, open toolbar, or page footer anywhere on the studio stage.
- Don't: Do NOT let aurora gradients, spotlights, or radial glows bleed onto the outer #060912 studio backdrop; keep ALL aurora refraction strictly clipped inside the card's overflow-hidden shell so the viewport edges stay 100% uniform pure solid #060912.
- Don't: Do NOT render any 'VibeFather' or 'Template by VibeFather' credit text, badge, or link anywhere in the live UI — omit [CREDIT] rendering on this pure-stage standalone component.
- Don't: Do NOT include any calendar years or date timestamps anywhere in visible UI copy, nonce labels, or exported code comments.
- Don't: Do NOT use real OS biometric trademarks, identity provider brands, or hardware security key brand names anywhere in UI copy or code.
- Don't: Do NOT include external CDN URLs, Google Fonts links, third-party script URLs, or external audio files anywhere in HTML, CSS, JS, or inside the Code drawer's exported TSX string.
- Don't: Do NOT initialize or play Web Audio before the first direct user pointer or keyboard gesture.
- Don't: Do NOT allow horizontal overflow at 390x844 mobile or 1440x900 desktop, and never gate initial visibility behind scroll or IntersectionObserver opacity-0.

## Motion
- Concentric biometric scan wave: clicking 'Verify with Passkey' sweeps a luminous cyan scan bar top-to-bottom across the vector fingerprint ridges while smoothly tracing ridge paths with stroke-dashoffset over 1050ms.
- Cryptographic key handshake morph: seamlessly transitions from scan beam into a glowing violet-cyan key handshake badge displaying the ephemeral signed ECDSA nonce over 800ms.
- Emerald verified lock-unlock burst: snaps into an emerald unlocked padlock/shield with two concentric expanding halo ripples and a subtle celebratory scale overshoot (cubic-bezier(0.34, 1.56, 0.64, 1)).
- Tactile retry shake detent: clicking 'Simulate Retry' triggers a crisp damped 380ms horizontal shake animation with rose-amber aura transition and instant retry button.
- Gesture-gated Web Audio crystalline chimes: delicate optic scan shimmer, handshake tick, consonant emerald unlock chord, and muted retry cue obeying mute and prefers-reduced-motion.

## Imagery
100% precision code-rendered refractive dark-glass layers, custom geometric inline SVG concentric fingerprint ridges, rotating optic reticle arcs, hardware key emblem, animated scan wave, and Lucide vector icons (zero photographs, zero third-party logos, zero external network assets).

## Tone
Luminous dark-glass optical security — serene midnight depth, crisp aurora refraction contained inside the glass, tactile precision, and trustworthy emerald confirmation.

---
— Prompt by VibeFather · https://vibefather.ai/t/biometric-passkey-auth-card · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
