# Data Scientist ML Engineer Resume

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A razor-sharp Swiss-grid dual-mode Data Scientist & ML Engineer resume featuring instant switching between Interactive Portfolio Mode (skill/domain filter, inline SVG model evaluation & latency benchmarks, expandable system notes, copyable BibTeX) and ATS-Safe Print Mode (strict @media print PDF layout), plus Copy Markdown Resume and Copy Email actions.

- Audience: Hiring managers, engineering VPs, AI research leads, and ML/data science candidates who need a standout technical resume that still prints into a spotless 1-to-2 page ATS PDF.
- Goal: Communicate real production ML impact, statistical rigor, and systems depth immediately while delivering effortless recruiter usability.
- Tone: Analytical, concise, evidence-driven, and calm—Swiss editorial typography with monospace benchmarks and zero buzzword fluff.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist`. No backend, no server code, no external APIs.
- Setup:
  - npm install

## Variables
- [CANDIDATE_NAME] — Candidate full name (default: "Dr. Priya Nair"). Invented ML Engineer or Data Scientist name
- [HEADLINE] — Role & focus headline (default: "Staff Machine Learning Engineer · Inference Systems & Ranking"). One-line specialization statement
- [LOCATION] — Location & work mode (default: "Seattle, WA · Open to Remote"). City and availability
- [EMAIL] — Contact email (default: "priya@nair-systems.dev"). Fictional direct email
- [PRIMARY_SPECIALTY] — Core ML track (default: "LLM Inference & Neural Ranking"). Primary highlighted engineering track
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/data-scientist-ml-engineer-resume in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- sheet-canvas `#F7F8FA` — Subtle neutral page backdrop around the crisp resume sheet
- paper-white `#FFFFFF` — Elevated crisp A4/Letter editorial CV sheet
- obsidian-text `#0F172A` — Primary headings, metrics, and ATS print ink
- slate-body `#475569` — Body descriptions and methodology notes
- research-cobalt `#1D4ED8` — Active domain filter pills, links & primary benchmark bars
- metric-emerald `#047857` — Positive eval lift & latency reduction delta badges

### Typography
- Candidate name & section headings: Space Grotesk (OFL), weights 600/700
- Experience bullets & research prose: Inter (OFL), weights 400/500/600
- Latency ms, NDCG deltas, stack tags & BibTeX: JetBrains Mono (OFL), weights 400/500/600

### Layout & motion
- Spacing: Crisp Swiss editorial rhythm inside a max-w-4xl centered sheet on desktop, generous 1px hairline section dividers (#E2E8F0), print-safe margins via @media print hiding all interactive toolbars.
- Radius: 4px-6px refined technical corners on pills, cards, and benchmark bars.
- Motion: Smooth filter highlighting and expandable system-architecture detail drawers in Interactive Mode
- Motion: Zero animation distractions in ATS-Safe Print Mode
- Imagery: Crisp inline SVG visual benchmarks: Before/After p99 Inference Latency bar comparison, Precision-Recall / Eval Lift mini-sparklines, and a clean geometric monogram avatar in the interactive header. Zero external photos.

## Pages & Sections
### Dr. Priya Nair — Data Scientist & ML Engineer Resume (`index.html`)
1. **Sticky Dual-Mode Control Bar (Hidden in Print)** — Segmented toggle switching cleanly between 'Interactive Portfolio Mode' and 'ATS-Safe Print Mode', quick actions ('Copy Email', 'Copy Markdown CV', 'Print / Save PDF'), and a Domain Filter pill strip (All, LLM Inference, Ranking & RecSys, Computer Vision, MLOps) active in Interactive Mode.
   Layout: Compact 56px sticky top bar hidden automatically under @media print.
2. **Candidate Dossier Header & Quantified Impact Strip** — [CANDIDATE_NAME], [HEADLINE], [LOCATION], clickable [EMAIL], portfolio/code handles (`nair-systems.dev`, `code.forge/pnair`), and a crisp 4-metric headline strip highlighting [PRIMARY_SPECIALTY] outcomes ('-64% p99 Inference Latency', '+8.4% Offline NDCG@10', '420M Daily Ranked Queries', '6 Peer-Reviewed Papers').
   Layout: Clean asymmetric Swiss masthead above 4 hairline-bordered KPI blocks.
3. **Experience Timeline & Expandable System Architecture Notes** — Three detailed roles at invented technology companies (Staff ML Engineer at Meridian Compute, Senior Applied Scientist at Verve Commerce, Machine Learning Engineer at Northstar Imaging) using relative tenure stamps ('Present · 2.5 yrs', 'Prior · 3 yrs', 'Prior · 2 yrs' — zero calendar years). Each role carries domain tags responding to the active skill filter, quantified bullet metrics, and an interactive 'Inspect Architecture & Eval Metrics' accordion in Interactive Mode revealing inline SVG latency/throughput charts and ablation summaries.
   Layout: Structured two-column date/company left + impact narrative right in Interactive Mode; ultra-clean single-column hierarchy in ATS Print Mode.
4. **Selected Research Publications, Open-Source & Technical Matrix** — Peer-reviewed publications and open-source ML tooling (e.g. 'Adaptive KV-Cache Quantization for Long-Context Serving', 'sparse-rank-rs' Rust/CUDA retrieval library) with one-click 'Copy BibTeX' modal/popover, followed by a concise categorized Skills Matrix (Modeling & Systems, Inference & Kernels, Data & Evaluation, Production Infra) and Education credentials (Ph.D. Computer Science at Pacific Institute of Technology — invented university, zero calendar years).
   Layout: Clean 2-column grid in Interactive Mode collapsing to ATS-compliant linear blocks in Print Mode.

## Assets
- font: Self-host @fontsource/space-grotesk, @fontsource/inter, and @fontsource/jetbrains-mono via npm imports in src/main.tsx
- icon: Use lucide-react icons for Printer, Copy, Check, FileText, Sliders, ChevronDown, BookOpen, Cpu, and Mail

## Don'ts
- Do not reference real tech/AI companies, universities, or real people (no OpenAI, DeepMind, Meta, NVIDIA, Google, Stanford, MIT, CMU).
- Do not display specific calendar years in work dates, graduation dates, publication years, or footers (use 'Present · 2.5 yrs', 'Prior · 3 yrs', 'Published Monograph').
- Do not let ATS-Safe Print Mode keep dark backgrounds, interactive toggles, or multi-column overlaps when printing—write a genuine @media print stylesheet.
- Do not load external fonts or CDN scripts.
- Do not leave any copy/filter/print buttons wired to dummy alerts—Copy Email, Copy Markdown CV, Copy BibTeX, Skill Filter, and window.print() must all work cleanly.

---
— Prompt by VibeFather · https://vibefather.ai/t/data-scientist-ml-engineer-resume · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
