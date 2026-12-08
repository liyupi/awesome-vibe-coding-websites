---
name: "DNS Propagation Record Inspector"
colors:
  swiss_paper_stone: "#F6F5F1"
  card_white: "#FFFFFF"
  graphite_ink: "#12151A"
  propagated_emerald: "#0F766E"
  stale_cache_amber: "#B45309"
  lint_error_vermilion: "#C83E2B"
typography:
  console_title_panel_headings_pop_region_titles: { family: "Plus Jakarta Sans", weights: [500, 600, 700] }
  diagnostic_guidance_scenario_descriptions_form_labels: { family: "Inter", weights: [400, 500, 600] }
  ipv4_ipv6_values_ttl_seconds_dig_flags_spf_dmarc_strings_bind_output: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Structured Swiss 12-column daylight workbench cleanly proportioned at 1440x900 desktop; clean vertical cards at 390x844 mobile."
radius: "Sharp architectural 4px–6px engineering panels with 1px `#E2E0D8` hairlines."
---

# DNS Propagation Record Inspector — Design System

Apply this design system to an existing project. It describes the look and feel only; for the full site, use prompt.md.

## Colors
- **Swiss Paper Stone** `#F6F5F1` — Clean daylight diagnostic canvas
- **Card White** `#FFFFFF` — Record tables, trace waterfall, and 12-PoP propagation cards
- **Graphite Ink** `#12151A` — Headings, IPv4/IPv6 addresses, and crisp Swiss rules
- **Propagated Emerald** `#0F766E` — Healthy DNSSEC/SPF pass badges and converged edge PoPs
- **Stale Cache Amber** `#B45309` — Active TTL drain warnings and multi-lookup SPF cautions
- **Lint Error Vermilion** `#C83E2B` — Apex CNAME conflicts, missing DMARC policies, and NXDOMAIN faults

## Typography
- **Console title, panel headings & PoP region titles** — Plus Jakarta Sans (OFL), weights 500/600/700. Self-host the font files.
- **Diagnostic guidance, scenario descriptions & form labels** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **IPv4/IPv6 values, TTL seconds, `dig` flags, SPF/DMARC strings & BIND output** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Spacing & shape
- Spacing: Structured Swiss 12-column daylight workbench cleanly proportioned at 1440x900 desktop; clean vertical cards at 390x844 mobile.
- Radius: Sharp architectural 4px–6px engineering panels with 1px `#E2E0D8` hairlines.

## Motion
- Animated step-by-step recursive query pulse across Root -> TLD -> Authoritative hops when clicking Trace Lookup
- Smooth real-time TTL cutover scrubber showing regional PoPs flipping from Old IP (amber) to New IP (emerald)

## Imagery
100% crisp SVG recursive trace diagrams, tabular zone-file matrices, and regional status grids (zero external images).

## Tone
Daylight Swiss network-engineering ledger — crisp paper stone canvas, razor-thin 1px borders, emerald propagated badges, amber stale-TTL alerts, and vermilion lint diagnostics.

---
— Prompt by VibeFather · https://vibefather.ai/t/dns-propagation-record-inspector · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
