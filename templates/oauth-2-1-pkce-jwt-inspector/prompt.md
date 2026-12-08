# OAuth 2.1 PKCE & JWT Inspector

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A crisp daylight Swiss OAuth 2.1 PKCE & JWT security workbench ([BRAND], '[PRIVACY_BADGE]', sample issuer '[ISSUER_SAMPLE]', client '[CLIENT_SAMPLE]'). Uses genuine browser `crypto.subtle` Web Crypto API to sign and verify HS256 JWT tokens, audit claim vulnerabilities in real time, simulate live SHA-256 PKCE authorization handshakes on an interactive SVG sequence diagram, and export clean verification code.

- Audience: Full-stack engineers, API security architects, backend leads, and DevSecOps teams inspecting tokens and OAuth 2.1 flows.
- Goal: Give developers a trustworthy, zero-upload daylight workbench that actually runs real Web Crypto HMAC-SHA256 & SHA-256 PKCE math while illuminating common token security pitfalls.
- Tone: Swiss institutional cryptography clarity — crisp white panels, color-coded token segments, unambiguous emerald/crimson verification verdicts, and zero dark-neon tropes.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Always set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
  - Import @fontsource/inter (400, 500, 600, 700) and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Implement genuine Web Crypto helpers (`src/lib/webCryptoAuth.ts`): Base64URL encode/decode, real `crypto.subtle.sign`/`verify` with `HMAC` + `SHA-256` so editing a single character of the JWT payload or secret flips Verified Emerald -> Invalid Signature Crimson immediately, and real `crypto.getRandomValues` + `crypto.subtle.digest('SHA-256')` for OAuth 2.1 PKCE `code_verifier` -> `code_challenge` generation.
  - Generate dynamic session-relative `iat` / `exp` timestamps (e.g., `Math.floor(Date.now()/1000) + 900`) and display relative labels (`Valid · expires in 15m`, `Expired 12m ago`) without printing hardcoded calendar years.

## Variables
- [BRAND] — JWT & OAuth debugger brand (default: "TokenLens"). Invented Swiss security workbench
- [BRAND_SLUG] — Lowercase domain handle (default: "tokenlens"). Used in sample snippet comments
- [PRIVACY_BADGE] — Local execution guarantee pill (default: "Browser-Local crypto.subtle · Zero Server Upload"). Top security trust badge
- [ISSUER_SAMPLE] — Sample OAuth issuer URL (default: "https://id.northstar-api.dev"). Used in preloaded JWT iss claim
- [CLIENT_SAMPLE] — Sample OAuth client_id (default: "web_dashboard_pkce_01"). Used in PKCE flow simulator
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/oauth-2-1-pkce-jwt-inspector in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/oauth-2-1-pkce-jwt-inspector?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/oauth-2-1-pkce-jwt-inspector · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
