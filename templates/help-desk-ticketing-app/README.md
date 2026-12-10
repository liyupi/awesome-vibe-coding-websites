# Help Desk Ticketing App <sup>PRO</sup>

> B2B support inbox & SLA ticketing workspace with public/internal replies, canned macros, KB snippets, and CSAT analytics.

<a href="https://vibefather.ai/templates/help-desk-ticketing-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/help-desk-ticketing-app/4bd89fa2-133a-41a0-b35b-f75e3eac80b4/webp.fd666636fa.webp" width="100%" alt="Help Desk Ticketing App — B2B Support Inbox &amp; SLA Help Desk Ticketing App built by MiniMax M4 and Gemini 4 Neon"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/help-desk-ticketing-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文译文](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md)

A fast, keyboard-friendly B2B customer support inbox and SLA ticketing workspace built for modern SaaS support teams. Features a 3-pane layout with left SLA queue views (Unassigned, Urgent SLA, Mine, All Open, Resolved, Analytics), center scrollable ticket queue + live conversation thread with Public Reply vs amber Internal Note composer, clickable Canned Response Macros & Knowledge-Base Snippet inserter, live Assignee / Priority / Status / Tag controls, a right-hand Customer Context sidebar with plan tier & past tickets, and a live CSAT / First-Response analytics dashboard persisted in localStorage.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) |
| Site type | [SaaS](../../types/saas.md), [Dashboard](../../types/dashboard.md), [WebApp SaaS](../../types/webapp-saas.md) |
| Style | [Minimal](../../styles/minimal.md), [Swiss](../../styles/swiss.md) |
| Effects | Micro-interactions |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/minimax.svg" width="13" height="13" alt=""> [MiniMax M4](../../models/minimax-m4.md) in MiniMax Code, <img src="https://vibefather.ai/icons/tools/gemini.svg" width="13" height="13" alt=""> [Gemini 4 Neon](../../models/gemini-4-neon.md) in Antigravity |
| Access | Pro — brief, stack and variables are public; [full prompt with VibeFather Pro](https://vibefather.ai/templates/help-desk-ticketing-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/help-desk-ticketing-app?case=4bd89fa2-133a-41a0-b35b-f75e3eac80b4&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/help-desk-ticketing-app/4bd89fa2-133a-41a0-b35b-f75e3eac80b4/shot_desktop.a0403dc1db.webp" width="100%" alt="Help Desk Ticketing App — TriageFlow — DevTools Support Hub, built by MiniMax M4 in MiniMax Code"></a><br>
<b>TriageFlow — DevTools Support Hub</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/minimax.svg" width="12" height="12" alt="">&nbsp;MiniMax M4 in MiniMax Code · <a href="https://vibefather.ai/templates/help-desk-ticketing-app?case=4bd89fa2-133a-41a0-b35b-f75e3eac80b4&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/help-desk-ticketing-app?case=acae5f06-3376-4cca-b2bf-080d6da82e46&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/help-desk-ticketing-app/acae5f06-3376-4cca-b2bf-080d6da82e46/shot_desktop.9010739cd9.webp" width="100%" alt="Help Desk Ticketing App — RelayDesk — Enterprise SLA Inbox, built by Gemini 4 Neon in Antigravity"></a><br>
<b>RelayDesk — Enterprise SLA Inbox</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/gemini.svg" width="12" height="12" alt="">&nbsp;Gemini 4 Neon in Antigravity · <a href="https://vibefather.ai/templates/help-desk-ticketing-app?case=acae5f06-3376-4cca-b2bf-080d6da82e46&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Help desk product name | RelayDesk |
| `[TEAM_NAME]` | Support team label | Enterprise Support Ops |
| `[AGENT_NAME]` | Signed-in support agent | Samira Haddad |
| `[SLA_TARGET_MIN]` | Urgent first-response SLA | 15m SLA |

## How to use it

1. Get the full prompt on the [template page](https://vibefather.ai/templates/help-desk-ticketing-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) (VibeFather Pro), or read the public part in [prompt.md](prompt.md).
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- An internal IT service desk: set [BRAND] to your company, swap the SaaS tickets for hardware and access requests, and rename the queue filters to match your intake process.
- A customer success team at a subscription business: edit the customer context sidebar to show plan tier, MRR and renewal dates, and link past tickets to your account notes.
- A technical account management desk: replace the canned macros with escalation scripts and the KB snippets with runbook links for your engineering handoffs.
- A support lead building a training demo: keep the sample tickets, adjust [AGENT_NAME] and [SLA_TARGET_MIN], and use the analytics view to walk new agents through SLA and CSAT reporting.

## FAQ

### How do public replies and internal notes work in the Help Desk Ticketing App?
The Help Desk Ticketing App composer has a Public Reply tab and an Internal Note tab. Public replies appear as white customer-facing bubbles in the thread; internal notes appear as amber agent-only bubbles. Both are saved to localStorage, so the thread keeps your replies and notes after a reload. Use the tab toggle before sending so the customer never sees an internal note.

### Can I insert canned responses and knowledge-base snippets while answering a ticket?
Yes. The Help Desk Ticketing App composer includes a Macros dropdown with pre-written troubleshooting responses and a KB Snippet picker with short help-article references. Clicking either inserts the text into the active composer tab, where you can edit it before sending. Both lists live in the template's content file, so you can replace the canned responses and snippets with your own support team's wording.

### What does the CSAT and SLA analytics view show in the Help Desk Ticketing App?
The Help Desk Ticketing App analytics view shows a KPI strip with Median First Response, SLA Compliance and CSAT, plus SVG Daily Ticket Volume and Response-Time bar charts. Resolved tickets update the counts in localStorage. The numbers shown are sample data from the template, so replace them with your own support metrics before showing the dashboard to a team.

### How do I adapt the Help Desk Ticketing App for my own support team?
Set the template variables: BRAND for your help desk product name, TEAM_NAME for the support team label, AGENT_NAME for the signed-in agent, and SLA_TARGET_MIN for the urgent first-response badge. Then replace the sample tickets, canned macros, KB snippets, customer profiles and analytics figures in the content file with your own. The 3-pane layout and Public Reply versus Internal Note behavior stay the same.

### Can I use the Help Desk Ticketing App for client work or a commercial product?
The Help Desk Ticketing App is a Pro template. Commercial and client use requires Pro membership, which also gives you the full prompt and the source code of the demos. Free templates' prompts and every DESIGN.md are licensed for personal, non-commercial use only. The template shows the brief, stack and variables publicly, with the complete prompt available to Pro members.

### How do I build a help desk ticketing app template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add help-desk-ticketing-app, replace [BRAND], [TEAM_NAME], [AGENT_NAME] and [SLA_TARGET_MIN] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the Help Desk Ticketing App template demo?
The TriageFlow — DevTools Support Hub case was built by MiniMax M4 in MiniMax Code; the RelayDesk — Enterprise SLA Inbox case was built by Gemini 4 Neon in Antigravity. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the Help Desk Ticketing App template use?
Help Desk Ticketing App is a single-page website template tailored for productivity and customer support, built with Tailwind CSS and React and micro-interactions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the Help Desk Ticketing App template free to use?
Help Desk Ticketing App is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the Help Desk Ticketing App template work on mobile?
Yes. Every Help Desk Ticketing App build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) · [Help Desk Ticketing App on VibeFather](https://vibefather.ai/templates/help-desk-ticketing-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
