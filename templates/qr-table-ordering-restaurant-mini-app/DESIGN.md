---
name: "QR Table Ordering Restaurant Mini-App"
rounded: "full"
colors:
  warm_ivory_paper: "#FAF6F0"
  editorial_linen_stage: "#EFE7DC"
  porcelain_card: "#FFFFFF"
  terracotta_hearth: "#C84B28"
  saffron_ochre: "#D98A2B"
  herb_olive: "#4B6B43"
  deep_espresso_ink: "#211915"
  warm_umber_muted: "#6E5D52"
  sandstone_hairline: "#E4D9C9"
typography:
  display_dish_headings: { family: "Fraunces", weights: [500, 600, 700] }
  ui_controls_body_copy: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  tabular_prices_ticket_codes: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Compact 4px/8px mobile rhythm inside the app shell: 16px horizontal screen padding, 84px sticky left category rail paired with a fluid dish column separated by a 1px #E4D9C9 hairline, 12px vertical card gap, >=44px touch targets on every stepper, filter chip, and tab. On desktop (>640px), centered balanced two-column stage (max-w-5xl, gap-10, 24px outer padding) pairing a 402px x min(820px, calc(100vh - 48px)) interactive mobile app viewport with a 340px scenario & table switcher column."
radius: "Mobile app cards 16px, dish SVG frames 14px, modifier chips and filter pills 9999px, bottom sheets top-24px, floating shared-cart capsule 9999px, desktop interactive viewport container 28px with hairline 1px #DDD0BE border and soft warm paper shadow (0 24px 60px -20px rgba(33,25,21,0.16))."
---

# QR Table Ordering Restaurant Mini-App — Design System

## Overview
An interactive mobile-first QR table ordering and group dining mini-app for [BRAND] ([CUISINE_SUBTITLE]), located at [LOCATION]. Diners scanning a table QR code land directly at [TABLE_CODE] to browse categorized dishes with bespoke SVG food art, customize spice and add-ons in a bottom sheet, coordinate a multi-diner shared table cart, track live kitchen firing rounds, and settle an itemized split-bill receipt.

- Audience: Sit-down restaurant guests dining solo or in groups of 2 to 6 on smartphones, plus hospitality founders and product teams previewing the full ordering loop on desktop.
- Tone: Warm, appetizing, unhurried, and hospitality-forward — like a tactile printed bistro menu paired with a crisp modern dining companion.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Warm Ivory Paper** `#FAF6F0` — Primary mini-app canvas background and scrollable menu surface
- **Editorial Linen Stage** `#EFE7DC` — Desktop (>640px) outer studio stage backdrop behind the centered interactive mobile viewport and control column
- **Porcelain Card** `#FFFFFF` — Dish cards, bottom sheets, kitchen tickets, and perforated receipt paper
- **Terracotta Hearth** `#C84B28` — Primary CTA buttons, active category indicator bar, spice badges, cart badge, and primary hero accent
- **Saffron Ochre** `#D98A2B` — Secondary culinary highlight for Chef Pick ribbons, active firing pulse, and second diner badge
- **Herb Olive** `#4B6B43` — Vegetarian/GF tags, ready/served status indicators, paid checkmarks, and third diner badge
- **Deep Espresso Ink** `#211915` — Primary headings, dish titles, floating cart capsule background, and WCAG AA body ink
- **Warm Umber Muted** `#6E5D52` — Dish descriptions, prep minutes, subtle metadata, and secondary labels
- **Sandstone Hairline** `#E4D9C9` — 1px architectural dividers, card borders, input outlines, and receipt perforations

## Typography
- **Display & Dish Headings** — Fraunces (OFL), weights 500/600/700. Self-host the font files.
- **UI Controls & Body Copy** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Tabular Prices & Ticket Codes** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Compact 4px/8px mobile rhythm inside the app shell: 16px horizontal screen padding, 84px sticky left category rail paired with a fluid dish column separated by a 1px #E4D9C9 hairline, 12px vertical card gap, >=44px touch targets on every stepper, filter chip, and tab. On desktop (>640px), centered balanced two-column stage (max-w-5xl, gap-10, 24px outer padding) pairing a 402px x min(820px, calc(100vh - 48px)) interactive mobile app viewport with a 340px scenario & table switcher column.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: Zero external photos or CDN URLs. Every menu category banner and all 14 menu items feature bespoke, multi-layered inline SVG culinary illustrations rendered in a cohesive warm editorial gouache-vector style (ceramic bowls, charred flatbread blisters, terracotta plates, saffron broth swirls, herb leaves, sesame specks, citrus slices, subtle warm cast shadows). Diner avatars use bespoke geometric portrait medallions in each diner's signature color (#C84B28 Maya, #4B6B43 Liam, #D98A2B Nadia).

