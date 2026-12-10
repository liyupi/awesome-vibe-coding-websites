# DNS Propagation Record Inspector <sup>PRO</sup>

> Daylight Swiss interactive DNS resolver tracer and zone-file workbench with recursive hop waterfall, SPF/DMARC lint, and PoP matrix.

<a href="https://vibefather.ai/templates/dns-propagation-record-inspector?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/dns-propagation-record-inspector/f6af8a50-d556-4698-a02a-0fea81579393/webp.92efd7aec5.webp" width="100%" alt="DNS Propagation Record Inspector — DNS Propagation &amp; Zone Record Inspector built by Gemini 4 Neon"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/dns-propagation-record-inspector?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文译文](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md)

A razor-sharp daylight Swiss infrastructure diagnostic workbench where SREs, backend engineers, and DevOps leads interactively trace **4-stage recursive DNS resolution** (`Stub -> Root . -> TLD -> Authoritative NS`), inspect and edit structured **BIND zone records** (`A`, `AAAA`, `CNAME`, `MX`, `TXT`, `CAA`, `SRV`, `SPF`, `DKIM`, `DMARC`) with real-time syntax and email-deliverability linting (detecting >10 SPF DNS lookups, apex CNAME conflicts, missing `v=DMARC1` policies, and mismatched TTLs), simulate global **12-PoP Edge Propagation & TTL Cutover Countdowns**, test **4 Realistic Diagnostic Scenarios** (*Zero-Downtime Blue/Green Cutover*, *Apex CNAME Loop Error*, *Email Deliverability Hardening*, *Multi-Region Failover*), and export copyable BIND zone files or `dig +trace` commands.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) |
| Site type | [WebApp SaaS](../../types/webapp-saas.md) |
| Style | [Minimal](../../styles/minimal.md), [Clean](../../styles/clean.md), [Technical](../../styles/technical.md) |
| Effects | SVG Data Viz, Live Simulation |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/gemini.svg" width="13" height="13" alt=""> [Gemini 4 Neon](../../models/gemini-4-neon.md) in Antigravity |
| Access | Pro — brief, stack and variables are public; [full prompt with VibeFather Pro](https://vibefather.ai/templates/dns-propagation-record-inspector?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/dns-propagation-record-inspector?case=f6af8a50-d556-4698-a02a-0fea81579393&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/dns-propagation-record-inspector/f6af8a50-d556-4698-a02a-0fea81579393/shot_desktop.b8c9e25a59.webp" width="100%" alt="DNS Propagation Record Inspector — ZoneTrace — DNS Propagation &amp; Record Inspector, built by Gemini 4 Neon in Antigravity"></a><br>
<b>ZoneTrace — DNS Propagation &amp; Record Inspector</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/gemini.svg" width="12" height="12" alt="">&nbsp;Gemini 4 Neon in Antigravity · <a href="https://vibefather.ai/templates/dns-propagation-record-inspector?case=f6af8a50-d556-4698-a02a-0fea81579393&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | DNS diagnostic console name | ZoneTrace |
| `[DEFAULT_DOMAIN]` | Default inspected domain | edge.northstarops.io |
| `[DEFAULT_NS]` | Default authoritative nameserver | ns1.northstar-dns.net |

## How to use it

1. Get the full prompt on the [template page](https://vibefather.ai/templates/dns-propagation-record-inspector?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) (VibeFather Pro), or read the public part in [prompt.md](prompt.md).
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- An internal platform team: set BRAND to your console name, DEFAULT_DOMAIN to your production apex and load your real SPF, DKIM and DMARC records into the lint panel.
- A managed DNS provider: rename the workbench after your service, keep the 12-PoP matrix and preload the four cutover scenarios as onboarding examples for new customers.
- A DevOps consultancy: set DEFAULT_DOMAIN to a client migration domain and use the Blue/Green scenario as a shared review surface during cutover calls.
- A cloud architecture trainer: keep the Apex CNAME and Email Hardening scenarios and rewrite the headlines as lesson steps for a DNS troubleshooting workshop.

## FAQ

### What can I actually check in the DNS Propagation Record Inspector before a domain cutover?
The DNS Propagation Record Inspector traces a four-stage recursive resolution from stub resolver to root, TLD and authoritative nameserver, then lints the zone records for A, AAAA, CNAME, MX, TXT, CAA, SRV, SPF, DKIM and DMARC. It flags more than ten SPF DNS lookups, CNAME records at the apex, missing v=DMARC1 policies and mismatched TTLs, and shows a 12-PoP propagation matrix with TTL countdowns.

### How do I make the DNS inspector show my own domain instead of the sample one?
Set the DEFAULT_DOMAIN variable to the domain you are migrating and DEFAULT_NS to its authoritative nameserver, then replace the pre-loaded sample zone records with your real A, MX, TXT and DMARC entries. The recursive hop waterfall, lint panel and 12-PoP matrix read from those records, so the trace and the propagation countdowns update to match your zone file.

### Can I use the DNS Propagation Record Inspector for client work or as an internal SRE tool?
Commercial and client use of the DNS Propagation Record Inspector needs Pro. Pro shows the brief, stack and variables publicly and gives members the full prompt plus the source code of the demo. The published prompt and every DESIGN.md are free for personal, non-commercial use under CC BY-NC 4.0, so you can read the structure before deciding.

### Which scenarios does the DNS inspector simulate for debugging a botched migration?
The DNS Propagation Record Inspector ships with four diagnostic scenarios: Zero-Downtime Blue/Green Cutover, Apex CNAME Loop Error, Email Deliverability Hardening and Multi-Region Failover. Each one loads a zone state you can inspect hop by hop, so you can see how a stale TTL, an apex CNAME or a missing DMARC policy surfaces in the trace and the propagation matrix before it reaches production.

### Does the DNS inspector export records I can paste into a real zone file or terminal?
The DNS Propagation Record Inspector exports copyable BIND zone files and dig +trace commands built from whatever records you have edited in the workbench. Nothing is sent to a server: the parser, validator and propagation simulator run entirely in the browser on static files, so the exported records are yours to paste into your DNS provider or hand to a teammate for review.

### How do I build a DNS propagation record inspector website template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add dns-propagation-record-inspector, replace [BRAND], [DEFAULT_DOMAIN] and [DEFAULT_NS] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the DNS Propagation Record Inspector website template demo?
The ZoneTrace — DNS Propagation & Record Inspector case was built by Gemini 4 Neon in Antigravity. Each build used the published prompt with nothing added.

### What tech stack and pages does the DNS Propagation Record Inspector website template use?
DNS Propagation Record Inspector is a single-page website template tailored for devtools and diagnostics, built with Tailwind CSS, React and Vite and svg data viz and live simulation. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the DNS Propagation Record Inspector website template free to use?
DNS Propagation Record Inspector is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the DNS Propagation Record Inspector website template work on mobile?
Yes. Every DNS Propagation Record Inspector build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) · [DNS Propagation Record Inspector on VibeFather](https://vibefather.ai/templates/dns-propagation-record-inspector?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
