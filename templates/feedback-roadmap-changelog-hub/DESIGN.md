---
name: "Feedback Roadmap Changelog Hub"
colors:
  snow_canvas: "#F8FAFC"
  pure_white_card: "#FFFFFF"
  charcoal_ink: "#0F172A"
  electric_blue: "#2563EB"
  shipped_emerald: "#059669"
  planned_amber: "#D97706"
  slate_hairline: "#E2E8F0"
typography:
  portal_header_section_titles_and_changelog_release_headlines: { family: "Plus Jakarta Sans", weights: [600, 700] }
  feature_request_titles_descriptions_comments_and_roadmap_cards: { family: "Inter", weights: [400, 500, 600] }
  vote_counters_release_version_tags_v3_4_item_ids_and_comment_counts: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "Crisp centered max-w-[1140px] container strictly shared by the sticky top navigation bar AND main workspace (zero overflowing CTAs!). Feedback view uses a balanced 8:4 desktop split (Main Feedback Board on left + concise 'Latest Shipped Visual Highlight' & 'Quick Submit / Top Contributors' visual rail on right so the first screen has strong visual weight and zero trailing voids!). Clean vertical stacking on 390x844 mobile."
radius: "Crisp modern SaaS curves: 14px on cards and roadmap columns, 10px on tactile upvote tiles and buttons, 999px on status/category pills."
---

# Feedback Roadmap Changelog Hub — Design System

Apply this design system to an existing project. It describes the look and feel only; for the full site, use prompt.md.

## Colors
- **Snow Canvas** `#F8FAFC` — Primary clean page surface
- **Pure White Card** `#FFFFFF` — Feedback rows, roadmap columns, changelog cards and thread drawer
- **Charcoal Ink** `#0F172A` — Primary headings, vote counts and navigation active text
- **Electric Blue** `#2563EB` — Primary '+ Submit Idea' CTA, active upvote fill, In Progress badges and active nav tab
- **Shipped Emerald** `#059669` — Shipped status badges, latest release pill and admin saved toasts
- **Planned Amber** `#D97706` — Planned status badges and Admin Mode highlight banner
- **Slate Hairline** `#E2E8F0` — Crisp 1px structural card and row borders

## Typography
- **Portal header, section titles and changelog release headlines** — Plus Jakarta Sans (OFL), weights 600/700. Self-host the font files.
- **Feature request titles, descriptions, comments and roadmap cards** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Vote counters, release version tags (v3.4), item IDs and comment counts** — JetBrains Mono (OFL), weights 400/500. Self-host the font files.

## Spacing & shape
- Spacing: Crisp centered max-w-[1140px] container strictly shared by the sticky top navigation bar AND main workspace (zero overflowing CTAs!). Feedback view uses a balanced 8:4 desktop split (Main Feedback Board on left + concise 'Latest Shipped Visual Highlight' & 'Quick Submit / Top Contributors' visual rail on right so the first screen has strong visual weight and zero trailing voids!). Clean vertical stacking on 390x844 mobile.
- Radius: Crisp modern SaaS curves: 14px on cards and roadmap columns, 10px on tactile upvote tiles and buttons, 999px on status/category pills.

## Motion
- Tactile upvote counter bump and blue active highlight toggle (instant under prefers-reduced-motion).
- Smooth slide-over Feedback Detail & Comment Drawer and live duplicate-match dropdown inside '+ Submit Idea'.

## Imagery
Rich code-drawn SaaS UI visual anchors: bespoke custom SVG editorial portrait avatars for community members & product leads (zero plain initials circles!), plus crisp code-drawn miniature feature preview cards inside the 'Latest Shipped · [LATEST_VERSION]' spotlight widget on the first screen AND on every Changelog entry!

## Tone
Transparent, crisp modern SaaS utility, community-friendly precision.

---
— Prompt by VibeFather · https://vibefather.ai/t/feedback-roadmap-changelog-hub · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
