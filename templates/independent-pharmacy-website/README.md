# Independent Pharmacy Website

> A fresh green-and-tangerine pharmacy site with a seconds-long refill request, transfer steps and a delivery checker.

<a href="https://vibefather.ai/templates/independent-pharmacy-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/independent-pharmacy-website/909d7848-11d0-4674-b133-5ac578564eb3/webp.d0ffb9d53f.webp" width="100%" alt="Independent Pharmacy Website — Pharmacy Site with Refill Request built by Kimi K3.1 Pro and GLM-5.3"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/independent-pharmacy-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Independent Pharmacy Website is a single-page site for a neighborhood pharmacy, in pharmacy green, clean white and cheerful tangerine — the feel of a bright modern counter rather than a chain portal. The three flows patients actually need are built: a refill request (Rx number, pickup or delivery, time window) that confirms locally and keeps a 'My refills' list in the browser; a transfer-your-prescription walkthrough with the four real steps and a local request form; and a delivery-area checker that matches an entered ZIP against an invented service zone on a drawn map. Vaccines and health services book by slot, extra services (med sync, blister packs, pet prescriptions, equipment) get plain cards, hours and a pharmacist-chat line sit near the phone number, and a short FAQ answers the real questions. The template gives no medical advice and makes no drug claims — every question routes to 'ask the pharmacist' — and photos show plain-label bottles only. It suits independent pharmacies, compounding shops and health-supply stores. Five variables swap name, town, pharmacist-owner, phone and years; everything is sample data.

