# Mobile Miniapp Capsule Nav Header

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build a standalone, zero-chrome Mobile Miniapp Capsule Nav Header UI component centered on a clean cool studio backdrop (#F5F7FA). It presents a translucent frosted-glass navigation bar with adaptive Back/Home navigation, spring-animated route title transitions, and a signature right dual-action capsule pill (More three-dot ellipsis | hairline divider | Close concentric ring) wired to a frosted spring Action Sheet (Share, Pin, Copy Link, Reload, Floating Bubble, Permissions), an adaptive light/dark scroll-aware header state, Web Audio tactile clicks, and a minimal fixed bottom-4 right-4 Controls/Code pill tagged with data-vf-stage-chrome.

- Audience: Mobile web engineers, design-system builders, and embedded mini-app developers crafting native-grade navigation headers in React.
- Goal: Provide a crisp, tactile, zero-chrome reference implementation of the mini-app translucent header and capsule menu interaction with copyable TSX code.
- Tone: Calm, crystalline, precise, and optically balanced—relying on subtle frost, hairline borders, and smooth spring physics.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS v4
- Libraries: motion (MIT), lucide-react (ISC), @fontsource-variable/plus-jakarta-sans (OFL-1.1), @fontsource-variable/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure Vite with base: './' and build.sourcemap: false so static assets resolve relatively without shipping source maps.
  - Import @fontsource-variable/plus-jakarta-sans, @fontsource-variable/inter, and @fontsource/jetbrains-mono in src/main.tsx with zero external CDN links.
  - Store all copy, routes, action-sheet tile labels, permission toggles, and copyable TSX snippets in src/content.ts for effortless brand swapping.
  - Create src/lib/sound.ts using the Web Audio API to synthesize delicate glass-tap clicks, action-sheet lift whooshes, and confirmation ticks gated behind first user interaction.
  - Export the clean reusable header primitive from src/components/MiniAppCapsuleHeader.tsx and action sheet from src/components/CapsuleActionSheet.tsx so the Code drawer reflects real production props.

## Variables
- [BRAND] — Fictional mini-app name (default: "Lumen Tea Club"). Displayed in the root header, action sheet identity row, and reopen pill.
- [PRIMARY_ROUTE] — Default active nested route title (default: "Matcha Tasting Pass"). Shown centered in the navigation bar on initial load so Back and Capsule controls are immediately visible.
- [ITEM_SUBTITLE] — Concise detail subtitle inside the active view (default: "Ceremonial First Flush · Counter B"). Short non-dated line shown in the mini-app view card.
- [IMMERSIVE_ROUTE] — Title of the dark-frost immersive hero route (default: "Roast Explorer"). Demonstrates automatic light-on-dark translucent capsule contrast.
- [PASS_CODE] — Short non-dated pass or reference identifier (default: "Pass #LT-309"). Displayed in monospace inside the active card.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/mobile-miniapp-capsule-nav-header in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Cool Daylight Stage `#F5F7FA` — Pure uniform studio canvas surrounding the standalone mini-app frame.
- Porcelain Surface `#FFFFFF` — Primary mini-app viewport surface, active cards, and frosted light nav bar base.
- Mist Hairline `#E2E8F0` — 1px outer frame border, subtle card dividers, and capsule ring stroke.
- Slate Obsidian `#0F172A` — High-contrast navigation titles, capsule glyphs in light mode, and primary copy.
- Cool Slate `#64748B` — Secondary metadata, route breadcrumbs, and action sheet tile captions.
- Cobalt Frost `#2563EB` — Primary interactive highlight, active route badge, and focus indicators.
- Glacier Sky Wash `#E0F2FE` — Soft ambient translucent wash behind the frosted navigation bar.
- Mint Glass Wash `#DCFCE7` — Secondary soft organic wash paired with Glacier Sky behind the header blur.
- Midnight Immersion `#1E293B` — Dark hero gradient base for the adaptive dark-frost capsule route.
- Emerald Verified `#10B981` — Pinned mini-app indicator dot, live toast confirmation, and permission toggles.

### Typography
- Navigation Titles & Headings: Plus Jakarta Sans (OFL), weights 600/700
- UI Controls & Body Copy: Inter (OFL), weights 400/500/600
- Pass IDs & Code Drawer: JetBrains Mono (OFL), weights 400/500

### Layout & motion
- Spacing: Centered studio stage with 16px mobile / 24px desktop padding; standalone mini-app frame max-width 404px (0px overflow at 390px), sticky top header height 56px with symmetrical 88px left/right action slots so the centered title never drifts, and >= 44px effective touch targets on navigation triggers and action sheet tiles.
- Radius: 28px standalone component frame, 9999px right dual-action capsule pill and left Back/Home pill, 24px top corners on the slide-up frosted action sheet, 18px rounded action tiles and preview cards.
- Motion: Route navigation transitions smoothly slide incoming views horizontally (24px travel + opacity cross-fade, spring stiffness 380, damping 32) while the header title animates vertically with subtle mask fade.
- Motion: Scrolling the internal mini-app viewport interpolates header background frost opacity (0.45 -> 0.86), backdrop-blur depth, and hairline bottom border smoothly at 60fps.
- Motion: Tapping the three-dot capsule trigger springs open the frosted bottom Action Sheet from the bottom edge of the frame with a subtle staggered tile entrance (20ms cadence).
- Motion: Tapping the concentric Close ring smoothly scales the component card into a compact centered 'Reopen [BRAND]' pill (or floating bubble mode), springing seamlessly back open on tap.
- Motion: Every motion sequence gracefully degrades to instant crisp opacity transitions under prefers-reduced-motion.
- Imagery: 100% pure CSS frosted glass gradients, custom geometric SVG capsule glyphs (asymmetrical 3-dot ellipsis & concentric close circle), crisp Lucide icons, and subtle SVG botanical/abstract ambient mesh accents behind the translucent bar. Zero raster photos or external requests.

## Pages & Sections
### [BRAND] — Mini-App Capsule Header (`index.html`)
1. **Pure Cool Daylight Studio Stage** — Full-viewport uniform cool studio backdrop (#F5F7FA) holding ONLY the centered standalone Mobile Miniapp Capsule Nav Header component frame (max-width 404px, rounded-[28px], clean hairline border #E2E8F0, no fake phone bezel, no battery/clock status bar, no outer page headers, descriptions, or footers). When closed via the capsule Close button, a single clean centered recovery pill ('Reopen [BRAND]') appears to spring the component back into view.
   Layout: min-h-screen w-full flex items-center justify-center p-4 sm:p-6 bg-[#F5F7FA] overflow-x-hidden.
   Motion: Immediately visible in its active nested-route state on load; spring scale/opacity morph when minimized or reopened.
2. **Translucent Frosted Capsule Navigation Header** — Sticky 56px top navigation bar overlaying soft ambient Glacier Sky (#E0F2FE) and Mint (#DCFCE7) mesh gradients so backdrop-filter frost is immediately unmistakable. Left zone adapts cleanly across navigation depths: subtle brand badge on Root, crisp Back Chevron pill on Depth 1 (default active state), and dual Back | Home pill on Depth 2. Center zone renders the animated route title ('[PRIMARY_ROUTE]' by default) plus an optional subtle 'Pinned' emerald dot when pinned. Right zone houses the signature 86x32px Dual-Action Capsule Pill: left half holds an authentic custom SVG 3-dot horizontal menu icon (larger center dot), a 1px vertical hairline divider, and right half holds a custom SVG concentric ring-and-dot Close icon. Automatically switches between Light Frost and Dark Translucent styling on immersive routes.
   Layout: Sticky top-0 z-20 h-14 px-3.5 grid grid-cols-[92px_1fr_92px] items-center backdrop-blur-xl transition-colors.
   Motion: Left buttons smoothly scale/fade in when depth increases; centered title performs a crisp 12px vertical slide cross-fade; capsule halves deliver tactile scale-95 press detents with subtle Web Audio clicks.
3. **Interactive Scrollable Mini-App Preview Viewport** — Clean 456px-tall scrollable mini-app surface directly beneath the sticky header so users can genuinely scroll under the frosted glass and test real route transitions without leaving the component. Opens by default on Depth 1 ('[PRIMARY_ROUTE]') displaying a soft frosted daylight hero card ('[ITEM_SUBTITLE]', '[PASS_CODE]'), a prominent interactive button row to test header states ('Push Deep Page (Back + Home)' -> Depth 2, 'Preview Dark Frost Header' -> '[IMMERSIVE_ROUTE]', 'Open Capsule Menu (•••)' -> opens sheet), and clean scrollable studio notes cards below so scrolling visibly blurs behind the top bar.
   Layout: Relative h-[456px] overflow-y-auto px-4 pt-16 pb-5 space-y-3 bg-white.
   Motion: Horizontal spring route push/pop transitions; smooth scroll-linked header frost elevation; subtle shimmer feedback when Reload is tapped.
4. **Spring-Animated Frosted Capsule Action Sheet & Toast** — Triggered by clicking the capsule's left three-dot trigger (or Controls toggle). Slides up from the bottom edge of the 404px frame over a soft dimmed scrim. Features a compact header showing the mini-app monogram, '[BRAND]', a 'Verified Mini-App' badge, and live Pinned tag; two clean rows of rounded-2xl frosted action tiles (Row 1: Share, Pin/Unpin, Copy Link, Reload; Row 2: Floating Bubble, Permissions panel toggle, Send Note, Sound toggle); an expandable inline Permissions micro-drawer (Location & Clipboard toggle switches); and a full-width tactile Cancel bar. Every action displays a crisp floating frosted pill toast inside the frame.
   Layout: Absolute inset-0 z-30 inside the component frame so the action sheet stays cleanly scoped to the mobile surface with 24px top corners and balanced 4-column tile grids.
   Motion: Spring sheet rise (stiffness 420, damping 34), staggered tile opacity/y pop-in, and smooth floating toast auto-dismiss after 2.2s.
5. **Corner Studio Chrome Pill & Drawers (data-vf-stage-chrome)** — Compact floating porcelain pill pair strictly anchored to fixed bottom-4 right-4 with data-vf-stage-chrome on the wrapper: 'Controls' (SlidersHorizontal) and 'Code' (Code2). Opening 'Controls' (also tagged data-vf-stage-chrome) lets visitors switch Header Theme (Auto Adaptive / Light Frost / Dark Translucent), Navigation Depth (Root / Detail / Deep Back+Home), toggle the Capsule Action Sheet directly, toggle Web Audio sound (On / Muted), and includes the subtle optional [CREDIT] link ('Template by VibeFather') solely at the bottom of the drawer. Opening 'Code' (tagged data-vf-stage-chrome) presents copyable TypeScript React code for MiniAppCapsuleHeader and CapsuleActionSheet with a working Copy button.
   Layout: fixed bottom-4 right-4 z-40 flex items-center gap-1.5; popovers stay safely inside 390px viewports with zero horizontal overflow.
   Motion: Crisp bottom-right spring scale-in (200ms) with click-outside and Escape dismissal.

## Assets
- icon: Install lucide-react (ISC) for Back chevron, Home, Share2, Pin, Link2, RotateCw, Minimize2, ShieldCheck, MessageSquare, Volume2, VolumeX, SlidersHorizontal, Code2, Check, and Copy icons; draw the signature 3-dot ellipsis and concentric close ring as bespoke inline SVG paths inside the capsule pill.
- image: All frosted ambient meshes, monogram emblems, and translucent glass textures are pure CSS and inline SVG with zero external raster assets.
- font: Self-host Plus Jakarta Sans (@fontsource-variable/plus-jakarta-sans), Inter (@fontsource-variable/inter), and JetBrains Mono (@fontsource/jetbrains-mono), all OFL-1.1, imported in src/main.tsx.

## Don'ts
- Do not add any outer page header, navbar, hero headline, marketing description, sidebar, or canvas footer outside the standalone component frame.
- Do not draw a fake smartphone hardware bezel, notch, dynamic cutout, signal/battery status bar, or commercial device silhouette around the component.
- Do not omit data-vf-stage-chrome on the fixed bottom-4 right-4 Controls/Code pill wrapper or its open drawer/modal elements.
- Do not place the VibeFather [CREDIT] link on the open canvas; keep it strictly inside the collapsible Controls drawer.
- Do not mention or imitate any real super-app, payment platform, messaging platform, or mobile operating-system brand names, logos, or trademarks anywhere in UI copy or code.
- Do not display calendar dates, timestamps, or years anywhere on the frontend UI.
- Do not load external fonts, images, scripts, or audio over the network; synthesize all UI clicks locally with the Web Audio API.
- Do not allow horizontal overflow at 390px viewport width or ship source maps in dist/.
- Do not hide initial content with opacity-0 or clip-path scroll triggers; render immediately in the active frosted nested-route state.

---
— Prompt by VibeFather · https://vibefather.ai/t/mobile-miniapp-capsule-nav-header · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
