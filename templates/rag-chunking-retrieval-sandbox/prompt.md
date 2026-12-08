# RAG Chunking & Retrieval Sandbox

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A daylight Swiss RAG document chunking & vector retrieval engineering sandbox ([BRAND], preloaded corpus '[DOC_CORPUS]', query '[DEFAULT_QUERY]', '[EMBED_SPEC]'). Splits editable docs live across Fixed/Sentence/Markdown strategies, highlights exact chunk & overlap spans inline, ranks real client-side cosine + lexical hybrid Top-K matches against any query, and visualizes query-to-chunk similarity on a 2D semantic scatter SVG.

- Audience: AI engineers, LLM application developers, search relevance engineers, and technical founders tuning RAG accuracy.
- Goal: Let developers visually inspect why naive fixed-window chunking slices key sentences in half and immediately see how sentence/markdown splitting + overlap improves Top-K retrieval relevance.
- Tone: Daylight Swiss AI engineering clarity — crisp alabaster canvas, surgical color-coded inline token bands, transparent similarity scoring, and zero dark AI hype.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Always set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
  - Import @fontsource/inter (400, 500, 600, 700) and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Implement genuine deterministic client-side chunking and vector-retrieval math (`src/lib/ragEngine.ts`): real Fixed Token Window, Sentence-Boundary Aware, and Markdown Heading Recursive splitters tracking exact character ranges & overlap indices, plus live TF-IDF/n-gram cosine similarity + BM25 hybrid scoring and 2D PCA/similarity projection coordinates.
  - Include 3 rich editable sample corpora (`Distributed Systems Architecture`, `Clinical Trial Protocol`, `B2B SaaS Billing Policy`), real JSON chunk-pipeline config copy/download, and localStorage saved experiment snapshots.

## Variables
- [BRAND] — RAG sandbox app name (default: "ChunkLab"). Invented Swiss AI engineering tool
- [BRAND_SLUG] — Lowercase domain handle (default: "chunklab"). Used in exported JSON pipeline filename
- [DOC_CORPUS] — Preloaded sample document title (default: "Zero-Downtime Storage Engine Spec"). Initial editable sample corpus
- [DEFAULT_QUERY] — Initial live test retrieval query (default: "What triggers write-ahead log compaction?"). Pre-populated query input
- [EMBED_SPEC] — Retrieval scoring badge (default: "Hybrid Dense Cosine + BM25 · Live Client Eval"). Header engine badge
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/rag-chunking-retrieval-sandbox in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/rag-chunking-retrieval-sandbox?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/rag-chunking-retrieval-sandbox · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
