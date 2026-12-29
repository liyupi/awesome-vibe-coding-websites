---
name: "Mobile Social Share Sheet Drawer"
rounded: "full"
colors:
  frosted_daylight_stage: "#F5F7FA"
  optical_sky_bloom: "#DBEAFE"
  frosted_glass_sheet: "#FFFFFF"
  hairline_frost_border: "#E2E8F0"
  studio_slate_ink: "#0F172A"
  cool_mist_slate: "#64748B"
  signal_cobalt_glass: "#2563EB"
  confirmed_emerald_pop: "#059669"
typography:
  preview_title_contact_names_channel_tile_labels_toast_copy_and_drawer_controls: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  custom_share_url_pill_qr_payload_badge_and_tsx_code_inspector: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Optically centered zero-chrome bright studio composition with zero outer header, marketing text, or footer and zero clipped bottom edges. The standalone frosted share sheet measures w-[min(404px,calc(100vw-32px))] with 18px internal padding, 14px vertical rhythm between preview card, horizontal contact strip, and generic channel tile grid, and >=44px tap areas on every contact avatar and action tile."
radius: "32px frosted share sheet drawer shell, 20px inner link preview card and QR panel, 16px channel action tiles, 9999px top grabber pill, circular vector avatars, check badges, and live micro-toast, and 18px floating Controls/Code popovers."
---

# Mobile Social Share Sheet Drawer — Design System

