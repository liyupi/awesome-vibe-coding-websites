# Accounting Firm Website

> Two-page accounting firm site with team portraits, a tax-deadline ledger, a fee estimator and consultation booking.

<a href="https://vibefather.ai/templates/accounting-firm-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/accounting-firm-website/9d605c91-1b26-4695-aedd-a7dd9554a3d9/webp.96ed055558.webp" width="100%" alt="Accounting Firm Website — Accounting Firm with Fee Estimator built by DeepSeek V4.1 Flash and GLM-5.3"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/accounting-firm-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

A two-page website for an accounting firm: a home page with the plain-language promise, services split for individuals and small businesses, the year's key tax deadlines as a vertical ledger calendar (month-labeled recurring dates, never pretending to be legal advice), a fee estimator whose chips (filer type, complexity, forms) compute a clearly-labeled sample range with stated assumptions, four accountants with AI-generated professional portraits (fictional people users swap for their own team photos), and a trust strip; and a booking page whose consultation form (date chips, topic, contact) confirms client-side. The default content follows an invented four-person firm, but the structure suits any practice — bookkeeping, tax, payroll: change the firm name, city and base fee and every service, deadline line and estimate still reads true. The look is ledger calm: warm paper, ink text, a deep green primary and one brass accent, Libre Franklin serif headlines over IBM Plex Sans, hairline ledger rules and tabular numerals everywhere. Photography shows desks, ledgers and calculators — no people. To adapt it, swap the variables and rewrite the copy in one content file.

| | |
|---|---|
| Category | [Local Business & Services](../../README.md#local-business--services) |
| Site type | [Landing Page](../../types/landing-page.md) |
| Style | [Editorial](../../styles/editorial.md), [Minimal](../../styles/minimal.md) |
| Effects | Scroll Animation, Micro-interactions |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + motion + lucide-react |
| Pages | 2 |
| Built with | <img src="https://vibefather.ai/icons/tools/deepseek.svg" width="13" height="13" alt=""> [DeepSeek V4.1 Flash](../../models/deepseek-v4-1-flash.md) in DeepSeek Harness, <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/zcode.svg"><img src="https://vibefather.ai/icons/tools/zcode.svg" width="13" height="13" alt=""></picture> [GLM-5.3](../../models/glm-5-3.md) in ZCode |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/accounting-firm-website?case=9d605c91-1b26-4695-aedd-a7dd9554a3d9&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/accounting-firm-website/9d605c91-1b26-4695-aedd-a7dd9554a3d9/shot_desktop.022d5c7471.webp" width="100%" alt="Accounting Firm Website — Bookkeeping practice, built by DeepSeek V4.1 Flash in DeepSeek Harness"></a><br>
<b>Bookkeeping practice</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/deepseek.svg" width="12" height="12" alt="">&nbsp;DeepSeek V4.1 Flash in DeepSeek Harness · <a href="https://vibefather.ai/templates/accounting-firm-website?case=9d605c91-1b26-4695-aedd-a7dd9554a3d9&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/accounting-firm-website?case=fc66de86-c7a2-431f-b822-5e628da60586&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/accounting-firm-website/fc66de86-c7a2-431f-b822-5e628da60586/shot_desktop.c9eea3dc77.webp" width="100%" alt="Accounting Firm Website — Four-person accounting firm, built by GLM-5.3 in ZCode"></a><br>
<b>Four-person accounting firm</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/zcode.svg"><img src="https://vibefather.ai/icons/tools/zcode.svg" width="12" height="12" alt=""></picture>&nbsp;GLM-5.3 in ZCode · <a href="https://vibefather.ai/templates/accounting-firm-website?case=fc66de86-c7a2-431f-b822-5e628da60586&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[FIRM]` | Firm name | Rowan & Fig |
| `[CITY]` | City | Raleigh, North Carolina |
| `[BASE_FEE]` | Base fee | 220 |
| `[FOCUS]` | Focus | tax filing and small-business books |

## How to use it

1. Copy [prompt.md](prompt.md), or run `npx vibefather add accounting-firm-website` in your project.
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A solo bookkeeper: set FIRM to your name, FOCUS to monthly bookkeeping, trim the team section to one portrait and point the estimator chips at your service packages.
- A payroll bureau: keep the deadline ledger but relabel rows as filing dates, swap the estimator for per-employee pricing and link the booking form to your onboarding call.
- An audit and assurance firm: change FOCUS to audit, rewrite the services columns for statutory and internal audits, and keep the consultation form for scoping meetings.
- A small-business tax practice: set BASE_FEE to your simple-return starting fee, add business-return chips to the estimator and rewrite the trust strip with your own credentials.

## FAQ

### Is there a free accounting firm website template I can build with AI?
The Accounting Firm Website template on VibeFather is free. Its prompt and the DESIGN.md are free for personal, non-commercial use under CC BY-NC 4.0, so you can build and preview the two-page site yourself. Commercial use, client work and the demo source code need Pro. The template ships with a home page and a booking page, plus four variables: FIRM, CITY, FOCUS and BASE_FEE.

### How does the fee estimator work on the Accounting Firm Website template?
The estimator takes three chips: filer type, complexity and forms. A simple individual return starts at BASE_FEE, business filing multiplies it by 2.2, moderate complexity adds 40 percent and messy adds 90 percent, and each form adds a fixed amount. It returns a sample range of plus or minus 15 percent rounded to the nearest ten dollars, labeled with its assumptions so visitors see it is an estimate, not a quote.

### Can I use this template for a CPA or audit firm instead of a tax practice?
Yes. The Accounting Firm Website template suits any practice because the structure is generic: services split for individuals and small businesses, a deadline ledger, the estimator and a consultation form. Set FOCUS to your practice area such as audit or assurance, rewrite the service columns and deadline lines in the content file, and change FIRM, CITY and BASE_FEE. The default four-person firm is invented and meant to be replaced.

### How do I add my own team photos and replace the four accountants?
The Accounting Firm Website template shows four accountants with AI-generated professional portraits of fictional people. Open the content file, replace each accountant entry with your own team member's name, role and portrait, and put your photos in the images folder using the same file names. The card layout, spacing and captions stay as they are, so your real team drops into the same grid without layout edits.

### Where do I change the firm name, city and starting fee?
Change FIRM, CITY, FOCUS and BASE_FEE in the template's variables. FIRM drives the wordmark, page titles, footer and email address; CITY appears in the hero, deadline context and footer; BASE_FEE is the individual simple-return starting fee that every estimator range derives from. The brief suggests keeping BASE_FEE between 150 and 400. Then rewrite every headline and paragraph in the single content file to match your practice.

### How do I build an accounting firm website template with AI?
Copy the prompt from this page or run npx vibefather add accounting-firm-website, replace [FIRM], [CITY], [BASE_FEE] and [FOCUS] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the Accounting Firm Website template demo?
The Bookkeeping practice case was built by DeepSeek V4.1 Flash in DeepSeek Harness; the Four-person accounting firm case was built by GLM-5.3 in ZCode. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the Accounting Firm Website template use?
Accounting Firm Website is a 2-page website template tailored for bookings & reservations and lead generation, built with React, Tailwind CSS and Motion and scroll animation and micro-interactions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the Accounting Firm Website template for a client or a business?
The Accounting Firm Website template prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the Accounting Firm Website template work on mobile?
Yes. Every Accounting Firm Website build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More Local Business & Services](../../README.md#local-business--services) · [Accounting Firm Website on VibeFather](https://vibefather.ai/templates/accounting-firm-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
