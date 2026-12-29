# Terminal JSON & API Trace Inspector <sup>PRO</sup>

> Deep obsidian collapsible JSON payload & API trace tree with live filtering, hover JSONPath copy, and ms span bars.

<a href="https://vibefather.ai/components/terminal-json-api-trace-inspector?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/terminal-json-api-trace-inspector/0371380a-f04b-4638-8300-36289c29bf76/webp.9014983349.webp" width="100%" alt="Terminal JSON &amp; API Trace Inspector — Dark Terminal JSON &amp; API Trace Tree UI built by Claude Opus 5.6"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/components/terminal-json-api-trace-inspector?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Terminal JSON & API Trace Inspector is a pure-stage developer UI component crafted for observability dashboards, API sandboxes, webhook debuggers, and edge runtime consoles. Mounted solo on a deep obsidian (#05080D) full-viewport console canvas with zero permanent headers, sidebars, or footers, the inspector opens immediately pre-populated with a realistic fictional edge API trace payload expanded two levels deep so nested routing, span waterfall stages, response bodies, and telemetry metrics are legible at first glance. Every collapsible object and array node opens and closes with smooth spring height physics, crisp vertical tree guide hairlines, and muted item-count summaries when folded. JSON primitives render with razor-sharp semantic syntax highlighting across frost keys, emerald strings, electric amber numerals, cyan booleans, and subtle italic nulls, paired with vivid HTTP method and status pills. A live filter and highlight input inside the console header narrows matching branches instantaneously, auto-expands ancestor nodes, marks matching character spans in glowing amber, and counts hits in tabular monospace figures. Hovering or focusing any tree row reveals an inline click-to-copy JSONPath pill that copies the exact path with instant confirmation, while nested trace stages align cleanly to right-hand millisecond latency span bars. Optional studio finishes, trace payload presets, spring dynamics, and a one-click Copy TSX drawer stay tucked inside a collapsed bottom-right floating corner pill tagged with data-vf-stage-chrome.

| | |
|---|---|
| Asset kind | [Standalone UI Component](../README.md) |
| Style | Terminal, Dark, Technical |
| Effects | Micro-interactions, Tactile Sound |
| Stack | Vite 6 + React 19 + TypeScript + Tailwind CSS 4 + lucide-react |
| shadcn CLI | `npx shadcn@latest add https://vibefather.ai/r/terminal-json-api-trace-inspector.json` |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Claude Code |
| Access | Pro — brief, stack and variables are public; [full prompt & source with VibeFather Pro](https://vibefather.ai/components/terminal-json-api-trace-inspector?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/components/terminal-json-api-trace-inspector?case=0371380a-f04b-4638-8300-36289c29bf76&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/terminal-json-api-trace-inspector/0371380a-f04b-4638-8300-36289c29bf76/shot_desktop.d0ac1de56e.webp" width="100%" alt="Terminal JSON &amp; API Trace Inspector — Edge gateway API trace, built by Claude Opus 5.6 in Claude Code"></a><br>
<b>Edge gateway API trace</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Claude Code · <a href="https://vibefather.ai/components/terminal-json-api-trace-inspector?case=0371380a-f04b-4638-8300-36289c29bf76&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Console / Platform Name | Kestrel Edge |
| `[ENDPOINT_PATH]` | Sample API Endpoint Path | /v2/edge/dispatch |
| `[TRACE_ID]` | Sample Trace Identifier | trc_9f4c82b1e0a7 |
| `[EDGE_REGION]` | Edge PoP Region Code | sjc-edge-02 |
| `[AUDIENCE]` | Target Developer Audience | Backend engineers and developer tools teams |

## How to use it

1. Install via your Pro `@vibefather` shadcn Registry or get the full prompt on the [component page](https://vibefather.ai/components/terminal-json-api-trace-inspector?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto).
2. Replace the `[VARIABLES]` with your own brand, labels and palette.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent to adapt to React, Vue, Svelte or plain HTML. [DESIGN.md](DESIGN.md) holds the standalone tokens.

## Make it yours

- A webhook debugger for a payments API: set [BRAND] and [ENDPOINT_PATH] to the webhook route, replace the payload with a delivery event and keep the copy JSONPath pills for support tickets.
- An internal observability console for a backend team: set [EDGE_REGION] to your PoP codes, load a real gateway trace and adjust the spring stiffness in the corner controls to match your tool's feel.
- A documentation demo for an API sandbox: point [ENDPOINT_PATH] at a public endpoint, shorten the sample trace to a single response body and keep the filter input for readers searching for a field.
- A portfolio piece for a developer tools designer: keep the obsidian finish, swap the payload for your own edge trace and use the Copy TSX drawer to drop the inspector into a case study page.

## FAQ

### What is included in the Terminal JSON & API Trace Inspector template?
The Terminal JSON & API Trace Inspector template is a single-page developer UI component. It includes a collapsible JSON tree with spring-animated node folding, semantic syntax highlighting, HTTP method and status pills, a live filter and highlight input with a match counter, click-to-copy JSONPath pills on row hover or focus, and inline millisecond span bars. A collapsed corner pill opens finish, preset and spring controls plus a one-click Copy TSX drawer.

### How do I replace the sample edge API trace with my own payload?
Open the content file that holds the fictional edge API trace and swap the sample payload for your own JSON, keeping the same nested shape so the two-level expansion, span bars and JSONPath pills still work. Update [BRAND], [ENDPOINT_PATH], [TRACE_ID] and [EDGE_REGION] to your platform name, route, trace ID and region code, then rebuild.

### Can I use the Terminal JSON & API Trace Inspector template for a client project?
The Terminal JSON & API Trace Inspector template is a Pro template, so commercial and client use is covered by Pro membership. The brief, stack and variables are public, while the full prompt and the demo source code come with Pro. Free templates on VibeFather are limited to personal, non-commercial use under CC BY-NC 4.0.

### How does the live filter and JSONPath copy work in the trace inspector?
The filter input in the console header narrows the tree as you type, matching key names, primitive values or JSONPath substrings. Matching branches auto-expand, matched characters glow amber and a monospace counter shows the hit count. Hovering or focusing any row reveals an inline JSONPath pill that copies the exact path, such as $.spans[1].duration_ms, with instant confirmation.

### What should I change first to make the trace inspector match my own developer tool?
Start with the four variables: set [BRAND] to your platform name, [ENDPOINT_PATH] to a real route, [TRACE_ID] and [EDGE_REGION] to values your users would recognize. Then replace the fictional payload with a representative trace so the span bars and expanded levels look familiar, and pick a console finish from the corner pill, such as deep obsidian, midnight slate, phosphor CRT or daylight console.

### How do I install or reuse the Terminal JSON & API Trace Inspector UI component in my project?
Run npx shadcn@latest add https://vibefather.ai/r/terminal-json-api-trace-inspector.json for direct React + Tailwind integration, or copy the full Pro prompt (npx vibefather add terminal-json-api-trace-inspector) and replace [BRAND], [ENDPOINT_PATH], [TRACE_ID] and [EDGE_REGION] inside Claude Code, Cursor, or Codex.

### Does Terminal JSON & API Trace Inspector work with Vue, Svelte, Ant Design, or non-shadcn apps?
Yes. Alongside React/Tailwind source and shadcn Registry JSON, Terminal JSON & API Trace Inspector includes a framework-agnostic prompt and Google Labs DESIGN.md tokens so any AI coding agent can adapt the exact physics, surfaces, and states to your stack.

### Is the Terminal JSON & API Trace Inspector component free or Pro?
You can play with the live Terminal JSON & API Trace Inspector demo and copy its DESIGN.md for free. The complete prompt, downloadable source code, private shadcn Registry access, and commercial client-delivery license come with VibeFather Pro.

---

[← All assets](../../README.md) · [All UI components](../README.md) · [Terminal JSON & API Trace Inspector on VibeFather](https://vibefather.ai/components/terminal-json-api-trace-inspector?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