## Shapes
- Border radius: Mobile app cards 16px, dish SVG frames 14px, modifier chips and filter pills 9999px, bottom sheets top-24px, floating shared-cart capsule 9999px, desktop interactive viewport container 28px with hairline 1px #DDD0BE border and soft warm paper shadow (0 24px 60px -20px rgba(33,25,21,0.16)). (token: `full`)

## Components
- Responsive Shell & Desktop Editorial Stage (Mobile <=640px: 100vw x 100dvh flex-col overflow-hidden container. Desktop >640px: min-h-screen bg-[#EFE7DC] subtle radial warm glow, centered flex row (gap-10) placing the interactive 402px mobile viewport on the left and the 340px editorial control panel on the right; every control directly drives the live React state inside the mobile viewport.)
- Compact Mini-App Header & Hero Table Banner (Sticky header (56px height) + 3-segment route pill bar (40px) over a full-width editorial terracotta/espresso gradient special banner (116px height with layered inline SVG dish illustration anchored right) and horizontally scrollable filter pill strip.)
- Sticky Category Sidebar & Illustrated Dish Menu (Two-column scroll container: left 88px sticky category nav (#F5EFE6 background, active item white with 3px left #C84B28 accent bar and bold espresso label), right fluid column of dish cards separated by subtle 1px #EAE0D2 dividers, with 96px bottom clearance so the floating cart capsule never obscures the last dish.)
- Dish Customization Bottom Sheet (Anchored bottom sheet constrained cleanly inside the mobile viewport (max-h-[85%], rounded-t-[24px], sticky drag handle header, scrollable options body, pinned bottom action bar with >=48px CTA).)
- Floating Shared Table Cart Capsule & Multi-Diner Cart Drawer (Floating pill bar (56px height, 12px inset, z-30) expanding into a layered bottom sheet drawer (max-h-[82%]) with grouped diner cards and pinned footer CTA.)
- Live Round Status & Hearth Timeline (Single-column scrollable feed inside the mobile viewport with a prominent terracotta-and-ivory ticket status hero card at top, vertical step rail, itemized per-dish status cards, and quick service action chips ('Request Ice Water', 'Extra Plates', 'Fresh Napkins').)

## Do's and Don'ts
- Don't: Never draw a commercial phone hardware silhouette, camera notch, dynamic island, or fake real-world OS status bar (no carrier icons, no real platform trademarks).
- Don't: Never mention real messaging super-apps, food delivery services, real restaurant chains, or any competitor names anywhere in UI, copy, code, or comments.
- Don't: Never display calendar years (such as 2025 or 2026), copyright years, or calendar date strings anywhere in the UI, receipts, or tickets; use relative elapsed minutes or service time only.
- Don't: Never make external network requests: zero CDN fonts, zero external image URLs, zero analytics, zero backend API calls.
- Don't: Never produce horizontal overflow at 390x844 mobile or 1440x900 desktop; at <=640px the app must render full-width edge-to-edge without any outer desktop studio padding or frame.
- Don't: Never leave the cart or kitchen tracker empty on initial load: pre-populate realistic fictional dishes, 3 diners, an active shared cart, and an active kitchen ticket so every screen looks rich immediately.
- Don't: Never output source maps in dist/ (build.sourcemap must be false) and always use relative Vite paths (base: './').
- Don't: Never use VibeFather as the restaurant name or anywhere inside the site except the optional subtle [CREDIT] link.

## Motion
- Bottom sheets (dish customizer and shared table cart drawer) glide up in 260ms cubic-bezier(0.22, 1, 0.36, 1) with backdrop scrim fading over 180ms.
- Adding an item triggers a 180ms spring scale pop (1 -> 1.08 -> 1) on the floating bottom cart capsule badge and total price readout.
- Category sidebar indicator pill slides smoothly between categories as the user taps or scrolls through menu sections.
- Kitchen tracker stage bar animates width smoothly over 360ms with a gentle warm saffron pulse dot on the active firing stage.
- All animations respect prefers-reduced-motion: reduce by disabling transforms and pulse animations while preserving instant state transitions.

## Imagery
Zero external photos or CDN URLs. Every menu category banner and all 14 menu items feature bespoke, multi-layered inline SVG culinary illustrations rendered in a cohesive warm editorial gouache-vector style (ceramic bowls, charred flatbread blisters, terracotta plates, saffron broth swirls, herb leaves, sesame specks, citrus slices, subtle warm cast shadows). Diner avatars use bespoke geometric portrait medallions in each diner's signature color (#C84B28 Maya, #4B6B43 Liam, #D98A2B Nadia).

## Tone
Warm, appetizing, unhurried, and hospitality-forward — like a tactile printed bistro menu paired with a crisp modern dining companion.

---
— Prompt by VibeFather · https://vibefather.ai/t/qr-table-ordering-restaurant-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