## Overview
A pure zero-chrome standalone Mobile Frosted Native Share Sheet Drawer UI component centered cleanly on a bright frosted daylight studio stage (#F5F7FA) for [BRAND] sharing '[ITEM_TITLE]' ('[ITEM_SUBTITLE]', custom link '[SHARE_URL]'). Features a translucent glass preview card with bespoke geometric artwork and copyable link pill, a horizontal quick-contact avatar row with custom illustrated vector portraits and spring check selection, five generic trademark-free channel action tiles (Copy Link, Save Poster with real offline Canvas PNG download, QR Code toggling an inline scannable procedural SVG QR view, Email, and Quick-Send), and a floating '[COPIED_LABEL]' micro-toast — paired with ONE compact floating Controls and Code pill strictly at fixed bottom-4 right-4.

- Audience: Mobile UI engineers, design systems designers, and indie makers building frosted glass share drawers and tactile link-sharing flows in React and TypeScript.
- Tone: Luminous, frosted optical glass clarity with calm architectural minimalism and crisp tactile micro-feedback.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Frosted Daylight Stage** `#F5F7FA` — Pure uniform zero-chrome full-viewport bright studio backdrop
- **Optical Sky Bloom** `#DBEAFE` — Soft diffused studio light field behind the frosted glass drawer to reveal translucent blur depth
- **Frosted Glass Sheet** `#FFFFFF` — Translucent glass drawer surface (bg-white/78 backdrop-blur-2xl) with crisp specular white upper rim
- **Hairline Frost Border** `#E2E8F0` — Delicate 1px borders around link preview card, action tiles, and floating corner pill
- **Studio Slate Ink** `#0F172A` — Primary preview headline, action tile titles, procedural QR modules, and micro-toast background
- **Cool Mist Slate** `#64748B` — Secondary metadata, contact first names, URL caption, and drawer labels
- **Signal Cobalt Glass** `#2563EB` — Primary Send-to-Contacts CTA, active QR toggle highlight, and quick-send radar wave
- **Confirmed Emerald Pop** `#059669` — Spring-animated contact selection check badges, Copied check icon, and micro-toast icon glow

## Typography
- **Preview title, contact names, channel tile labels, toast copy, and drawer controls** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Custom share URL pill, QR payload badge, and TSX code inspector** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Optically centered zero-chrome bright studio composition with zero outer header, marketing text, or footer and zero clipped bottom edges. The standalone frosted share sheet measures w-[min(404px,calc(100vw-32px))] with 18px internal padding, 14px vertical rhythm between preview card, horizontal contact strip, and generic channel tile grid, and >=44px tap areas on every contact avatar and action tile.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% pure code-drawn frosted geometric SVG artwork and Lucide iconography with zero external image requests. Includes a luminous architectural cover-art SVG thumbnail for [ITEM_TITLE], 6 distinct custom illustrated geometric vector portraits for the quick-contact row (expressive minimalist stylized SVG portraits with distinct studio tones — never plain initials circles), and a deterministic 25x25 scannable-style procedural SVG QR code matrix.

## Shapes
- Border radius: 32px frosted share sheet drawer shell, 20px inner link preview card and QR panel, 16px channel action tiles, 9999px top grabber pill, circular vector avatars, check badges, and live micro-toast, and 18px floating Controls/Code popovers. (token: `full`)

## Components
- Zero-Chrome Frosted Daylight Glass Stage (min-h-screen w-full overflow-x-hidden bg-[#F5F7FA] flex items-center justify-center p-4 py-8 relative.)
- Standalone Frosted Glass Share Sheet Drawer (w-[min(404px,calc(100vw-32px))] rounded-[32px] bg-white/78 backdrop-blur-2xl border border-white/90 ring-1 ring-[#E2E8F0]/80 shadow-[0_28px_72px_-20px_rgba(15,23,42,0.12),0_4px_14px_-4px_rgba(15,23,42,0.05)] p-[18px] flex flex-col gap-[14px] relative. Quick-contact strip uses overflow-x-auto no-scrollbar snap-x flex gap-3 pb-1; channel action tiles use a tidy 5-column (desktop/standard) or balanced 3+2 wrap grid with >=44px tap areas and zero overflow at 390px.)
- Floating Corner Controls & Code Chrome (fixed bottom-4 right-4 z-50 flex flex-col items-end gap-2 with data-vf-stage-chrome on the outer wrapper. Popovers constrain to min(340px, calc(100vw - 32px)) and max-h-[70vh] overflow-y-auto with 0px horizontal overflow at 390x844 mobile.)

## Do's and Don'ts
- Don't: Do NOT render any outer page navbar, hero heading, explanatory paragraph, marketing cards, or visible footer outside the standalone frosted share sheet; keep the studio backdrop pure #F5F7FA with soft diffused glass blooms strictly behind the drawer.
- Don't: Do NOT clip the bottom of the share sheet drawer or pin it awkwardly to a fake bottom bezel; center the complete rounded sheet optically with breathing room at both 390x844 mobile and 1440x900 desktop.
- Don't: Do NOT omit the data-vf-stage-chrome attribute on the fixed bottom-4 right-4 floating Controls/Code wrapper, and keep the subtle [CREDIT] link strictly inside the Controls drawer.
- Don't: Do NOT include ANY real social network, messaging app, email provider, or OS wireless sharing trademark names or brand logos anywhere (only generic Copy Link, Save Poster, QR Code, Email, Quick-Send).
- Don't: Do NOT draw plain initials-only circles for contact avatars; render distinct custom illustrated geometric vector portraits in SVG code.
- Don't: Do NOT draw a commercial smartphone bezel, notch, Dynamic Island, or OS status bar around the share sheet.
- Don't: Do NOT display any calendar years, full calendar dates, or copyright years anywhere in the UI.
- Don't: Do NOT make any external network requests, external QR API calls, CDN font loads, or remote image fetches; generate the QR SVG, Canvas PNG poster, and Web Audio cues 100% locally offline.
- Don't: Do NOT emit source maps in dist/ or cause horizontal page overflow at 390x844 mobile or 1440x900 desktop.

## Motion
- Selecting or deselecting any quick-contact avatar springs an emerald checkmark badge into view over 240ms cubic-bezier(0.34, 1.56, 0.64, 1) while gently scaling the avatar ring and sliding open the dynamic 'Send to N selected' action pill.
- Clicking Copy Link morphs the tile icon into an emerald check for 1.8s and floats a crisp dark-frosted '[COPIED_LABEL]' micro-toast above the sheet in 200ms cubic-bezier(0.22, 1.15, 0.36, 1).
- Toggling QR Code cross-fades and smoothly transitions height into the procedural SVG QR Code card in 260ms with crisp high-contrast finder squares.
- Tapping Quick-Send pulses a subtle concentric cobalt glass radar ripple inside its tile icon for 900ms while showing a 'Nearby beam ready' micro-toast.
- All spring pops, toast slides, and radar waves respect prefers-reduced-motion: reduce with clean instant state swaps.

## Imagery
100% pure code-drawn frosted geometric SVG artwork and Lucide iconography with zero external image requests. Includes a luminous architectural cover-art SVG thumbnail for [ITEM_TITLE], 6 distinct custom illustrated geometric vector portraits for the quick-contact row (expressive minimalist stylized SVG portraits with distinct studio tones — never plain initials circles), and a deterministic 25x25 scannable-style procedural SVG QR code matrix.

## Tone
Luminous, frosted optical glass clarity with calm architectural minimalism and crisp tactile micro-feedback.

---
— Prompt by VibeFather · https://vibefather.ai/t/mobile-social-share-sheet-drawer · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
