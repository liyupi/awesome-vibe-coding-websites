# Database Schema ER Diagram Whiteboard <sup>PRO</sup>

> Interactive SQL ER diagram whiteboard with draggable table nodes, dynamic SVG Crow's-Foot links, live PostgreSQL DDL, and export.

<a href="https://vibefather.ai/templates/database-schema-er-diagram-whiteboard?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/database-schema-er-diagram-whiteboard/bc63bd25-432a-449e-8a85-330c2fe6b1dd/webp.aba3fad697.webp" width="100%" alt="Database Schema ER Diagram Whiteboard — Interactive SQL Schema ER Diagram Whiteboard built by MiniMax M4 and Gemini 4 Neon"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/database-schema-er-diagram-whiteboard?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

A visual PostgreSQL database schema and entity-relationship diagramming workbench built for backend engineers and systems architects. Drag table nodes freely across a crisp dark blueprint dot-grid canvas while dynamic SVG Crow's-Foot foreign-key connectors recalculate in real time, edit columns, data types, PK/FK/NOT NULL constraints inline, switch between 3 realistic starter schemas (SaaS Billing, E-Commerce Orders, Collaborative Docs), watch clean PostgreSQL CREATE TABLE DDL regenerate instantaneously, and download local .sql or .svg files with localStorage persistence.

