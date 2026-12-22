# Mortgage Broker Website

> A warm broker site with live mortgage math, sample rates and a client-side application starter.

<a href="https://vibefather.ai/templates/mortgage-broker-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/mortgage-broker-website/8c9b2a6d-5d28-4ec6-b6f4-1260793cc7f4/webp.83a4c6f7c1.webp" width="100%" alt="Mortgage Broker Website — Mortgage Broker Site with Payment Calculator built by Kimi K3.1 Pro and DeepSeek V4.1 Flash"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/mortgage-broker-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Mortgage Broker Website is a one-page site for an independent broker who wants to educate before asking for contact details. The first screen combines a warm home exterior, a plain-language promise, and a working payment calculator rather than a decorative mockup. Home price, down payment, sample note rate, and term all update the same state used by the rate comparison and amortization chart, so the page feels like one coherent tool. A stacked principal-and-interest chart, yearly schedule, sample rate table, four loan-type explainers, and four pre-approval steps give visitors useful answers without presenting invented figures as offers. The default brand, broker, location, audience, and home price are fictional placeholders and can be replaced through five variables. An alternate case shifts the content to self-employed buyers while retaining the layout and calculations. Newsreader headlines, Manrope interface text, parchment surfaces, pine accents, and restrained motion keep the financial content approachable and legible. The broker section includes a generated portrait of a fictional person; two additional generated photos provide a consistent editorial setting. A three-step application starter validates locally and saves a draft in the browser, explicitly stating that nothing is sent. It never requests sensitive identity or banking data. Adapt the copy in one content file, replace the image paths if needed, and keep the example-not-offer disclosures wherever figures appear. Keyboard-visible focus states, a table equivalent for the chart, and reduced-motion behavior are part of the design rather than optional polish. The finished site builds to static files with no backend, external APIs, analytics, or hotlinked assets.

