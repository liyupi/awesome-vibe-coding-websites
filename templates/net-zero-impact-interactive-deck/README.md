# Net-Zero Impact Interactive Deck

> A 12-slide 16:9 editorial climate impact deck with live Scope 1-3 explorer, circularity map, and PDF print mode.

<a href="https://vibefather.ai/templates/net-zero-impact-interactive-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/net-zero-impact-interactive-deck/b5c9abef-fd44-4104-a1ff-55e38001ea39/webp.d4d12b6509.webp" width="100%" alt="Net-Zero Impact Interactive Deck — 16:9 Interactive Climate Impact Report Deck built by Claude Opus 5.6"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/net-zero-impact-interactive-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Net-Zero Impact Interactive Deck is a 12-slide 16:9 presentation system built for sustainability teams, circular manufacturers, and climate-tech founders who want board-ready ESG reporting directly in the browser. Framed on warm editorial paper with translucent daylight control panels, deep spruce typography, and crisp hairline rules, every slide stays uncluttered and immediately scannable. Viewers can move through the deck with arrow keys, Space, Home, End, touch swipe, or a clickable bottom progress strip, open a full thumbnail grid overview with G, toggle timed speaker notes with N, enter fullscreen with F, or print a clean one-slide-per-page landscape PDF with zero browser chrome. Beyond static slides, the deck includes live data explorers built purely in SVG and React: an interactive Scope 1, 2, and 3 emissions breakdown comparing Baseline Cycle against Current Cycle, a quarterly renewable energy mix selector, a clickable material circularity flow diagram, and a regional plant-by-plant performance filter. Every brand name, facility metric, slide script, and speaker note lives in a single typed content file so teams can adapt the full 12-slide narrative in minutes.

| | |
|---|---|
| Category | [Interactive Explainers & Slides](../../README.md#interactive-explainers--slides) |
| Site type | [Slide Deck](../../types/slides.md), [Interactive Explainer](../../types/explainer.md) |
| Style | [Editorial](../../styles/editorial.md), [Minimal](../../styles/minimal.md), [Frosted Daylight Product](../../styles/frosted-daylight.md), [Warm Paper](../../styles/warm-paper.md) |
| Effects | Page Transitions, Micro-interactions |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Claude Code |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/net-zero-impact-interactive-deck?case=b5c9abef-fd44-4104-a1ff-55e38001ea39&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/net-zero-impact-interactive-deck/b5c9abef-fd44-4104-a1ff-55e38001ea39/shot_desktop.0e57ff1596.webp" width="100%" alt="Net-Zero Impact Interactive Deck — Circular manufacturing climate report, built by Claude Opus 5.6 in Claude Code"></a><br>
<b>Circular manufacturing climate report</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Claude Code · <a href="https://vibefather.ai/templates/net-zero-impact-interactive-deck?case=b5c9abef-fd44-4104-a1ff-55e38001ea39&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Organization name | VerdantLoop Works |
| `[REPORT_SUBTITLE]` | Deck subtitle | Circular Manufacturing & Net-Zero Impact Report |
| `[HEADLINE_REDUCTION]` | Headline emissions reduction | -42.6% |
| `[RENEWABLE_SHARE]` | Renewable electricity share | 88.4% |
| `[CIRCULARITY_RATE]` | Material circularity rate | 91.2% |

## How to use it

1. Copy [prompt.md](prompt.md), or run `npx vibefather add net-zero-impact-interactive-deck` in your project.
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A climate-tech startup raising a round: set the brand and subtitle to your company, replace the Scope 1-3 figures with your own abatement math, and keep the roadmap slides for the ask.
- An industrial manufacturer reporting to a board: swap the plant list for your real facilities, load your quarterly renewable mix, and print the deck as a landscape PDF for the pack.
- An ESG consultancy pitching to a prospect: rename the deck to the client's program, edit the circularity flow nodes to their material loops, and present live from the browser.
- A sustainability lead preparing an investor briefing: rewrite the speaker notes as talking points, adjust the headline reduction and circularity rate, and use the thumbnail grid to jump between chapters.

## FAQ

### Can I export the Net-Zero Impact Interactive Deck as a PDF for a board meeting?
Yes. The Net-Zero Impact Interactive Deck includes a Print PDF control and a dedicated print stylesheet that sets landscape pages and stacks all 12 slides one per page at 16:9, with the navigation chrome, thumbnail grid and speaker notes hidden. Use your browser's print dialog and choose Save as PDF; the result is a clean slide-per-page document with no browser furniture.

### How do I change the brand name, headline numbers and slide copy in the Net-Zero Impact Interactive Deck?
Every brand name, facility metric, slide script and speaker note in the Net-Zero Impact Interactive Deck lives in one typed content file. Swap the organization name, report subtitle, headline emissions reduction, renewable electricity share and material circularity rate first, then rewrite the slide headlines and paragraphs so they match your own figures instead of the sample circular manufacturing data.

### What interactive charts are built into the Net-Zero Impact Interactive Deck?
The Net-Zero Impact Interactive Deck draws its visuals in SVG and React with no external images. It includes a Scope 1, 2 and 3 emissions breakdown comparing Baseline Cycle against Current Cycle, a quarterly renewable energy mix selector, a clickable material circularity flow diagram, and a regional plant-by-plant performance filter. Each explorer updates in place while you stay on the slide stage.

### How do the keyboard shortcuts and speaker notes work during a live presentation?
The Net-Zero Impact Interactive Deck navigates with the arrow keys, Space, Home and End, or by clicking the progress strip at the bottom. Press G for a thumbnail grid overview, N for slide-specific speaker notes with a play, pause and reset elapsed timer, and F for fullscreen. Escape closes any open overlay, and touch swipe moves between slides on a phone.

### Is the Net-Zero Impact Interactive Deck free to use, and what do I need for commercial work?
The Net-Zero Impact Interactive Deck prompt and its design notes are free for personal, non-commercial use under CC BY-NC 4.0. Commercial or client work, including agency ESG reporting, needs VibeFather Pro, which also unlocks the full prompt and the source code of the demo built with Claude Code.

### How do I build a Net-Zero impact interactive deck template with AI?
Copy the prompt from this page or run npx vibefather add net-zero-impact-interactive-deck, replace [BRAND], [REPORT_SUBTITLE], [HEADLINE_REDUCTION] and [RENEWABLE_SHARE] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the Net-Zero Impact Interactive Deck template demo?
The Circular manufacturing climate report case was built by Claude Opus 5.6 in Claude Code. Each build used the published prompt with nothing added.

### What tech stack and pages does the Net-Zero Impact Interactive Deck template use?
Net-Zero Impact Interactive Deck is a single-page website template tailored for data & metrics and fundraising & pitches, built with React and Tailwind CSS and page transitions and micro-interactions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the Net-Zero Impact Interactive Deck template for a client or a business?
The Net-Zero Impact Interactive Deck template prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the Net-Zero Impact Interactive Deck template work on mobile?
Yes. Every Net-Zero Impact Interactive Deck build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More Interactive Explainers & Slides](../../README.md#interactive-explainers--slides) · [Net-Zero Impact Interactive Deck on VibeFather](https://vibefather.ai/templates/net-zero-impact-interactive-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
