# Spatial File Tree Breadcrumb Bar

> Spatial workspace breadcrumb bar with expandable folder tree, inline rename, quick-jump, and TSX.

<a href="https://vibefather.ai/templates/spatial-file-tree-breadcrumb-bar?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/spatial-file-tree-breadcrumb-bar/d57171ca-e303-47c2-867c-d633a333e46e/webp.c68159877b.webp" width="100%" alt="Spatial File Tree Breadcrumb Bar — Interactive Breadcrumb &amp; Folder Tree Bar built by Claude Opus 5.6"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/spatial-file-tree-breadcrumb-bar?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Spatial File Tree Breadcrumb Bar is a calm, tactile standalone UI component crafted for modern document studios, knowledge workspaces, and developer portals. Centered on a uniform warm-paper daylight studio canvas with zero surrounding marketing chrome, the component opens directly in its signature active state: a sleek multi-level breadcrumb rail seamlessly anchored to an expanded hierarchical folder tree popover. Visitors immediately see clickable path segments with sibling dropdown menus, color-coded file-type badges, subtle status dots, and a live active-branch highlight. Double-clicking any path segment or clicking a row's rename icon lets users rename files or folders inline with Enter to commit and Escape to cancel, while the one-click path copy button copies the live slash-delimited path with a sage confirmation pill. Pressing Command+K, Control+K, or the slash key focuses the embedded quick-jump filter bar for instant fuzzy matching and full arrow-key tree traversal. On narrow mobile viewports, intermediate breadcrumb segments collapse smoothly into an interactive ellipsis menu so the bar never overflows horizontally while retaining generous touch targets. Optional soft Web Audio API key clicks add understated mechanical tactility after the first user interaction. A minimal floating corner pill pinned to the bottom-right carries workspace presets, an audio mute toggle, and a collapsible slide-over drawer with clean copyable React and Tailwind TSX code. Every font and icon is self-hosted locally with zero external requests, and all tree data and labels live in a single content file.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) |
| Site type | [Dashboard](../../types/dashboard.md), [Docs](../../types/docs.md) |
| Style | [Calm Modular Workspace](../../styles/calm-workspace.md), [Minimal](../../styles/minimal.md) |
| Effects | Micro-interactions, Tactile Sound |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + framer-motion + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Cursor |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/spatial-file-tree-breadcrumb-bar?case=d57171ca-e303-47c2-867c-d633a333e46e&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/spatial-file-tree-breadcrumb-bar/d57171ca-e303-47c2-867c-d633a333e46e/shot_desktop.e7b4c4a113.webp" width="100%" alt="Spatial File Tree Breadcrumb Bar — Product specs workspace, built by Claude Opus 5.6 in Cursor"></a><br>
<b>Product specs workspace</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Cursor · <a href="https://vibefather.ai/templates/spatial-file-tree-breadcrumb-bar?case=d57171ca-e303-47c2-867c-d633a333e46e&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Workspace name | Cedarbase |
| `[ROOT_FOLDER]` | Primary top-level folder | Product Specs |
| `[ACTIVE_FILE]` | Initially selected file | billing-engine.mdx |
| `[PATH_PREFIX]` | Copied path root slug | cedarbase |

## How to use it

1. Copy [prompt.md](prompt.md), or run `npx vibefather add spatial-file-tree-breadcrumb-bar` in your project.
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A documentation portal for a developer-tool team: set the brand and root folder to your product, then replace the sample files with your real guides and API references.
- A cloud file manager for a design studio: point the path prefix at your workspace slug and swap the default folders for client project names and deliverable types.
- A collaborative editor prototype for a product team: keep the inline rename and quick-jump filter, and populate the tree with your own release notes and spec documents.
- A knowledge workspace for a small agency: rename the workspace to the agency, replace the file badges with your document types, and link the copied path to your internal storage.

## FAQ

### Is the Spatial File Tree Breadcrumb Bar template free to use?
The Spatial File Tree Breadcrumb Bar template is free to use for personal, non-commercial projects, and its prompt and DESIGN.md are released under CC BY-NC 4.0. Commercial or client work requires VibeFather Pro, which also gives you the full prompt and the source code of the demo. The live demo was built with Claude Opus 5.6 in Cursor.

### How do I change the folder names and files shown in the breadcrumb and tree?
All tree data and labels live in one content file, so you edit the workspace name, root folder, active file and path prefix there and the breadcrumb rail, folder tree, sibling menus and copied path all update together. The template ships with a fictional product-specs workspace as the default, and you can rewrite the sample documents and modules to match your own project.

### Does the breadcrumb bar support keyboard shortcuts and inline renaming?
The Spatial File Tree Breadcrumb Bar focuses its quick-jump filter with Command+K, Control+K or the slash key, then lets you fuzzy-match and move through the tree with arrow keys. Double-clicking a path segment or clicking a row's rename icon turns it into an inline input, Enter commits the new name across the breadcrumb and tree, and Escape cancels. A copy button copies the live slash-delimited path.

### Can I drop this breadcrumb component into my own React project?
The Spatial File Tree Breadcrumb Bar is a standalone component built with React, TypeScript and Tailwind CSS, and the demo includes a collapsible drawer with copyable TSX code. It uses Motion and lucide-react icons, with all fonts self-hosted locally and no external requests. The folder tree opens expanded by default so the active state is visible on first paint.

### What does the audio toggle do in the Spatial File Tree Breadcrumb Bar?
The Spatial File Tree Breadcrumb Bar includes optional soft key clicks generated with the browser Web Audio API, created only after your first pointer or keyboard interaction. A mute toggle in the bottom-right corner pill turns the sound off, and the same pill holds workspace presets and the code drawer. Motion also respects reduced-motion preferences, collapsing spring transitions to instant swaps.

### How do I build a spatial file tree breadcrumb bar website template with AI?
Copy the prompt from this page or run npx vibefather add spatial-file-tree-breadcrumb-bar, replace [BRAND], [ROOT_FOLDER], [ACTIVE_FILE] and [PATH_PREFIX] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the Spatial File Tree Breadcrumb Bar website template demo?
The Product specs workspace case was built by Claude Opus 5.6 in Cursor. Each build used the published prompt with nothing added.

### What tech stack and pages does the Spatial File Tree Breadcrumb Bar website template use?
Spatial File Tree Breadcrumb Bar is a single-page website template tailored for showcasing work and data & metrics, built with React, Tailwind CSS and Motion and micro-interactions and tactile sound. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the Spatial File Tree Breadcrumb Bar website template for a client or a business?
The Spatial File Tree Breadcrumb Bar website template prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the Spatial File Tree Breadcrumb Bar website template work on mobile?
Yes. Every Spatial File Tree Breadcrumb Bar build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) · [Spatial File Tree Breadcrumb Bar on VibeFather](https://vibefather.ai/templates/spatial-file-tree-breadcrumb-bar?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
