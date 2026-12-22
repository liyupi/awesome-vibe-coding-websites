# Cybersecurity Incident Postmortem Deck <sup>PRO</sup>

> 16:9 dark security & SRE postmortem deck with interactive blast-radius graph, MTTR simulator, and PDF.

<a href="https://vibefather.ai/templates/cybersecurity-incident-postmortem-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/cybersecurity-incident-postmortem-deck/7b841111-a215-404f-af5d-abcfc2243d88/webp.bbd7d1ef98.webp" width="100%" alt="Cybersecurity Incident Postmortem Deck — 16:9 Dark Security Incident Postmortem Deck built by MiniMax M4 and Gemini 4 Neon"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/cybersecurity-incident-postmortem-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Cybersecurity Incident Postmortem Deck is a ten-slide 16:9 dark security-engineering and SRE executive briefing template engineered for CISOs, staff reliability engineers, incident commanders, and cloud platform teams presenting a blameless SEV-1 postmortem and zero-trust hardening plan to leadership or customers. Styled in disciplined obsidian-terminal surfaces, razor-sharp hairline coordinate rules, and semantic amber, crimson, and emerald severity indicators, the deck turns dry incident timelines into an interactive boardroom briefing. Presenters navigate effortlessly with keyboard arrows, Spacebar, touch swipe, a toggleable 10-slide Overview Grid, and collapsible Speaker Notes. Dedicated interactive slides bring technical clarity without clutter: a clickable SVG Blast-Radius & Service Topology Explorer steps chronologically from T+00m edge token anomaly through T+14m containment to T+47m full restoration while highlighting affected microservices live; an interactive MTTD/MTTR Recovery Impact Simulator compares baseline vs automated-circuit-breaker response curves; and a filterable Zero-Trust Hardening Action Matrix tracks owner, SLA window, and verification state across engineering squads. A clean landscape @media print stylesheet exports all ten slides to PDF directly from the browser. Built with Vite, React, TypeScript, Tailwind CSS, and self-hosted Space Grotesk, Inter, and JetBrains Mono fonts.