| | |
|---|---|
| Category | [Local Business & Services](../../README.md#local-business--services) |
| Site type | [Landing Page](../../types/landing-page.md) |
| Style | [Playful](../../styles/playful.md), [Minimal](../../styles/minimal.md) |
| Effects | Micro-interactions, Scroll Animation |
| Stack | Vite 6 + React 18 + TypeScript + Tailwind CSS 3.4 + motion + lucide-react |
| Pages | 1 |
| Built with | <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/kimi.svg"><img src="https://vibefather.ai/icons/tools/kimi.svg" width="13" height="13" alt=""></picture> [Kimi K3.1 Pro](../../models/kimi-k3-1-pro.md) in Kimi Code, <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/zcode.svg"><img src="https://vibefather.ai/icons/tools/zcode.svg" width="13" height="13" alt=""></picture> [GLM-5.3](../../models/glm-5-3.md) in ZCode |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/independent-pharmacy-website?case=909d7848-11d0-4674-b133-5ac578564eb3&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/independent-pharmacy-website/909d7848-11d0-4674-b133-5ac578564eb3/shot_desktop.373b4eb913.webp" width="100%" alt="Independent Pharmacy Website — Pharmacy, Cedar Hollow, built by Kimi K3.1 Pro in Kimi Code"></a><br>
<b>Pharmacy, Cedar Hollow</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/kimi.svg"><img src="https://vibefather.ai/icons/tools/kimi.svg" width="12" height="12" alt=""></picture>&nbsp;Kimi K3.1 Pro in Kimi Code · <a href="https://vibefather.ai/templates/independent-pharmacy-website?case=909d7848-11d0-4674-b133-5ac578564eb3&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/independent-pharmacy-website?case=bb59ef30-eaff-4778-a623-6b46f2e37cc3&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/independent-pharmacy-website/bb59ef30-eaff-4778-a623-6b46f2e37cc3/shot_desktop.096dcc375a.webp" width="100%" alt="Independent Pharmacy Website — Pharmacy, Alderwood, built by GLM-5.3 in ZCode"></a><br>
<b>Pharmacy, Alderwood</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/zcode.svg"><img src="https://vibefather.ai/icons/tools/zcode.svg" width="12" height="12" alt=""></picture>&nbsp;GLM-5.3 in ZCode · <a href="https://vibefather.ai/templates/independent-pharmacy-website?case=bb59ef30-eaff-4778-a623-6b46f2e37cc3&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Pharmacy name | Linden Row Pharmacy |
| `[CITY]` | City | Alderwood |
| `[FOUNDER]` | Owner-pharmacist | Phuong Tran |
| `[PHONE]` | Phone | (555) 774-8890 |
| `[EXPERIENCE]` | Years | 12 years |

## How to use it

1. Copy [prompt.md](prompt.md), or run `npx vibefather add independent-pharmacy-website` in your project.
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A compounding pharmacy: keep the refill and transfer flows, set BRAND and CITY, and rewrite the extra-services cards for custom compounds and dosage forms.
- A health-supply store: set FOUNDER to the owner, swap vaccine slots for equipment fittings, and point the delivery checker at your own ZIP list.
- A new neighborhood pharmacy: set EXPERIENCE low, lead the hero with the counter story, and link the pharmacist-chat line to your real phone number.
- A rural pharmacy with a van route: keep the delivery checker, replace the invented zone list with your real ZIPs, and add hold-at-counter wording to the out-of-zone note.

## FAQ

### How does the refill request work on the Independent Pharmacy Website template?
The Independent Pharmacy Website template's refill request asks for an Rx number in the RX-###### pattern, your name, pickup or delivery, and a time window of Morning 9–12, Afternoon 12–4 or Evening 4–7. Submitting validates inline, confirms with a success message, and adds the refill to a My refills list stored in the browser with a Requested chip. The list is demo data and never advances on its own.

### How do I change the pharmacy name, town and pharmacist on this template?
The Independent Pharmacy Website template exposes five variables: BRAND, CITY, FOUNDER, PHONE and EXPERIENCE. Set BRAND to your pharmacy name, CITY to your town, FOUNDER to the owner-pharmacist, PHONE to your store line and EXPERIENCE to a plain phrase like 12 years. Then rewrite the hero paragraph, transfer success message and footer copy in the content file so no default-brand remnants remain.

### Is there a free independent pharmacy website template I can build with AI?
Yes. The Independent Pharmacy Website template is free on VibeFather, and its prompt and DESIGN.md are free for personal, non-commercial use under CC BY-NC 4.0. Commercial or client work, including running it for a pharmacy you own as a business site, needs Pro. The demos were built by GLM-5.3 in ZCode and Kimi K3.1 Pro in Kimi Code.

### How do I add a delivery-area checker to a pharmacy website built with AI?
The Independent Pharmacy Website template already includes a delivery checker: a five-digit ZIP input compared against an invented in-zone list. In-zone ZIPs get a green success note about same-day windows before 4 p.m., seven days; out-of-zone ZIPs get a tangerine note about pickup and holding at the counter. A drawn map shows the zone as a green blob over invented streets. Replace the ZIP list with your real service area.

### Can the Independent Pharmacy Website template book vaccines and health services?
The Independent Pharmacy Website template lists five services with slot chips: flu shot, shingles, pneumonia, travel health consult and blood pressure check. The booking form takes a service, a slot, name and phone, then confirms with a demo message. Flu shot and blood pressure check allow walk-in; the others book by slot. The footer states the site gives no medical advice and the pharmacist answers health questions in person or by phone.

### How do I build an independent pharmacy website template with AI?
Copy the prompt from this page or run npx vibefather add independent-pharmacy-website, replace [BRAND], [CITY], [FOUNDER] and [PHONE] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the Independent Pharmacy Website template demo?
The Pharmacy, Cedar Hollow case was built by Kimi K3.1 Pro in Kimi Code; the Pharmacy, Alderwood case was built by GLM-5.3 in ZCode. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the Independent Pharmacy Website template use?
Independent Pharmacy Website is a single-page website template tailored for bookings & reservations and lead generation, built with React, Tailwind CSS and Motion and micro-interactions and scroll animation. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the Independent Pharmacy Website template for a client or a business?
The Independent Pharmacy Website template prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the Independent Pharmacy Website template work on mobile?
Yes. Every Independent Pharmacy Website build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More Local Business & Services](../../README.md#local-business--services) · [Independent Pharmacy Website on VibeFather](https://vibefather.ai/templates/independent-pharmacy-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
