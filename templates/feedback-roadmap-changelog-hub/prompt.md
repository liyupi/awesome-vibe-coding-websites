# Feedback Roadmap Changelog Hub

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A public product feedback board, 3-column roadmap and visual changelog hub for fictional SaaS product [BRAND] ('[HUB_SUBTITLE]', latest release '[LATEST_VERSION]'). Includes: (1) Feedback Board with category/status filters, Top/Trending/Newest sorting, tactile live upvoting, detail thread drawer with comments & bespoke SVG author portraits, and '+ Submit Idea' modal showing live duplicate-match hints while typing; (2) 3-Column Public Roadmap (Planned / In Progress / Shipped); (3) Visual Changelog Feed featuring code-drawn miniature feature preview cards per release; and (4) a toggleable Admin Moderation bar to update item status, merge duplicates and edit tags—all persisted in localStorage.

- Audience: SaaS founders, product managers, developer-tool teams and indie makers building transparent customer feedback and release portals.
- Goal: Ship a crisp, immediately interactive customer-facing feedback, roadmap and changelog hub with real moderation & voting workflows.
- Tone: Transparent, crisp modern SaaS utility, community-friendly precision.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure Vite with base: './' and build: { sourcemap: false }.
  - Import @fontsource/plus-jakarta-sans (600, 700), @fontsource/inter (400, 500, 600) and @fontsource/jetbrains-mono (400, 500) in src/main.tsx.
  - Store 10 realistic pre-seeded feature requests across Planned/In Progress/Shipped/Under Review, 14 realistic user & founder threaded comments and 4 rich visual changelog releases (led by '[LATEST_VERSION]') in src/content.ts; persist upvotes, comments, new ideas, admin status changes and merged items in localStorage.

## Variables
- [BRAND] — Fictional SaaS product name (default: "Relaystack"). Invented SaaS platform name
- [HUB_SUBTITLE] — Portal subtitle (default: "Vote on upcoming capabilities, inspect our public roadmap and follow shipped releases."). Short header community tagline
- [LATEST_VERSION] — Latest release highlight (default: "v3.4 · Webhook Replay Studio"). Top changelog release pill
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/feedback-roadmap-changelog-hub in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Snow Canvas `#F8FAFC` — Primary clean page surface
- Pure White Card `#FFFFFF` — Feedback rows, roadmap columns, changelog cards and thread drawer
- Charcoal Ink `#0F172A` — Primary headings, vote counts and navigation active text
- Electric Blue `#2563EB` — Primary '+ Submit Idea' CTA, active upvote fill, In Progress badges and active nav tab
- Shipped Emerald `#059669` — Shipped status badges, latest release pill and admin saved toasts
- Planned Amber `#D97706` — Planned status badges and Admin Mode highlight banner
- Slate Hairline `#E2E8F0` — Crisp 1px structural card and row borders

### Typography
- Portal header, section titles and changelog release headlines: Plus Jakarta Sans (OFL), weights 600/700
- Feature request titles, descriptions, comments and roadmap cards: Inter (OFL), weights 400/500/600
- Vote counters, release version tags (v3.4), item IDs and comment counts: JetBrains Mono (OFL), weights 400/500

### Layout & motion
- Spacing: Crisp centered max-w-[1140px] container strictly shared by the sticky top navigation bar AND main workspace (zero overflowing CTAs!). Feedback view uses a balanced 8:4 desktop split (Main Feedback Board on left + concise 'Latest Shipped Visual Highlight' & 'Quick Submit / Top Contributors' visual rail on right so the first screen has strong visual weight and zero trailing voids!). Clean vertical stacking on 390x844 mobile.
- Radius: Crisp modern SaaS curves: 14px on cards and roadmap columns, 10px on tactile upvote tiles and buttons, 999px on status/category pills.
- Motion: Tactile upvote counter bump and blue active highlight toggle (instant under prefers-reduced-motion).
- Motion: Smooth slide-over Feedback Detail & Comment Drawer and live duplicate-match dropdown inside '+ Submit Idea'.
- Imagery: Rich code-drawn SaaS UI visual anchors: bespoke custom SVG editorial portrait avatars for community members & product leads (zero plain initials circles!), plus crisp code-drawn miniature feature preview cards inside the 'Latest Shipped · [LATEST_VERSION]' spotlight widget on the first screen AND on every Changelog entry!

