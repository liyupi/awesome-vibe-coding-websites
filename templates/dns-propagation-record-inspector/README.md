# DNS Propagation Record Inspector <sup>PRO</sup>

> Daylight Swiss interactive DNS resolver tracer and zone-file workbench with recursive hop waterfall, SPF/DMARC lint, and PoP matrix.

<a href="https://vibefather.ai/templates/dns-propagation-record-inspector?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/dns-propagation-record-inspector/f6af8a50-d556-4698-a02a-0fea81579393/webp.92efd7aec5.webp" width="100%" alt="DNS Propagation Record Inspector — DNS Propagation &amp; Zone Record Inspector built by Gemini 4 Neon"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/dns-propagation-record-inspector?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

A razor-sharp daylight Swiss infrastructure diagnostic workbench where SREs, backend engineers, and DevOps leads interactively trace **4-stage recursive DNS resolution** (`Stub -> Root . -> TLD -> Authoritative NS`), inspect and edit structured **BIND zone records** (`A`, `AAAA`, `CNAME`, `MX`, `TXT`, `CAA`, `SRV`, `SPF`, `DKIM`, `DMARC`) with real-time syntax and email-deliverability linting (detecting >10 SPF DNS lookups, apex CNAME conflicts, missing `v=DMARC1` policies, and mismatched TTLs), simulate global **12-PoP Edge Propagation & TTL Cutover Countdowns**, test **4 Realistic Diagnostic Scenarios** (*Zero-Downtime Blue/Green Cutover*, *Apex CNAME Loop Error*, *Email Deliverability Hardening*, *Multi-Region Failover*), and export copyable BIND zone files or `dig +trace` commands.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../categories/saas-ai-apps.md) |
| Site type | [WebApp SaaS](../../types/webapp-saas.md) |
| Style | [Minimal](../../styles/minimal.md), [Technical](../../styles/technical.md), [Clean](../../styles/clean.md) |
| Effects | Live Simulation, SVG Data Viz |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/gemini.svg" width="13" height="13" alt=""> [Gemini 4 Neon](../../models/gemini-4-neon.md) in Antigravity |
| Access | Pro — brief, stack and variables are public; [full prompt & source with VibeFather Pro](https://vibefather.ai/templates/dns-propagation-record-inspector?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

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

- A managed DNS provider: set BRAND to your resolver name, DEFAULT_DOMAIN to a customer sample zone, and preload the Email Deliverability Hardening scenario as the default view.
- An SRE team preparing a migration: set DEFAULT_DOMAIN to the domain being moved and DEFAULT_NS to the new nameserver, then keep the Blue/Green Cutover scenario as the shared pre-flight check.
- A cloud consultancy: rename BRAND to your practice, swap the sample records for a client zone, and use the exported BIND zone file and dig +trace commands in handover documents.
- A developer-tools educator: set BRAND to your course name, keep the Apex CNAME Loop Error scenario as a teaching example, and rewrite the headlines to walk students through each lint diagnostic.

## FAQ

### What can I actually do in the DNS Propagation Record Inspector template?
The DNS Propagation Record Inspector template is a browser workbench for tracing and fixing DNS. You step through a 4-stage recursive resolution from stub to root to TLD to authoritative nameserver, edit BIND records such as A, AAAA, CNAME, MX, TXT, CAA, SRV, SPF, DKIM and DMARC with live linting, watch a 12-PoP propagation and TTL cutover matrix, and export a zone file or dig +trace command.

### How does the SPF and DMARC linting in this DNS inspector work?
The DNS Propagation Record Inspector template checks records as you type. It counts SPF DNS lookups against the RFC 7208 ten-lookup cap, flags missing v=DMARC1 policies and malformed DMARC tags, catches CNAME records placed at the apex, and warns about mismatched TTLs. Problems appear as vermilion diagnostics next to the offending record so you can correct the zone before a cutover.

### Can I use the DNS Propagation Record Inspector for client work or a paid internal tool?
Commercial and client use of the DNS Propagation Record Inspector template needs Pro. The template is a Pro template, so its brief, stack and variables are public while the full prompt and the demo source code come with Pro membership. Free templates' prompts and every DESIGN.md are licensed CC BY-NC 4.0 for personal, non-commercial use only.

### Which diagnostic scenarios are preloaded in the DNS Propagation Record Inspector?
The DNS Propagation Record Inspector template ships with 4 realistic diagnostic scenarios: Zero-Downtime Blue/Green Cutover, Apex CNAME Loop Error, Email Deliverability Hardening and Multi-Region Failover. Each scenario loads sample records for the default domain edge.northstarops.io and nameserver ns1.northstar-dns.net so the trace waterfall, lint panel and PoP matrix are populated on first paint.

### How do I rebrand the DNS Propagation Record Inspector for my own domain and team?
Set BRAND to your console name, DEFAULT_DOMAIN to the domain you inspect and DEFAULT_NS to your authoritative nameserver. The published prompt keeps copy, image paths and links in one content file, so you rewrite headlines and labels for your values while the Swiss daylight layout, emerald propagated badges and amber stale-TTL alerts stay as described. You can also edit the sample zone records to match your real zone.

### How do I build a DNS propagation record inspector website template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add dns-propagation-record-inspector, replace [BRAND], [DEFAULT_DOMAIN] and [DEFAULT_NS] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the DNS Propagation Record Inspector website template demo?
The ZoneTrace — DNS Propagation & Record Inspector case was built by Gemini 4 Neon in Antigravity. Each build used the published prompt with nothing added.

### What tech stack and pages does the DNS Propagation Record Inspector website template use?
DNS Propagation Record Inspector is a single-page website template tailored for diagnostics and devtools, built with React, Tailwind CSS and Vite and live simulation and svg data viz. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the DNS Propagation Record Inspector website template free to use?
DNS Propagation Record Inspector is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the DNS Propagation Record Inspector website template work on mobile?
Yes. Every DNS Propagation Record Inspector build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All assets](../../README.md) · [More SaaS, AI & App Sites](../../categories/saas-ai-apps.md) · [DNS Propagation Record Inspector on VibeFather](https://vibefather.ai/templates/dns-propagation-record-inspector?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