| | |
|---|---|
| Category | [Local Business & Services](../../README.md#local-business--services) |
| Site type | [Landing Page](../../types/landing-page.md) |
| Style | [Editorial](../../styles/editorial.md), [Minimal](../../styles/minimal.md) |
| Effects | Micro-interactions, Scroll Animation |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + motion + lucide-react |
| Pages | 1 |
| Built with | <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/kimi.svg"><img src="https://vibefather.ai/icons/tools/kimi.svg" width="13" height="13" alt=""></picture> [Kimi K3.1 Pro](../../models/kimi-k3-1-pro.md) in Kimi Code, <img src="https://vibefather.ai/icons/tools/deepseek.svg" width="13" height="13" alt=""> [DeepSeek V4.1 Flash](../../models/deepseek-v4-1-flash.md) in DeepSeek Harness |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/mortgage-broker-website?case=8c9b2a6d-5d28-4ec6-b6f4-1260793cc7f4&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/mortgage-broker-website/8c9b2a6d-5d28-4ec6-b6f4-1260793cc7f4/shot_desktop.f7a15e778b.webp" width="100%" alt="Mortgage Broker Website — First-time buyer mortgage, built by Kimi K3.1 Pro in Kimi Code"></a><br>
<b>First-time buyer mortgage</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/kimi.svg"><img src="https://vibefather.ai/icons/tools/kimi.svg" width="12" height="12" alt=""></picture>&nbsp;Kimi K3.1 Pro in Kimi Code · <a href="https://vibefather.ai/templates/mortgage-broker-website?case=8c9b2a6d-5d28-4ec6-b6f4-1260793cc7f4&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/mortgage-broker-website?case=7b401107-275c-4927-85d5-4ee7388726df&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/mortgage-broker-website/7b401107-275c-4927-85d5-4ee7388726df/shot_desktop.0a95807b68.webp" width="100%" alt="Mortgage Broker Website — Self-employed buyer mortgage, built by DeepSeek V4.1 Flash in DeepSeek Harness"></a><br>
<b>Self-employed buyer mortgage</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/deepseek.svg" width="12" height="12" alt="">&nbsp;DeepSeek V4.1 Flash in DeepSeek Harness · <a href="https://vibefather.ai/templates/mortgage-broker-website?case=7b401107-275c-4927-85d5-4ee7388726df&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Brokerage brand | Cedar & Slate Mortgage |
| `[BROKER]` | Broker name | Maya Chen |
| `[LOCATION]` | Service location | Bend, Oregon |
| `[AUDIENCE]` | Primary audience | first-time home buyers |
| `[HOME_PRICE]` | Example home price | 420000 |

## How to use it

1. Copy [prompt.md](prompt.md), or run `npx vibefather add mortgage-broker-website` in your project.
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A self-employed buyer specialist: set AUDIENCE to self-employed buyers, rewrite the loan-type cards around income documentation and keep the same calculator and disclosures.
- A first-time buyer adviser in a new city: set LOCATION and BROKER, replace the portrait, and update the pre-approval steps with your own document checklist.
- A refinance-focused broker: keep the layout but rewrite the hero promise, loan types and FAQs around remortgaging, and set HOME_PRICE to a typical local value.
- A small brokerage team: set BRAND to the firm, use the broker section for the lead adviser, and link the application draft to your own follow-up process.

## FAQ

### Is there a mortgage broker website template I can build with AI?
Yes. The Mortgage Broker Website template on VibeFather is a free one-page site built from a published prompt. It gives an independent broker a working payment calculator, sample rate comparison, amortization chart, loan-type explainers, pre-approval steps, a broker profile and a local application starter. You run the prompt in an AI coding agent and replace five variables: BRAND, BROKER, AUDIENCE, LOCATION and HOME_PRICE.

### How does the mortgage payment calculator on this template work?
The Mortgage Broker Website template's hero calculator starts from HOME_PRICE and updates a single shared state for price, down payment percentage, sample note rate and term. That state drives the monthly payment, the sample rate comparison, the principal-and-interest amortization chart and the yearly schedule. Visitors can move price, down payment, rate and term with paired range and numeric inputs, and every figure is marked illustrative rather than an offer.

### Can I use the Mortgage Broker Website template for a commercial loan broker site?
The Mortgage Broker Website template is written for residential mortgage guidance, so a commercial loan broker site needs the loan-type cards, process steps, FAQs and broker bio rewritten for commercial lending. The calculator is a fixed-rate principal-and-interest model, which does not cover commercial structures. You can change the copy in one content file and keep the layout, chart and application starter, but the financial explanations must match the products you actually discuss.

### What should I change first in the Mortgage Broker Website template?
Start with the five variables: set BRAND to your brokerage, BROKER to the named adviser, LOCATION to your service area, AUDIENCE to the buyers you serve and HOME_PRICE to a realistic example. Then replace the three generated images, including the broker portrait, and review the sample rates, loan-type explainers and disclosures so every figure reads as an example, not an offer.

### Does the application form on the Mortgage Broker Website template send data anywhere?
No. The three-step application starter on the Mortgage Broker Website template validates locally and saves a draft in the visitor's browser, and it states on the page that nothing is sent. It never asks for sensitive identity or banking data. There is no backend, no external API and no analytics, so connecting the form to a real intake system is work you add yourself after the build.

### How do I build a mortgage broker website template with AI?
Copy the prompt from this page or run npx vibefather add mortgage-broker-website, replace [BRAND], [BROKER], [LOCATION] and [AUDIENCE] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the Mortgage Broker Website template demo?
The First-time buyer mortgage case was built by Kimi K3.1 Pro in Kimi Code; the Self-employed buyer mortgage case was built by DeepSeek V4.1 Flash in DeepSeek Harness. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the Mortgage Broker Website template use?
Mortgage Broker Website is a single-page website template tailored for lead generation and data & metrics, built with React, Tailwind CSS and Motion and micro-interactions and scroll animation. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the Mortgage Broker Website template for a client or a business?
The Mortgage Broker Website template prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the Mortgage Broker Website template work on mobile?
Yes. Every Mortgage Broker Website build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More Local Business & Services](../../README.md#local-business--services) · [Mortgage Broker Website on VibeFather](https://vibefather.ai/templates/mortgage-broker-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
