# TLS Handshake Certificate Inspector

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A daylight Swiss interactive TLS 1.3 handshake step-through and X.509 certificate chain inspector ([BRAND], default host '[DEFAULT_HOST]', cipher '[DEFAULT_CIPHER]'). Simulates 1-RTT vs 2-RTT handshake flights, clickable 3-tier X.509 trust chain verification, SAN/OCSP/mTLS diagnostics, and copyable OpenSSL CLI commands.

- Audience: Site reliability engineers, backend developers, security architects, and DevOps leads debugging HTTPS certificates and mutual TLS.
- Goal: Demystify TLS 1.3 handshakes and X.509 certificate chain failures through an unmistakably clear, interactive visual debugger.
- Tone: Daylight Swiss security audit monograph — warm paper stone, crisp 1px graphite rules, emerald verified trust badges, amber legacy warnings, and vermilion chain-break alerts.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Always set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
  - Import @fontsource/plus-jakarta-sans (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Build a deterministic TLS 1.3 / 1.2 handshake & X.509 validation engine (`src/lib/tlsEngine.ts`) modeling 5 realistic scenarios (TLS 1.3 A+, Legacy TLS 1.2, SAN Hostname Mismatch, Broken Intermediate Chain, Mutual TLS mTLS) with interactive step-by-step playback (`Step Back / Play / Next`), clickable flight packet hex/field breakdowns, interactive 3-tier X.509 node inspection, and dynamic `openssl s_client` command generation.
  - Keep all certificate validity labels strictly relative (`Valid · 84 days remaining` or `Expired · 14 days ago`) — never render calendar years.

## Variables
- [BRAND] — TLS diagnostic console name (default: "CipherTrace"). Invented security engineering workbench
- [DEFAULT_HOST] — Default inspected hostname (default: "api.veridianmesh.dev"). Fictional TLS server hostname
- [DEFAULT_CIPHER] — Default negotiated cipher suite (default: "TLS_AES_256_GCM_SHA384"). Shown in negotiated session badge
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/tls-handshake-certificate-inspector in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/tls-handshake-certificate-inspector?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/tls-handshake-certificate-inspector · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