| | |
|---|---|
| Category | [More Landing Pages](../../README.md#more-landing-pages) |
| Site type | [WebApp SaaS](../../types/webapp-saas.md) |
| Style | [Dark Tech](../../styles/dark-tech.md), [Studio](../../styles/studio.md), [Minimal](../../styles/minimal.md) |
| Effects | Interactive Diagram, Drag Drop, Local Storage |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/minimax.svg" width="13" height="13" alt=""> [MiniMax M4](../../models/minimax-m4.md) in MiniMax Code, <img src="https://vibefather.ai/icons/tools/gemini.svg" width="13" height="13" alt=""> [Gemini 4 Neon](../../models/gemini-4-neon.md) in Antigravity |
| Access | Pro — brief, stack and variables are public; [full prompt with VibeFather Pro](https://vibefather.ai/templates/database-schema-er-diagram-whiteboard?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/database-schema-er-diagram-whiteboard?case=bc63bd25-432a-449e-8a85-330c2fe6b1dd&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/database-schema-er-diagram-whiteboard/bc63bd25-432a-449e-8a85-330c2fe6b1dd/shot_desktop.2aba5fd555.webp" width="100%" alt="Database Schema ER Diagram Whiteboard — TableCraft — Relational Data Architect, built by MiniMax M4 in MiniMax Code"></a><br>
<b>TableCraft — Relational Data Architect</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/minimax.svg" width="12" height="12" alt="">&nbsp;MiniMax M4 in MiniMax Code · <a href="https://vibefather.ai/templates/database-schema-er-diagram-whiteboard?case=bc63bd25-432a-449e-8a85-330c2fe6b1dd&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/database-schema-er-diagram-whiteboard?case=154927bf-c46e-40df-8436-800200a42d1e&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/database-schema-er-diagram-whiteboard/154927bf-c46e-40df-8436-800200a42d1e/shot_desktop.142d1a2cc2.webp" width="100%" alt="Database Schema ER Diagram Whiteboard — SchemaForge — Visual PostgreSQL Modeler, built by Gemini 4 Neon in Antigravity"></a><br>
<b>SchemaForge — Visual PostgreSQL Modeler</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/gemini.svg" width="12" height="12" alt="">&nbsp;Gemini 4 Neon in Antigravity · <a href="https://vibefather.ai/templates/database-schema-er-diagram-whiteboard?case=154927bf-c46e-40df-8436-800200a42d1e&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Schema workbench name | SchemaForge |
| `[SCHEMA_NAME]` | Active schema namespace | saas_billing_core |
| `[STARTER_PRESET]` | Default loaded schema preset | SaaS Billing |
| `[ENGINE_BADGE]` | SQL dialect pill | PostgreSQL 16 · DDL |
| `[EXPORT_PREFIX]` | Downloaded file name stem | schemaforge_ddl |

## How to use it

1. Get the full prompt on the [template page](https://vibefather.ai/templates/database-schema-er-diagram-whiteboard?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) (VibeFather Pro), or read the public part in [prompt.md](prompt.md).
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A platform team documenting its billing database: set SCHEMA_NAME to your billing namespace, load the SaaS Billing preset and rename tables to match your subscriptions and invoices.
- A backend engineer preparing a migration: start from the E-Commerce Orders preset, edit columns and types to match the target schema, then download the .sql file for review.
- A database architect running a design session: set BRAND to the team name, arrange the Collaborative Docs preset live on screen and export the .svg diagram for the meeting notes.
- A developer tooling vendor: set EXPORT_PREFIX to your product slug so downloaded .sql and .svg files carry your file naming, and point BRAND and ENGINE_BADGE at your product.

## FAQ

### How do I change the starter schema or database name in the Database Schema ER Diagram Whiteboard?
Set STARTER_PRESET to SaaS Billing, E-Commerce Orders or Collaborative Docs to choose which schema loads first, and set SCHEMA_NAME to the namespace you want shown in the header and the SQL comments. ENGINE_BADGE controls the dialect pill in the toolbar. The template ships with three 5-to-6-table starter schemas, and you can edit tables and columns after loading.

### Can I export the ER diagram as SQL or an image file?
The Database Schema ER Diagram Whiteboard template regenerates PostgreSQL CREATE TABLE DDL as you edit and lets you download it as a .sql file, plus the diagram as an .svg file. Both downloads use the EXPORT_PREFIX variable as the file name stem, defaulting to schemaforge_ddl. The exports run in the browser through Blob URLs, with no backend or external API involved.

### Does the Database Schema ER Diagram Whiteboard save my tables between visits?
The Database Schema ER Diagram Whiteboard template keeps your work in localStorage, so the tables, columns and positions you arrange are still there when you reopen the page in the same browser. Nothing is sent to a server. Clearing browser storage for the site resets the workbench to the starter preset you configured with STARTER_PRESET.

### What is included in the Pro prompt for the Database Schema ER Diagram Whiteboard?
Pro members get the full prompt for the Database Schema ER Diagram Whiteboard template and the source code of its demos, while the brief, stack and variables are public. The prompt covers the Vite and React setup, the DDL serializer and SVG exporter, the three starter schemas and the localStorage layer. Commercial and client use of the template requires Pro.

### How do the foreign-key connectors work when I drag a table around the canvas?
The Database Schema ER Diagram Whiteboard template draws foreign-key relationships as SVG Crow's-Foot connectors that recalculate in real time as you move a table node across the dot-grid canvas. Column rows carry PK, FK and NOT NULL markers, so the connector follows the column you linked. You edit columns and data types inline on each table card, and the generated PostgreSQL DDL updates immediately.

### How do I build a database schema ER diagram whiteboard website template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add database-schema-er-diagram-whiteboard, replace [BRAND], [SCHEMA_NAME], [STARTER_PRESET] and [ENGINE_BADGE] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the Database Schema ER Diagram Whiteboard website template demo?
The TableCraft — Relational Data Architect case was built by MiniMax M4 in MiniMax Code; the SchemaForge — Visual PostgreSQL Modeler case was built by Gemini 4 Neon in Antigravity. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the Database Schema ER Diagram Whiteboard website template use?
Database Schema ER Diagram Whiteboard is a single-page website template tailored for devtools and database design, built with React, Tailwind CSS and Vite and interactive diagram, drag drop and local storage. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the Database Schema ER Diagram Whiteboard website template free to use?
Database Schema ER Diagram Whiteboard is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the Database Schema ER Diagram Whiteboard website template work on mobile?
Yes. Every Database Schema ER Diagram Whiteboard build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More More Landing Pages](../../README.md#more-landing-pages) · [Database Schema ER Diagram Whiteboard on VibeFather](https://vibefather.ai/templates/database-schema-er-diagram-whiteboard?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