| | |
|---|---|
| Category | [Interactive Explainers & Slides](../../README.md#interactive-explainers--slides) |
| Site type | [Slide Deck](../../types/slides.md), [Interactive Explainer](../../types/explainer.md) |
| Style | [Dark](../../styles/dark.md), [Terminal](../../styles/terminal.md), [Swiss](../../styles/swiss.md) |
| Effects | Page Transitions, Micro-interactions |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/minimax.svg" width="13" height="13" alt=""> [MiniMax M4](../../models/minimax-m4.md) in MiniMax Code, <img src="https://vibefather.ai/icons/tools/gemini.svg" width="13" height="13" alt=""> [Gemini 4 Neon](../../models/gemini-4-neon.md) in Antigravity |
| Access | Pro — brief, stack and variables are public; [full prompt with VibeFather Pro](https://vibefather.ai/templates/cybersecurity-incident-postmortem-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/cybersecurity-incident-postmortem-deck?case=7b841111-a215-404f-af5d-abcfc2243d88&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/cybersecurity-incident-postmortem-deck/7b841111-a215-404f-af5d-abcfc2243d88/shot_desktop.2b2b7c8b5e.webp" width="100%" alt="Cybersecurity Incident Postmortem Deck — INC-7718 — Payment Webhook Resilience Review, built by MiniMax M4 in MiniMax Code"></a><br>
<b>INC-7718 — Payment Webhook Resilience Review</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/minimax.svg" width="12" height="12" alt="">&nbsp;MiniMax M4 in MiniMax Code · <a href="https://vibefather.ai/templates/cybersecurity-incident-postmortem-deck?case=7b841111-a215-404f-af5d-abcfc2243d88&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/cybersecurity-incident-postmortem-deck?case=06fa0da3-3c71-4932-88c6-96925ce69604&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/cybersecurity-incident-postmortem-deck/06fa0da3-3c71-4932-88c6-96925ce69604/shot_desktop.a7016f8357.webp" width="100%" alt="Cybersecurity Incident Postmortem Deck — INC-4092 — Edge Auth SEV-1 Postmortem, built by Gemini 4 Neon in Antigravity"></a><br>
<b>INC-4092 — Edge Auth SEV-1 Postmortem</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/gemini.svg" width="12" height="12" alt="">&nbsp;Gemini 4 Neon in Antigravity · <a href="https://vibefather.ai/templates/cybersecurity-incident-postmortem-deck?case=06fa0da3-3c71-4932-88c6-96925ce69604&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Engineering organization | Aegis Cloud Platform |
| `[INCIDENT_ID]` | Incident reference code | INC-4092 · SEV-1 Postmortem |
| `[COMMANDER]` | Incident commander | Elena Rostova, Staff SRE Lead |
| `[DURATION_HEADLINE]` | Total impact duration | 47 Minutes · Zero Data Exfiltration |

## How to use it

1. Get the full prompt on the [template page](https://vibefather.ai/templates/cybersecurity-incident-postmortem-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) (VibeFather Pro), or read the public part in [prompt.md](prompt.md).
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A cloud platform SRE team: set BRAND to your platform, COMMANDER to your incident lead, and swap the blast-radius service names for your own microservices.
- A security consultancy running client postmortems: replace INCIDENT_ID and DURATION_HEADLINE for each engagement and rewrite the remediation matrix owners to match the client's squads.
- A fintech risk and compliance group: keep the zero-trust hardening matrix but relabel its SLA windows and verification states to match your audit framework and control owners.
- A developer tools company explaining an outage to customers: use the recovery simulator slide to show baseline versus automated response curves, and edit the speaker notes for a public-facing tone.

## FAQ

### How do I export the Cybersecurity Incident Postmortem Deck to PDF?
The Cybersecurity Incident Postmortem Deck template includes a landscape print stylesheet, so you export by opening the deck in your browser and choosing Print, then Save as PDF. All ten slides render in landscape orientation without the navigation or speaker notes. Check the print preview before sending the file to leadership: long speaker notes can add pages if your browser is set to print them.

### What does the blast-radius graph in the Cybersecurity Incident Postmortem Deck show?
The Blast-Radius & Service Topology Explorer is a clickable SVG slide that replays the incident chronologically, from the first edge token anomaly through containment to full restoration at T+47m. Each step highlights the microservices affected at that moment, so reviewers see which services were exposed and when containment held. Replace the service names and timestamps with your own incident data before presenting.

### Can I use the Cybersecurity Incident Postmortem Deck for a client or at my company?
Commercial and client use of the Cybersecurity Incident Postmortem Deck requires Pro. The published brief, stack and variables are public, and Pro members get the full prompt plus the demo source code. Free prompts and every DESIGN.md are licensed for personal, non-commercial use only. If you are a consultancy presenting a client postmortem, you need Pro before you adapt the deck.

### How do I customize the incident details in the Cybersecurity Incident Postmortem Deck?
The Cybersecurity Incident Postmortem Deck template exposes four variables: BRAND for your engineering organization, INCIDENT_ID for the incident reference, COMMANDER for the incident commander's name and role, and DURATION_HEADLINE for the total impact duration. Set those first, then rewrite every headline, paragraph and label that references the default values, keeping the same length and forensic tone. Keep the copy in one content file so it can be swapped later.

### How do presenters navigate the Cybersecurity Incident Postmortem Deck during a briefing?
Presenters move through the Cybersecurity Incident Postmortem Deck with keyboard arrows, the Spacebar, or touch swipe on a tablet. A toggleable Overview Grid jumps to any of the ten slides, and collapsible Speaker Notes hold the talking points for each slide. The interactive slides, including the Zero-Trust Hardening Action Matrix, respond to clicks and filters, so rehearse those transitions before a live board review.

### How do I build a cybersecurity incident postmortem deck template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add cybersecurity-incident-postmortem-deck, replace [BRAND], [INCIDENT_ID], [COMMANDER] and [DURATION_HEADLINE] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the Cybersecurity Incident Postmortem Deck template demo?
The INC-7718 — Payment Webhook Resilience Review case was built by MiniMax M4 in MiniMax Code; the INC-4092 — Edge Auth SEV-1 Postmortem case was built by Gemini 4 Neon in Antigravity. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the Cybersecurity Incident Postmortem Deck template use?
Cybersecurity Incident Postmortem Deck is a single-page website template tailored for data & metrics and teaching & explaining, built with React and Tailwind CSS and page transitions and micro-interactions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the Cybersecurity Incident Postmortem Deck template free to use?
Cybersecurity Incident Postmortem Deck is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the Cybersecurity Incident Postmortem Deck template work on mobile?
Yes. Every Cybersecurity Incident Postmortem Deck build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More Interactive Explainers & Slides](../../README.md#interactive-explainers--slides) · [Cybersecurity Incident Postmortem Deck on VibeFather](https://vibefather.ai/templates/cybersecurity-incident-postmortem-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
