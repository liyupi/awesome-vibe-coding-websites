# Interactive API Key Vault Row

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A Pure Studio Stage standalone UI component for [BRAND] centered on a uniform deep terminal charcoal solid canvas (#080B10) with zero permanent headers, navbars, marketing hero copy, sidebars, or footers. Presents ONE precision developer API secret credential card featuring a monospace masked key ([KEY_PREFIX]••••••••••••8f2a), smooth cipher glyph-scramble Reveal/Hide toggle, 1-click Copy button morphing into an animated emerald confirmation pill, interactive permission scope chips ('Read', 'Deploy', 'Webhooks'), and a crisp 2-step 'Rotate Key' inline confirmation flow that generates a fresh cryptographically random token with subtle gesture-gated Web Audio terminal beeps. Audio mute, Controls popover (Environment preset, Reveal duration, Reset token), and a copyable shadcn/Tailwind + React TypeScript Code drawer sit neatly inside ONE collapsed bottom-right floating corner capsule carrying data-vf-stage-chrome on its outer fixed wrapper.

- Audience: Developer tools teams, cloud infrastructure startups, and frontend engineers building high-trust API credential rows and secret management panels in React and Tailwind CSS.
- Goal: Present one razor-sharp terminal API key vault card centered on a pure #080B10 charcoal stage where developers can scramble-reveal the masked key, copy it with an emerald confirm pill, toggle permission scope chips, and safely rotate credentials through a 2-step confirm flow with crisp audio feedback.
- Tone: Precision terminal craft, disciplined dark security minimalism, tactile monospace clarity, and zero visual clutter.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS 4
- Libraries: react (MIT), react-dom (MIT), lucide-react (ISC), tailwindcss (MIT), @tailwindcss/vite (MIT), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', plugins: [react(), tailwindcss()], and build: { sourcemap: false }.
  - Import self-hosted @fontsource/inter (400, 500, 600) and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx; zero external CDN links.
  - Structure into clean modular files: src/content.ts, src/types/vault.ts, src/lib/terminalAudio.ts, src/lib/keyGenerator.ts, src/lib/exportTsx.ts, src/hooks/useScrambleText.ts, src/hooks/useReducedMotion.ts, src/components/ApiKeyVaultRow.tsx, src/components/ScopeChipBar.tsx, src/components/StageCornerChrome.tsx, src/components/ControlsPopover.tsx, src/components/CodeDrawer.tsx, src/App.tsx, src/main.tsx, and src/index.css.
  - CRITICAL: Pin the outer bottom-right floating corner chrome container (holding the Mute toggle, Controls trigger/popover, and Code drawer trigger/slide-over) at fixed bottom-4 right-4 (16px inset) and ALWAYS put the exact HTML attribute data-vf-stage-chrome on that outer fixed wrapper so thumbnails and hover videos cleanly hide corner chrome while keeping it 100% interactive in the live demo.
  - Keep the outer 100dvh studio backdrop strictly pure uniform solid #080B10 with zero viewport-wide radial gradients, scanline overlays, dot-grids touching the edges, or vignette borders.
  - Initialize the default API key in src/content.ts as '[KEY_PREFIX]9k4m2x7p1q8r8f2a' so its masked display reads exactly '[KEY_PREFIX]••••••••••••8f2a' (for default [KEY_PREFIX] = 'vf_live_', rendering literally 'vf_live_••••••••••••8f2a' in crisp tabular JetBrains Mono). Never display any calendar years or absolute calendar dates — use relative telemetry like 'Last used 2m ago · 14,820 req / 24h' and 'Key v1'.
  - Implement smooth cipher glyph-scramble Reveal/Hide in src/hooks/useScrambleText.ts: toggling Reveal scrambles the 12 middle characters across clean monospace glyphs ('0123456789abcdefxkmqp') left-to-right over 360ms before locking onto the revealed secret (and reverse-scrambles back to bullets on Hide), while respecting prefers-reduced-motion with an instant clean switch.
  - Implement 1-click Copy with animated emerald confirm pill: clicking Copy copies the full active token via navigator.clipboard (with safe fallback) and smoothly morphs the Copy button into a glowing emerald confirm pill (#10B981 border/tint, Check icon, 'Copied') for 2.2s, accompanied by a crisp double-pip terminal confirm tone.
  - Render the 3 interactive permission scope chips ('Read', 'Deploy', 'Webhooks') cleanly below the secret well, with Read and Deploy active by default and Webhooks ready to toggle (or all three clearly visible with subtle green LED indicators when active and muted slate outlines when inactive), updating a compact live scope readout ('2 / 3 scopes active') and supporting full keyboard focus and aria-pressed semantics.
  - Implement the crisp 2-step '[ROTATE_CTA]' ('Rotate Key') confirm flow: clicking 'Rotate Key' smoothly reveals an inline amber-accented confirmation strip inside the card footer ('Generate fresh secret? Old token revokes immediately.' with 'Confirm Rotate' and 'Cancel' buttons — zero browser alert/confirm modals!). Clicking 'Confirm Rotate' calls crypto.getRandomValues in src/lib/keyGenerator.ts to mint a genuinely new random 16-char alphanumeric suffix under [KEY_PREFIX], triggers a 420ms glyph-scramble transition onto the new key, increments the key revision counter ('Key v2'), flashes a subtle emerald 'Rotated just now' status pill, and plays a crisp synthesized terminal confirmation beep via Web Audio.
  - Build src/lib/terminalAudio.ts using pure Web Audio API (zero external audio files, strictly gesture-gated on first user interaction): synthesize restrained hardware-terminal micro-acoustics — quiet 880Hz soft click on Reveal/Hide, crisp 1046Hz->1318Hz emerald double-blip on Copy, crisp 720Hz detent tick on Scope chip toggle, amber 520Hz warning tap on Rotate arm, and clean 660Hz->990Hz->1320Hz triad beep on Rotate confirmation.
  - Keep ApiKeyVaultRow.tsx cleanly decoupled from StageCornerChrome so the Code drawer exports a copy-ready standalone shadcn/Tailwind + React TypeScript component snippet.

## Variables
- [BRAND] — Fictional Developer Infrastructure Brand (default: "VaultForge"). Invented developer platform name displayed in the card header eyebrow and exported TSX header.
- [KEY_NAME] — API Credential Display Name (default: "Production Edge Deploy"). Human-readable name of the API secret token row.
- [KEY_PREFIX] — Monospace Token Prefix (default: "vf_live_"). Short snake_case key prefix displayed ahead of the masked bullet characters.
- [ENVIRONMENT_LABEL] — Runtime Environment Tag (default: "LIVE · PRIMARY"). Compact uppercase environment badge beside the status LED (no dates or years).
- [ROTATE_CTA] — Key Rotation Trigger Copy (default: "Rotate Key"). Concise button copy that initiates the 2-step rotation confirmation flow.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/interactive-api-key-vault-row in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/components/interactive-api-key-vault-row?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/interactive-api-key-vault-row · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
