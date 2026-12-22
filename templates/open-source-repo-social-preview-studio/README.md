# Open Source Repo Social Preview Studio <sup>PRO</sup>

> Offline 1280x640 Open Graph repository banner studio with 6 dev themes, SVG emblems, live unfurl mockup, and 2x Canvas PNG export.

<a href="https://vibefather.ai/templates/open-source-repo-social-preview-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/open-source-repo-social-preview-studio/2defd421-4f52-4b08-a822-c0532345702d/webp.90539c5459.webp" width="100%" alt="Open Source Repo Social Preview Studio — Offline 2x PNG Open Source Repo Banner Lab built by Gemini 4 Neon"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/open-source-repo-social-preview-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

An offline-first Open Graph repository social preview card and release banner designer built for open-source maintainers and developer tool makers. Pair a streamlined live editor (repo owner/name, tagline, CLI install snippet, stars/license/version/language badges, 8 crisp geometric SVG emblems, and 6 signature developer aesthetics) with an exact 2:1 (1280x640) live canvas stage, a social link-unfurl crop preview mode, genuine client-side 2x retina (2560x1280) HTML5 Canvas PNG export, Print-to-PDF support, and localStorage autosave.

| | |
|---|---|
| Category | [More Landing Pages](../../README.md#more-landing-pages) |
| Site type | [Visual Generator](../../types/visual-asset.md) |
| Style | [Minimal](../../styles/minimal.md), [Dark Tech](../../styles/dark-tech.md), [Editorial](../../styles/editorial.md) |
| Effects | PNG Export, Live Preview, Local Storage |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/gemini.svg" width="13" height="13" alt=""> [Gemini 4 Neon](../../models/gemini-4-neon.md) in Antigravity |
| Access | Pro — brief, stack and variables are public; [full prompt with VibeFather Pro](https://vibefather.ai/templates/open-source-repo-social-preview-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/open-source-repo-social-preview-studio?case=2defd421-4f52-4b08-a822-c0532345702d&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/open-source-repo-social-preview-studio/2defd421-4f52-4b08-a822-c0532345702d/shot_desktop.9f771f3771.webp" width="100%" alt="Open Source Repo Social Preview Studio — RepoCard — Open Graph Banner Maker, built by Gemini 4 Neon in Antigravity"></a><br>
<b>RepoCard — Open Graph Banner Maker</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/gemini.svg" width="12" height="12" alt="">&nbsp;Gemini 4 Neon in Antigravity · <a href="https://vibefather.ai/templates/open-source-repo-social-preview-studio?case=2defd421-4f52-4b08-a822-c0532345702d&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Studio tool name | RepoCard |
| `[REPO_OWNER]` | Repository org/owner slug | vektor-oss |
| `[REPO_NAME]` | Repository package name | stream-kv |
| `[REPO_TAGLINE]` | Concise 1-line project description | Embedded transactional key-value store with zero-allocation snapshots in pure TypeScript. |
| `[INSTALL_CMD]` | Package install snippet | npm i @vektor/stream-kv |

## How to use it

1. Get the full prompt on the [template page](https://vibefather.ai/templates/open-source-repo-social-preview-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) (VibeFather Pro), or read the public part in [prompt.md](prompt.md).
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- An indie library author: set [REPO_OWNER] and [REPO_NAME] to your package, swap [INSTALL_CMD] for your install line, and pick the emblem that matches your logo.
- A DevRel team shipping a release: keep the studio as is, change [REPO_TAGLINE] to the release headline and add version and license badges for the announcement card.
- A developer tool startup: rename [BRAND] to your product, use the editorial theme for a launch banner, and export the 2x PNG for docs and social posts.
- A maintainer running several repos: save a draft per project in localStorage, switch themes per repo, and export each 1280x640 card without rebuilding the site.

## FAQ

### Can I use the Open Source Repo Social Preview Studio template for client or commercial work?
Commercial and client use of the Open Source Repo Social Preview Studio template needs a Pro membership. Pro templates show the brief, stack and variables publicly, and the full prompt plus the demo source code come with Pro. The generated banners themselves are just PNGs you export from your own browser, so you can use them wherever your project needs a social preview.

### How does the Open Source Repo Social Preview Studio export a 1280x640 PNG without a server?
The Open Source Repo Social Preview Studio renders your card on an HTML5 Canvas in the browser and downloads a real .png through canvas.toBlob(). Export runs at 2x retina (2560x1280) or 1x Open Graph (1280x640), and fonts are bundled locally so the canvas text exports cleanly. There is no backend, no headless screenshot server and no external API call.

### What can I customize on the repository card before exporting it?
The Open Source Repo Social Preview Studio lets you set the repo owner, repo name, tagline and CLI install snippet, then pick from 8 geometric SVG emblems, 6 developer themes, and star, license, version and language badges. A live unfurl mockup shows how the card crops in a social link preview, and drafts autosave to localStorage so you can come back to a card later.

### What should I change first to make this template my own social preview tool?
Start with the variables: set [BRAND] to your studio name, then replace [REPO_OWNER], [REPO_NAME], [REPO_TAGLINE] and [INSTALL_CMD] with your own repository so the starter card is yours. The prompt keeps all copy in one content file, so you can rewrite the headline, labels and sample data there without touching the layout, themes or export code.

### Can Claude Code or Cursor build this Open Graph banner studio from the prompt?
Yes. The published prompt is written for AI coding agents such as Claude Code, Codex, Cursor, GitHub Copilot, Windsurf and Gemini CLI, and the live demo on this page was built in Antigravity with Gemini 4 Neon. You paste the prompt into your agent, fill in the variables, and it produces a Vite, React and Tailwind CSS project you can build to static files.

### How do I build an open source repo social preview studio website template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add open-source-repo-social-preview-studio, replace [BRAND], [REPO_OWNER], [REPO_NAME] and [REPO_TAGLINE] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the Open Source Repo Social Preview Studio website template demo?
The RepoCard — Open Graph Banner Maker case was built by Gemini 4 Neon in Antigravity. Each build used the published prompt with nothing added.

### What tech stack and pages does the Open Source Repo Social Preview Studio website template use?
Open Source Repo Social Preview Studio is a single-page website template tailored for open source and og image, built with React, Tailwind CSS and Vite and png export, live preview and local storage. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the Open Source Repo Social Preview Studio website template free to use?
Open Source Repo Social Preview Studio is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the Open Source Repo Social Preview Studio website template work on mobile?
Yes. Every Open Source Repo Social Preview Studio build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More More Landing Pages](../../README.md#more-landing-pages) · [Open Source Repo Social Preview Studio on VibeFather](https://vibefather.ai/templates/open-source-repo-social-preview-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
