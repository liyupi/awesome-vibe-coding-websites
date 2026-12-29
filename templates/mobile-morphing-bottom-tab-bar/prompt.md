# Mobile Morphing Bottom Tab Bar

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure zero-chrome standalone UI component stage presenting the [BRAND] Mobile Morphing Bottom Tab Bar centered on a solid frosted-daylight studio backdrop (#F5F6F8). The ~376px rounded frosted glass dock features 4 navigation tabs ([TAB_LABELS]) with a real spring-sliding active pill highlight, a pulsing coral unread count badge on the Inbox tab, an elevated center '+' orb that rotates 45deg and fans open 3 radial quick-create actions ([QUICK_ACTIONS]), a light/dark dock theme switch, and procedural Web Audio mechanical tap clicks. All playground controls, copyable TSX code, and optional credit live inside a compact bottom-right floating Controls & Code pill tagged with data-vf-stage-chrome.

- Audience: Frontend developers, design engineers, and mobile web creators building tactile navigation bars and micro-interactions.
- Goal: Showcase a museum-grade, immediately interactive mobile morphing tab bar primitive with zero outer chrome, smooth 60fps spring kinematics, and copyable React + Tailwind code.
- Tone: Crisp, tactile, precision-engineered frosted daylight studio clarity.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource-variable/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false } so static files run cleanly from any relative subpath with zero source maps.
  - Import @fontsource-variable/plus-jakarta-sans and @fontsource/jetbrains-mono directly in src/main.tsx; configure Tailwind fontFamily sans and mono to use them.
  - Centralize all default copy, [BRAND], [TAB_LABELS], [QUICK_ACTIONS], [ACCENT_HEX], spring presets, and code-drawer template text in src/content.ts.
  - Implement a lightweight requestAnimationFrame damped spring physics hook in src/lib/spring.ts supporting stiffness/damping presets (Snappy, Bouncy, Silk) plus instant snapping when prefers-reduced-motion is active.
  - Implement procedural Web Audio synthesis in src/lib/audio.ts (lazy AudioContext created only on first pointer/keyboard gesture) producing soft filtered mechanical tap clicks, radial fan open/close chimes, and badge-clear confirmation ticks with zero external audio files.
  - Set document <title> to '[BRAND] — Mobile Morphing Bottom Tab Bar' and include an inline geometric SVG favicon in index.html.

## Variables
- [BRAND] — App or design system name (default: "Camber"). Fictional app name used in the page title, accessible aria labels, and the generated TSX snippet inside the Code drawer.
- [TAB_LABELS] — Four primary navigation tab labels (comma-separated) (default: "Home, Explore, Inbox, Profile"). Exactly four concise 1-word labels occupying slots 1, 2, 4, and 5 around the center floating '+' action orb.
- [QUICK_ACTIONS] — Three radial quick-create action labels (comma-separated) (default: "New Note, Voice Clip, Quick Snap"). Three short 1-2 word actions fanned cleanly in an arc above the elevated center '+' orb.
- [ACCENT_HEX] — Primary accent hex color (default: "#2563EB"). Hex color driving the center floating orb highlight, active tab icon/label tint, and spring pill glow.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/mobile-morphing-bottom-tab-bar in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Studio Daylight Backdrop `#F5F6F8` — Pure uniform zero-chrome studio stage background across the full viewport
- Frosted Light Dock `#FFFFFF` — Translucent light glass dock capsule (rgba(255,255,255,0.88) + 20px blur) and radial action pill fill
- Frosted Obsidian Dock `#121622` — Translucent dark glass dock capsule (rgba(18,22,34,0.92) + 20px blur) when Dark bar mode is active
- Electric Cobalt `#2563EB` — Primary accent ([ACCENT_HEX]) for the center '+' orb, active pill outline, and active tab label/icon
- Deep Indigo `#4F46E5` — Secondary orb gradient stop creating optical jewel depth and specular glow on the center '+' button
- Signal Coral `#F43F5E` — Animated pulsing unread badge pill on the Inbox tab and accent dot for the Voice Clip radial action
- Teal Mint `#0D9488` — Icon accent for the New Note radial action pill and subtle confirmation chip check mark
- Slate Ink `#0F172A` — High-contrast primary labels on light surfaces and active icon fill
- Muted Slate `#64748B` — Inactive tab icons, subtle micro-labels, and secondary drawer control metadata

### Typography
- UI Display & Labels: Plus Jakarta Sans Variable (OFL), weights 500/600/700
- Badges & Code Snippet: JetBrains Mono (OFL), weights 400/500

