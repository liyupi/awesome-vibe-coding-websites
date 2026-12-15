# B2B Interactive Proposal Deal Room

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build a museum-grade, ultra-high-converting B2B Interactive Sales Proposal & Client Deal Room Studio for [SENDER_BRAND] prepared for '[CLIENT_NAME]' ('[PROPOSAL_TITLE]', [CURRENCY]). Styled like a quiet luxury consulting dossier in warm ivory paper (`#FAF8F4`), deep forest slate (`#142421`), antique brass (`#A67C52`), and crisp hairline dividers, it seamlessly switches between **Client Deal Room View** (default opening view so visitors immediately experience the breathtaking interactive buyer dossier!) and **Author Studio Mode** (where agencies customize client name, scope line items, pricing tiers, add-ons, ROI assumptions, action-plan milestones, and brand accent color in real time!). Inside the Deal Room: (1) Executive Cover & Live Investment Sticky Rail (showing selected package, active add-ons, live Contract Total, Est. Delivery Weeks, Payback Months, and primary 'Review & Sign Proposal' CTA), (2) Interactive Scope & Pricing Builder (3 selectable engagement tiers + 6 toggleable optional deliverables with quantity/sprint multipliers that immediately update the payment milestone split e.g. 40% Kickoff / 35% Milestone / 25% Launch), (3) Live Executive ROI & Payback Simulator (interactive sliders for Team Size, Hours Saved/Week, Hourly Cost, and Adoption Rate rendering an instant SVG Cumulative Net Value & Break-Even Month curve), (4) Collaborative Mutual Action Plan (interactive phase timeline with owner badges Seller/Buyer, clickable task status checks, and live readiness progress), (5) Stakeholder Q&A Discussion Thread (add live client/seller notes pinned to proposal sections), and (6) Interactive E-Signature Acceptance Modal (HTML5 Canvas smooth draw-to-sign pad OR typed calligraphic signature, signer name/title, legal acceptance checkbox, generating a deterministic SHA-like approval certificate ID and locking the proposal into a crisp 'Accepted & Countersigned' state!). Preloaded with 4 full B2B engagement templates, 50-step Undo/Redo, and true offline exports (`@media print` clean Executive Proposal PDF, JSON deal-room save/load, and CSV Scope & Payment Schedule).

- Audience: Design & engineering agencies, B2B SaaS account executives, fractional executives, management consultants, and high-ticket freelancers.
- Goal: Deliver the ultimate high-conversion interactive client proposal experience that makes visitors immediately want to adopt it for closing enterprise deals.
- Tone: Quiet luxury editorial dossier: executive clarity, trustworthy numeric precision, warm tactile paper craft, zero loud sales clichés.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false }.
  - Bundle pure-Latin @fontsource/cormorant-garamond (500, 600, 700), @fontsource/plus-jakarta-sans (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) locally in src/main.tsx.
  - Architect 14+ modular TypeScript files across src/engine/ (proposalMath.ts computing live contract value, add-ons, multi-phase payment schedule, duration weeks, and 18-month cumulative ROI & break-even payback month, auditHash.ts generating deterministic acceptance certificate fingerprints), src/presets/ (deals.ts with 4 rich commercial engagements using relative schedule labels Week 1–Week 12 and zero calendar years!), src/store/ (dealStore.ts with 50-step undo/redo & localStorage), src/components/ (TopBar.tsx, ClientDealRoom.tsx, ScopeConfigurator.tsx, RoiSimulator.tsx, MutualActionPlan.tsx, AuthorSidebar.tsx, SignatureModal.tsx, CommentsDrawer.tsx), and src/exporters/ (exportProposal.ts).
  - Open directly onto the stunning Executive Client Deal Room (with a clean 'Author Edit' toggle pill in the top bar that smoothly slides open the live Proposal Builder panel on the left, letting users edit every section, add/remove deliverables, or switch across the 4 B2B templates!).
  - In SignatureModal.tsx, build a genuinely smooth pointer-event HTML5 Canvas signature drawing pad (with Clear and Undo stroke) plus a Typed Calligraphic Signature mode, outputting the actual rendered signature image onto the Accepted Proposal Summary and printable PDF.
  - In RoiSimulator.tsx, render an interactive crisp SVG 18-month Cumulative Value vs Investment breakeven chart that animates smoothly as the buyer adjusts Team Size, Hours Saved, or toggles Scope Tiers.
  - Implement true offline exports: clean multi-section `@media print` Executive Proposal PDF (hiding interactive UI chrome and printing cover, selected scope, payment schedule, ROI summary, action plan, and signature certificate!), CSV Scope Schedule, and JSON deal-room save/load.
  - Verify thoroughly in Playwright at 1440x900, 1920x1080, 390x844 mobile, and prefers-reduced-motion across Client View, Author Mode edits, scope toggles, ROI sliders, action-plan checkmarks, E-Signature acceptance flow, and exports with zero console errors.

## Variables
- [SENDER_BRAND] — Your agency or SaaS brand (default: "Kestrel Advisory"). Selling organization name
- [CLIENT_NAME] — Client organization name (default: "Meridian Logistics Group"). Recipient enterprise client name
- [PROPOSAL_TITLE] — Engagement headline (default: "Enterprise AI Workflow Rollout"). Main proposal title
- [CURRENCY] — Contract currency (default: "USD"). Currency code for scope & ROI modeling
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/b2b-interactive-proposal-deal-room in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/b2b-interactive-proposal-deal-room?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/b2b-interactive-proposal-deal-room · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
