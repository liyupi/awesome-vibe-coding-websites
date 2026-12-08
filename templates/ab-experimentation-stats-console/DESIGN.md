---
name: "AB Experimentation Stats Console"
colors:
  alabaster_paper: "#F8F7F4"
  pure_white_card: "#FFFFFF"
  deep_indigo: "#1E1B4B"
  stat_sig_emerald: "#059669"
  guardrail_crimson: "#DC2626"
  caution_amber: "#D97706"
  grid_hairline: "#E5E7EB"
typography:
  experiment_headlines_statistical_kpi_totals: { family: "Space Grotesk", weights: [500, 600, 700] }
  hypothesis_descriptions_guardrail_labels_controls: { family: "Inter", weights: [400, 500, 600, 700] }
  p_values_z_scores_credible_intervals_sample_sizes: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Crisp full-width analytics console at 1440x900 desktop (Left 260px Experiment Ledger Rail + Main Analytical Stage with KPI Strip, Bayesian Posterior SVG + Sample-Size Calculator, Variant Breakdown Table, and Guardrail Safety Matrix); cleanly responsive at 390x844 mobile."
radius: "Crisp Swiss 8px analytical panels, 4px verdict pills, and fine 1px grid rules."
---

# AB Experimentation Stats Console — Design System

Apply this design system to an existing project. It describes the look and feel only; for the full site, use prompt.md.

## Colors
- **Alabaster Paper** `#F8F7F4` — Primary daylight Swiss experimentation workspace background
- **Pure White Card** `#FFFFFF` — Elevated posterior curve, calculator, and guardrail cards
- **Deep Indigo** `#1E1B4B` — Primary analytical authority anchor, active experiment ring, and primary button
- **Stat-Sig Emerald** `#059669` — Winning treatment distribution curve, ship-ready badges, and positive lifts
- **Guardrail Crimson** `#DC2626` — Regressed guardrail metric alerts, SRM warnings, and negative tail shading
- **Caution Amber** `#D97706` — Inconclusive / underpowered experiment badges
- **Grid Hairline** `#E5E7EB` — Crisp 1px Swiss statistical gridlines

## Typography
- **Experiment headlines & statistical KPI totals** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Hypothesis descriptions, guardrail labels & controls** — Inter (OFL), weights 400/500/600/700. Self-host the font files.
- **p-values, z-scores, credible intervals, sample sizes** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Spacing & shape
- Spacing: Crisp full-width analytics console at 1440x900 desktop (Left 260px Experiment Ledger Rail + Main Analytical Stage with KPI Strip, Bayesian Posterior SVG + Sample-Size Calculator, Variant Breakdown Table, and Guardrail Safety Matrix); cleanly responsive at 390x844 mobile.
- Radius: Crisp Swiss 8px analytical panels, 4px verdict pills, and fine 1px grid rules.

## Motion
- Smooth 220ms SVG posterior bell-curve redraw when switching experiments or toggling Bayesian vs Frequentist view (instant under prefers-reduced-motion)
- Instant sample-size recalculation as sliders move

## Imagery
Pure mathematical SVG data visualization: smooth shaded Bayesian uplift posterior density curves with vertical zero-line & 95% CI whisker bars, daily cumulative conversion line chart, and guardrail delta meters.

## Tone
Swiss statistical journal meets modern product observability — ultra-clean alabaster surfaces, deep indigo authority, tabular precision.

---
— Prompt by VibeFather · https://vibefather.ai/t/ab-experimentation-stats-console · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
