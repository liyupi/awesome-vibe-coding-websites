# Applied Cryptographer Research CV

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A dual-mode interactive applied cryptography researcher dossier and print-ready single-column ATS/academic CV ([CANDIDATE_NAME], '[ROLE_TITLE]', '[LOCATION]', specialty '[SPECIALTY]'). Features an interactive proof-system benchmark matrix, filterable publications ledger with BibTeX copy, audited open-source crates, and spotless `@media print` PDF export.

- Audience: Cryptography research labs, protocol security teams, academic search committees, and deep-tech R&D founders.
- Goal: Showcase rigorous theoretical cryptography publications alongside audited constant-time systems engineering in both an interactive dossier and an unbreakable ATS print CV.
- Tone: Mathematical research monograph — serene ivory paper, deep academic indigo authority, crisp serif headings, clean asymptotic complexity tags, and zero visual noise.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/source-serif-4 (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Always set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
  - Import @fontsource/source-serif-4 (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx.
  - Build a crisp top mode switch between `Interactive Dossier` (interactive Proof-System Benchmark comparator + filterable Publications Ledger with one-click Copy BibTeX drawer) and `ATS Print View` (single-column linear academic/ATS CV) paired with spotless `@media print` CSS hiding interactive UI bars.
  - Include genuine `Copy Plain-Text ATS` and `Copy PGP Fingerprint` buttons with visual confirmation toasts.

## Variables
- [CANDIDATE_NAME] — Fictional cryptographer full name (default: "Dr. Henrik Lindstrom"). Invented cryptography researcher persona
- [ROLE_TITLE] — Headline research title (default: "Principal Applied Cryptographer & Protocol Architect"). Displayed beneath candidate name
- [LOCATION] — City and remote flexibility (default: "Stockholm · Remote / Europe"). Geographic header note
- [EMAIL] — Fictional professional email (default: "henrik.lindstrom@cryptocv.example"). Used for one-click Copy Email
- [SPECIALTY] — Core cryptographic research areas (default: "Succinct Zero-Knowledge Proofs, Threshold MPC & Post-Quantum Lattices"). Highlighted in research statement
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/applied-cryptographer-research-cv in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/applied-cryptographer-research-cv?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/applied-cryptographer-research-cv · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
