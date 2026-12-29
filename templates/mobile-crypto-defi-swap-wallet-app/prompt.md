# Mobile Crypto DeFi Swap Wallet App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build [BRAND], an interactive mobile-first non-custodial multi-chain portfolio and instant token swap wallet app with 100% fictional tokens ([PRIMARY_TOKEN], SOLA, AURA, KOVA, HXD, ORBA) and fictional chains ([NETWORK_SUITE]). On mobile viewports (<= 640px, verified at 390x844), render edge-to-edge as a native mobile app shell with zero horizontal overflow, fixed 4-tab bottom navigation, and slide-up bottom sheets. On desktop viewports (> 640px, verified at 1440x900), present a sleek architectural dark studio showcase: a centered-right frameless matte-slate interactive mobile viewport container (402x812px, zero commercial phone hardware silhouette) paired with a left-side interactive scenario & market-regime control panel so desktop reviewers can jump straight into Portfolio, Swap, Receive QR, Biometric Send, or Privacy Mask states in one click.

- Audience: Fintech founders, Web3 product teams, mobile UI engineers, and consumers evaluating self-custody swap wallet ergonomics.
- Goal: Deliver a tactile, believable mobile wallet experience where every balance, chart scrub, token swap, receive QR code, and hold-to-confirm biometric transfer reacts instantly and persists locally with zero backend.
- Tone: Razor-sharp, disciplined, high-trust obsidian fintech precision — crisp tabular figures, concise micro-copy, zero hype clichés.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts so all bundled assets load cleanly from any static subpath with no source maps.
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx; never reference external font CDNs.
  - Configure tailwind.config.js fontFamily tokens: display ('Space Grotesk', sans-serif), sans ('Inter', sans-serif), and mono ('JetBrains Mono', monospace) with tabular-nums utility for all monetary and token figures.
  - Centralize all fictional brand strings, tokens, chains, synthetic OHLC/sparkline series, liquidity route hops, contact addresses, and initial activity items in src/content.ts so swapping variables rewrites every screen cleanly.
  - Isolate simulated market quotes, localStorage persistence (keyed by brand slug), deterministic SVG QR matrix encoding, and Web Audio micro-sound synthesis inside src/lib/walletEngine.ts and src/lib/sound.ts.

## Variables
- [BRAND] — Wallet brand name (default: "Helix Vault"). Fictional non-custodial wallet name displayed in the studio panel, top header, and vault identity.
- [PRIMARY_TOKEN] — Flagship token ticker (default: "HLX"). 3-4 uppercase letters for the native fictional token featured first in portfolio and default swap pair.
- [VAULT_HANDLE] — Vault human-readable handle (default: "vault.helix"). Short fictional domain handle shown in the account switcher and Receive QR sheet.
- [NETWORK_SUITE] — Supported fictional chains (default: "Helix Mainnet · Sola L2 · Aura Mesh · Kova Orbit"). Four fictional chain names separated by middle dots used across chain filters and route previews.
- [HERO_NOTE] — Desktop stage subtitle (default: "Non-custodial multi-chain routing with instant swap previews and tactile confirmation."). One crisp line displayed in the desktop showcase sidebar above the scenario buttons.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/mobile-crypto-defi-swap-wallet-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/mobile-crypto-defi-swap-wallet-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/mobile-crypto-defi-swap-wallet-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