### Layout & motion
- Spacing: Viewport fills 100svh with pure #F5F6F8 canvas, centered flex layout, 16px horizontal safety padding (px-4) so the 376px dock fits 390px mobile with 0px overflow. Dock height 76px, inner horizontal padding 10px, 5 equal-feel grid columns (1fr 1fr 72px 1fr 1fr). Radial quick-create arc floats 82px above the center orb with crisp 12px visual breathing room between pills.
- Radius: Dock outer capsule 28px (rounded-[28px]), spring-sliding active pill 20px (rounded-[20px]), center '+' orb 9999px (full circle), radial quick-create pills 9999px (full pill capsules), floating Controls & Code bar 9999px, collapsible drawer cards 20px.
- Motion: Spring-sliding active tab highlight pill measures the active tab slot via ResizeObserver / offsetLeft + offsetWidth and interpolates horizontal position (x), width (w), and subtle travel scale-stretch via a real damped harmonic spring solver (default Snappy: stiffness 420, damping 30; Bouncy: stiffness 340, damping 19; Silk: stiffness 240, damping 28).
- Motion: Center '+' orb smoothly rotates from 0deg to 45deg with crisp tactile press scale (0.92 on pointerdown) while fanning 3 radial quick-create pills from the orb origin into a symmetric arc (left -102px/-72px, center 0px/-96px, right +102px/-72px) with 40ms staggered spring entrances and opacity ramps.
- Motion: Unread notification badge ('3') features a subtle continuous concentric coral pulse ring (2.2s ease-out infinite) and crisp pop-scale clear animation when the user taps the Inbox tab.
- Motion: Light/Dark dock theme toggle cross-fades surface background, hairline border, and icon inks smoothly over 260ms cubic-bezier(0.22, 1, 0.36, 1).
- Motion: All spring animations and pulse loops cleanly collapse to crisp instant transitions when prefers-reduced-motion: reduce is enabled.
- Imagery: 100% code-crafted optical glass surfaces, layered ambient elevation shadows, crisp hairline top specular highlights, and razor-sharp Lucide vector icons. Zero photographs, zero external bitmaps, zero phone hardware bezels.