## Pages & Sections
### [BRAND] — Feedback, Roadmap & Changelog (`index.html`)
1. **Aligned Top Navigation Bar & Admin Mode Switch** — 60px solid white bar aligned strictly to max-w-[1140px]: left displays [BRAND] geometric blue mark + 'Feedback Hub'; center has 3 clean primary tabs ('Feedback (10)', 'Roadmap', 'Changelog (4)'); right has a clean 'Admin Mode' toggle pill (revealing an amber inline Admin Moderation Bar when active!) and primary Electric Blue '+ Submit Idea' button.
   Layout: Sticky crisp 1px bottom-bordered header; collapses cleanly with full tab visibility on 390px mobile.
   Motion: Smooth amber admin-bar slide-down when Admin Mode is enabled.
2. **Feedback Board View (With Live Upvotes, Filters, Thread Drawer & Latest Release Preview Rail)** — Compact hero intro strip ('[BRAND] Public Product Portal' + '[HUB_SUBTITLE]' + live search input + category filter pills 'All / API / Workflows / UI & UX / Billing / Integrations' + sort control 'Top Voted / Trending / Newest'). Below: balanced 8:4 desktop split. Left (8 cols): crisp list of 10 realistic feature requests, each with a tactile vertical upvote button (chevron + live tabular count turning electric blue when voted), title, concise summary, status pill ('Planned', 'In Progress', 'Shipped', 'Under Review'), category chip, author custom SVG portrait and comment count—clicking any item opens the slide-over Thread Drawer where users read comments, post a new reply, and (in Admin Mode) change status, edit category or merge into another item! Right (4 cols): two visually rich cards anchoring the first screen cleanly—(1) 'Just Shipped · [LATEST_VERSION]' featuring a crisp code-drawn miniature UI preview card of the Webhook Replay Studio + 'Read Changelog →' link, and (2) 'Roadmap Progress Pulse' showing live counts across Planned / In Progress / Shipped with mini emerald/blue progress bars and 'Reset Demo' button.
   Layout: Balanced 8:4 desktop split with items-start and matching visual density; clean stacked layout on mobile.
   Motion: Tactile upvote pop and slide-over comment thread drawer.
3. **3-Column Public Roadmap View** — Clean 3-column Kanban board ('Planned' in amber header, 'In Progress' in electric blue header, 'Shipped' in emerald header) automatically populated from the live feedback store! Each card supports direct one-click upvoting, opens the comment thread drawer on click, and (when Admin Mode is toggled ON) shows instant quick-move status buttons ('→ In Progress', '→ Shipped') so statuses update live across both Roadmap and Feedback views.
   Layout: 3 equal-width balanced columns on desktop; horizontal tabs or clean vertical stack on mobile.
   Motion: Instant live column transfer in Admin Mode.
4. **Visual Changelog Feed** — Editorial chronological release feed displaying 4 detailed product releases led by '[LATEST_VERSION]', each featuring an emerald version badge, release headline, crisp code-drawn SVG miniature product UI illustration showcasing what shipped (e.g., Webhook Replay Timeline UI, Role-Based Access Matrix, Dark Mode Tokens, Bulk CSV Export), structured 'New / Improved / Fixed' bullet tags and linked shipped feedback items.
   Layout: Clean 2-column timeline rail (version sticky left, rich visual release card right) inside max-w-[920px].
   Motion: Subtle hover border crispness.
5. **Intelligent '+ Submit Idea' Modal With Live Duplicate-Match Hints** — Clean modal form with Title input, Category selector and Description textarea. As the user types into the Title field (e.g., typing 'webhook', 'dark', 'slack', 'SSO', 'export'), a live 'Similar requests already open — upvote instead?' amber/blue callout tray dynamically lists matching existing items with one-click 'Upvote Existing' buttons right inside the modal! Submitting creates a brand-new item at the top of the board immediately.
   Layout: Focused centered dialog with live duplicate-match panel.
   Motion: Smooth reveal of matching items as user types.

## Assets
- icon: Lucide React icons (lucide-react, ISC license) for chevron upvote, message thread, map/roadmap, sparkles changelog, shield admin, search, plus and merge.
- font: Self-hosted via @fontsource/plus-jakarta-sans, @fontsource/inter and @fontsource/jetbrains-mono (all OFL-1.1).

## Don'ts
- Do not render any 'Template by VibeFather' or third-party watermark text inside the header, sidebar, or footer.
- Do not use plain letter initials circles for user/team avatars; draw warm custom SVG editorial portrait busts instead.
- Do not let the top bar exceed the max-w-[1140px] container or leave empty trailing voids under the right column.
- Do not use real SaaS feedback tool brand names (Canny, Linear, Productboard, Featurebase, GitHub); use only [BRAND].
- Do not load CDN fonts or emit source maps; configure Vite with base: './' and sourcemap: false.

---
— Prompt by VibeFather · https://vibefather.ai/t/feedback-roadmap-changelog-hub · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
