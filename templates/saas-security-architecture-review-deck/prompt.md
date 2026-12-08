# SaaS Security Architecture Review Deck

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Dark technical-blueprint 12-slide 16:9 enterprise security review deck for [BRAND], a fictional cloud data platform briefing enterprise CISOs and security procurement teams on [PLATFORM_FOCUS]. Styled in obsidian slate (#0D1117), elevated blueprint carbon (#151B23), zero-trust teal (#14B8A6), and compliance amber (#D97706) with Space Grotesk + DM Sans + JetBrains Mono technical clarity. Flows cleanly across 12 scannable 16:9 slides: (01) Technical Blueprint Title Slide with subtle isometric schematic SVG; (02) Trust Posture at a Glance (99.99% Uptime SLA, Zero-Knowledge KMS, < 15m P1 Response, Continuous Pen-Test); (03) Defense-in-Depth Security Layers (5 concentric architectural rings SVG); (04) Signature Interactive Slide — Clickable Zero-Trust Data-Flow & Multi-Region Residency Explorer (toggle US-East / EU-Frankfurt / APAC-Tokyo residency pill and click 5 interconnected SVG topology nodes — Edge WAF & mTLS, Identity Broker & SAML, Isolated Tenant Compute, Customer-Managed KMS Vault, Immutable Audit Ledger — to inspect live cipher spec TLS 1.3 / AES-256-GCM, blast-radius boundary, and control IDs); (05) Single-Tenant vs Hard-Isolated Multi-Tenant Architecture; (06) Envelope Encryption & BYOK Key Rotation Flow SVG; (07) Enterprise Identity — SSO, SCIM Provisioning & Fine-Grained RBAC Matrix; (08) Secure SDLC, SAST/DAST & Supply-Chain Attestation Pipeline; (09) Incident Response SLA & Breach Notification Timeline (T+0m Detection → T+15m Triage → T+60m Advisory → Postmortem); (10) Independent Assurance & Compliance Control Map (SOC 2 Type II, ISO 27001, HIPAA BAA, GDPR DPA status badges — zero calendar years); (11) Enterprise Deployment Options (Dedicated VPC, PrivateLink, Air-Gapped Agent); (12) Security Review Packet & CISO Desk ([SECURITY_EMAIL]) with Print-to-PDF button. Complete presenter ergonomics: Arrow/Space/Home/End keys, swipe, bottom progress bar, G overview grid, N speaker notes + live timer, F fullscreen, and high-contrast @media print 16:9 landscape PDF export.

- Audience: Enterprise SaaS CTOs, solutions architects, sales engineers, and security leaders presenting to CISO review boards.
- Goal: Shorten enterprise security procurement cycles with an authoritative, visually compelling interactive architecture deck that lets CISOs click directly into zero-trust controls.
- Tone: Rigorous, technical, transparent, architectural — precision engineering schematic meets CISO-grade trust.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/dm-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts.
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/dm-sans (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx.
  - Centralize all 12 slides, interactive topology node specs, regional residency rules, and presenter speaker notes in src/content.ts.
  - Include a dedicated @media print stylesheet rendering all 12 16:9 slides cleanly one per landscape page with crisp print readability and chrome hidden.

## Variables
- [BRAND] — SaaS platform name (default: "Bastion Grid"). Fictional enterprise B2B SaaS platform name
- [PLATFORM_FOCUS] — Platform security domain (default: "Zero-Trust Cloud Data Fabric"). Concise 4-6 word architecture descriptor
- [UPTIME_SLA] — Published availability SLA (default: "99.99% Multi-AZ SLA"). Headline enterprise SLA target
- [ENCRYPTION_STD] — Encryption headline (default: "AES-256-GCM · TLS 1.3 · BYOK"). Concise encryption summary line
- [SECURITY_EMAIL] — Security trust desk email (default: "trust@bastiongrid.example"). Fictional security team contact email
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/saas-security-architecture-review-deck in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/saas-security-architecture-review-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/saas-security-architecture-review-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