## Pages & Sections
### [BRAND] — Mobile Morphing Bottom Tab Bar (`index.html`)
1. **Pure Studio Stage & Morphing Bottom Tab Bar** — A completely pure, zero-chrome #F5F6F8 studio stage centering ONLY the interactive Mobile Morphing Bottom Tab Bar component (no page heading, no top navbar, no subtitle paragraph, no phone frame, no visible footer). The component opens in its signature high-recognition interactive state: tab 1 ('Home') active inside the glowing cobalt-tinted spring pill, tab 4 ('Inbox') displaying a live pulsing coral unread badge ('3'), and the center elevated cobalt-indigo '+' orb rotated 45deg with the 3 radial quick-create action pills ('New Note' with FilePlus2 teal icon, 'Voice Clip' with Mic coral icon, 'Quick Snap' with Camera cobalt icon) fanned cleanly open in a balanced arc directly above the dock. Each of the 4 navigation slots renders a crisp 20px Lucide icon (Home, Compass, Bell, User) stacked above an 11px medium label ([TAB_LABELS]) with >=44px touch targets. Clicking any tab glides the spring highlight pill smoothly to that slot, subtly bounces the selected icon, closes the radial fan if open, and plays a soft synthesized mechanical tap click (once audio is unlocked); clicking 'Inbox' clears the unread count badge with a subtle floating micro-toast chip ('Inbox caught up') positioned unobtrusively above the dock for 1.6s. Clicking the center orb toggles the 3 radial quick-create pills open or closed with staggered spring motion and an ascending/descending soft Web Audio chime. Clicking any of the 3 fanned quick-create pills triggers a crisp detent pulse, collapses the fan, and displays a sleek floating confirmation chip (e.g. 'New Note started') that auto-dismisses cleanly. Keyboard support: keys 1-4 select tabs, Space toggles the center '+' fan, D toggles Light/Dark dock mode, and M toggles sound.
   Layout: Full-viewport min-h-screen w-full bg-[#F5F6F8] flex items-center justify-center px-3 sm:px-6 overflow-x-hidden. Centered stage assembly max-w-[376px] w-full pt-28 pb-6 relative flex flex-col items-center justify-center so the fanned 3 radial pills (span ~344px, guaranteed inside 390px mobile viewport with 0px horizontal overflow) and the 76px-tall frosted glass dock sit visually centered as a balanced sculptural composition. The dock chassis uses grid-cols-[1fr_1fr_68px_1fr_1fr] items-center relative h-[76px] rounded-[28px] px-2.5 with an absolute pointer-events-none sliding pill behind the tabs and a center elevated 54px orb (-translate-y-3.5) with a crisp surface halo ring and multi-layer cobalt ambient glow.
   Motion: 60fps requestAnimationFrame spring-driven active pill glide with subtle velocity-linked horizontal elongation; 40ms staggered radial arc spring fan-out and collapse for the 3 quick-create pills; 45deg center orb rotation with pointer-down tactile compression (scale 0.92); continuous subtle coral radar ring on the unread badge; instant state snapping under prefers-reduced-motion.
2. **Corner Controls & Code Pill (data-vf-stage-chrome)** — A minimal floating chrome wrapper fixed strictly at the bottom-right viewport corner (fixed bottom-4 right-4 z-50) carrying the required HTML attribute data-vf-stage-chrome so thumbnail capture automatically hides it while live visitors retain full interactive control. Inside the pill sit two compact triggers: 'Controls' (SlidersHorizontal icon) and 'Code' (Code2 icon), both closed by default so the studio canvas stays completely clean on first load. Opening 'Controls' reveals a refined frosted popover anchored above the pill containing: (1) Dock Surface segmented toggle ('Light' / 'Dark') that morphs the dock capsule between frosted daylight white and frosted obsidian dark while keeping the clean studio stage crisp, (2) Radial Fan toggle ('Open' / 'Closed') mirroring the center orb state, (3) Spring Feel segmented selector ('Snappy' / 'Bouncy' / 'Silk') that live-updates stiffness and damping physics, (4) Unread Badge quick controls ('+1 Unread' and 'Reset to 3'), (5) Accent Color swatches (#2563EB Electric Cobalt, #0D9488 Teal Mint, #7C3AED Iris Violet, #EA580C Signal Amber), (6) Web Audio Sound toggle ('Sound On' / 'Muted') with live volume icon feedback, and (7) a quiet divider line at the very bottom of the Controls drawer holding the subtle optional [CREDIT] link ('Template by VibeFather' -> https://vibefather.ai/t/mobile-morphing-bottom-tab-bar). Opening 'Code' reveals a compact dark-tinted monospace code drawer with a working 'Copy TSX' button (with 'Copied' checkmark feedback) showing a clean, self-contained React + Tailwind TSX implementation reflecting the active [BRAND], tab labels, accent color, and theme mode.
   Layout: Fixed wrapper div at fixed bottom-4 right-4 z-50 with attribute data-vf-stage-chrome. Compact horizontal frosted capsule pill (height 40px, rounded-full, px-1.5, subtle shadow and 1px border). Popover drawers anchor directly above the pill (absolute bottom-12 right-0) with responsive widths w-[min(328px,calc(100vw-32px))] for Controls and w-[min(460px,calc(100vw-32px))] for Code, max-h-[72vh] overflow-y-auto, ensuring 0px horizontal overflow at 390px mobile width. Clicking outside or pressing Escape closes the active drawer cleanly.
   Motion: Drawers enter and exit with a crisp 180ms origin-bottom-right scale (0.96 -> 1) + translateY (6px -> 0) + opacity transition.

## Assets
- icon: lucide-react (ISC) installed via npm and bundled locally: Home, Compass, Bell, User, Plus, FilePlus2, Mic, Camera, SlidersHorizontal, Code2, Volume2, VolumeX, Sun, Moon, Check, Copy, X, RotateCcw
- font: @fontsource-variable/plus-jakarta-sans (OFL-1.1) and @fontsource/jetbrains-mono (OFL-1.1) installed via npm and imported locally in src/main.tsx; zero remote font links

## Don'ts
- No outer page headers, hero titles, marketing descriptions, permanent sidebars, breadcrumbs, or visible stage footers outside the compact bottom-right data-vf-stage-chrome pill and its collapsible Controls drawer.
- Never draw a fake smartphone bezel, device frame, dynamic island, status bar clock, battery icon, or proprietary OS branding (no iOS, Apple, Android, or commercial mobile OS names).
- Always place the floating Controls & Code pill strictly at fixed bottom-4 right-4 with the exact HTML attribute data-vf-stage-chrome on its outer wrapper, and keep both drawers closed by default on initial load.
- Place the optional [CREDIT] link strictly inside the bottom of the collapsible Controls drawer (inside data-vf-stage-chrome), never directly on the studio canvas.
- No backend, no external APIs, no CDN scripts or stylesheets, no remote fonts, and no external audio files; synthesize all tap/chime feedback locally with the Web Audio API only after first user gesture.
- No calendar dates or years anywhere in the UI copy or code comments shown to users.
- No competitor names or references anywhere in copy, code, or metadata.
- No source maps in production build (build.sourcemap: false) and always use relative asset base path (base: './').
- Ensure 0px horizontal overflow at both 1440x900 desktop and 390x844 mobile viewports, and keep all component elements immediately visible on load without hiding behind IntersectionObserver triggers.
- Respect prefers-reduced-motion across every spring animation, radial fan reveal, and unread badge pulse.

---
— Prompt by VibeFather · https://vibefather.ai/t/mobile-morphing-bottom-tab-bar · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
