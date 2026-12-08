# Group Expense Split Bill App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A crisp zero-bezel mobile-first Group Trip & Bill Split PWA featuring a multi-trip switcher, Equal / Exact / Percentage expense composer, real greedy Minimum-Transaction Debt Simplification engine ('Who Pays Whom'), one-tap Settle Up recording, SVG Category Spend Insights, and full localStorage persistence.

- Audience: Travel groups, roommates, dinner hosts, and mobile-first fintech developers wanting a fast, honest bill-splitting experience with crystal-clear balance math.
- Goal: Eliminate awkward group money math with instant expense entry, exact penny-balanced splits, and minimum-transfer settlement clarity.
- Tone: Friendly, airy, crisp, and mathematically reassuring—clean warm-white cards, emerald owed-to-you highlights, and zero cluttered ad banners.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist`. No backend, no server code, no external APIs.
- Setup:
  - npm install

## Variables
- [BRAND] — App name (default: "Evenly"). Invented group bill-splitting mobile PWA name
- [DEFAULT_TRIP] — Initial active group trip (default: "Kyoto Autumn Trip · 4 Friends"). Default shared trip ledger loaded on open
- [CURRENCY_SYMBOL] — Currency symbol (default: "$"). Currency symbol displayed across expenses and balances
- [CURRENT_USER] — Local user first name (default: "Maya"). Highlighted 'You' participant inside the group
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/group-expense-split-bill-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- mist-canvas `#F6F7F9` — Clean daylight mobile PWA canvas
- card-pure `#FFFFFF` — Expense cards, settlement transfers & bottom tab dock
- ink-slate `#0F172A` — Primary amounts, trip headers & participant names
- muted-slate `#64748B` — Relative dates, payer labels & split details
- owed-emerald `#059669` — Positive net balances ('Owed to you') & Settled pills
- owe-coral `#E11D48` — Negative net balances ('You owe')
- brand-teal `#0F766E` — Primary '+ Add Expense' action & active bottom tab

### Typography
- Navigation, expense titles, group cards & sheets: Plus Jakarta Sans (OFL), weights 400/500/600/700
- Exact currency amounts ($48.50), percentages & net totals: JetBrains Mono (OFL), weights 400/500/600

### Layout & motion
- Spacing: Zero-bezel mobile-first PWA filling 390x844 edge-to-edge and centered cleanly at max-w-[440px] on 1440x900 desktop (NO fake iPhone border/notch), with comfortable 64px bottom navigation and >= 44px touch targets.
- Radius: 14px smooth mobile cards, full pill category chips and floating add button.
- Motion: Snappy slide-up sheet for '+ Add Expense' and 'Settle Up' confirmation
- Motion: Smooth net-balance recalculation and celebratory settled check state
- Imagery: Pure crisp fintech UI: color-coded member initials avatars, inline SVG Category Spend Donut Ring, and horizontal Per-Person Paid vs Fair-Share bar chart. Zero external photos.

## Pages & Sections
### Evenly — Group Expense & Bill Split PWA (`index.html`)
1. **Zero-Bezel App Shell, Group Trip Switcher & Bottom Nav** — Clean top header with [BRAND], interactive Group Switcher pill ([DEFAULT_TRIP], 'Tahoe Ski Cabin · 5 Friends', '+ New Group' modal), and Reset Demo action. Fixed bottom 4-tab bar: `Expenses`, `Balances` (with pending transfer count), `+ Add`, and `Insights`.
   Layout: Edge-to-edge mobile layout on 390x844 and centered max-w-[440px] shell on desktop (zero fake phone bezel).
2. **Expenses Tab — Group Summary Banner & Chronological Feed** — Compact top summary card showing Total Group Spend ([CURRENCY_SYMBOL]), Your Share, and Your Net Position (e.g. 'You are owed $64.25' in emerald or 'You owe $22.00' in coral) + Category Filter chips (All, Dining, Lodging, Transit, Groceries, Tickets). Below, itemized expense rows showing category icon, description, payer ('Paid by Kenji'), split summary ('Split equally · 4 ways'), relative stamp ('Day 3 · 2h ago' — zero calendar years), amount, and tap-to-inspect/delete detail sheet.
   Layout: Clean mobile feed with sticky filter strip and tactile tap cards.
3. **Balances Tab — Deterministic Minimum-Transfer Debt Simplification** — Two crisp sections: (1) Member Net Balance strip listing every friend's exact net +/- position; (2) Simplified Settlement Plan generated live by a greedy creditor-debtor matching algorithm minimizing total transfers (e.g. 'Devon -> Maya · $42.50', 'Sora -> Kenji · $21.75') with working 'Mark Settled' button recording a settlement payment and zeroing the transfer live, plus 'Copy Settlement Summary' plain-text share button.
   Layout: Clean stacked mobile settlement cards with high-contrast action buttons.
4. **+ Add Expense Sheet & Insights Tab** — Working Add Expense view/modal with Description, Amount, Payer selector, Category chip, Participant checkboxes, and 3 split tabs: `Equal` (auto-divides cents fairly), `Exact` (live remaining-to-allocate counter), and `Percent` (validates sum = 100%). Insights Tab renders a custom SVG Donut Chart of spend by category alongside a Per-Person Total Paid vs Fair Share horizontal bar chart—all persisted cleanly in localStorage.
   Layout: Thumb-friendly mobile composer form and clean visual spend breakdown cards.

## Assets
- font: Self-host @fontsource/plus-jakarta-sans and @fontsource/jetbrains-mono via npm imports in src/main.tsx
- icon: Use lucide-react icons for Receipt, Scale, Plus, PieChart, Utensils, Home, Train, ShoppingBag, Ticket, Check, Copy, and Trash2

## Don'ts
- Do not draw a fake iPhone bezel, notch, or status bar mockup—build a true zero-bezel mobile-first PWA.
- Do not reference real bill-splitting or payment brands (no Splitwise, Tricount, Venmo, Cash App, PayPal, Zelle, Revolut).
- Do not display specific calendar years in trip labels or expense timestamps (use 'Day 3 · 2h ago', 'Yesterday').
- Do not allow floating-point drift in balance calculations—work in integer cents internally and format cleanly to 2 decimal places.
- Do not leave Exact or Percentage split validation unguarded—clearly show remaining cents/% before saving.

---
— Prompt by VibeFather · https://vibefather.ai/t/group-expense-split-bill-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
