# Team Onboarding Handbook Deck

> Warm 11-slide remote onboarding deck with org directory, 30/60/90 roadmap, and persistent checklist.

<a href="https://vibefather.ai/templates/team-onboarding-handbook-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/team-onboarding-handbook-deck/98df55fd-ad5d-4e4c-87d7-af104edc0f22/webp.098d191453.webp" width="100%" alt="Team Onboarding Handbook Deck — Warm Remote Team Onboarding Web Slide Deck built by GLM-5.4 and Gemini 4 Neon"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/team-onboarding-handbook-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Team Onboarding Handbook Deck is a warm, welcoming 11-slide 16:9 browser presentation built for remote-first studios and product teams welcoming new hires. It combines editorial book-like typography (Fraunces paired with Plus Jakarta Sans and JetBrains Mono) with full presentation controls: keyboard arrow and Spacebar navigation, touch swipe support, a G-key thumbnail overview grid, an N-key presenter notes drawer with live session timer, F-key fullscreen mode, and clean @media print landscape PDF export. Across 11 thoughtfully paced slides, new teammates explore the studio welcome, mission and operating principles, a filterable interactive org and who-to-ask directory, core toolstack and async communication norms, a visual weekly rituals schedule, 30 / 60 / 90-day onboarding milestones, an interactive First-Week Checklist whose check-off progress saves persistently in localStorage, a benefits and time-off snapshot, and a curated helpful links closing slide. Anchored in warm cream (#FAF7F2) and espresso ink (#1E1B18) with sage green (#2F855A) and soft apricot (#F6AD55), it feels human and calm from the very first slide. Update the studio name, welcome headline, onboarding buddy, and headquarters label in src/content.ts.

| | |
|---|---|
| Category | [Interactive Explainers & Slides](../../README.md#interactive-explainers--slides) |
| Site type | [Slide Deck](../../types/slides.md) |
| Style | [Editorial](../../styles/editorial.md), [Minimal](../../styles/minimal.md) |
| Effects | Micro-interactions, Page Transitions |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 1 |
| Built with | <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/zcode.svg"><img src="https://vibefather.ai/icons/tools/zcode.svg" width="13" height="13" alt=""></picture> [GLM-5.4](../../models/glm-5-4.md) in ZCode, <img src="https://vibefather.ai/icons/tools/gemini.svg" width="13" height="13" alt=""> [Gemini 4 Neon](../../models/gemini-4-neon.md) in Antigravity |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/team-onboarding-handbook-deck?case=98df55fd-ad5d-4e4c-87d7-af104edc0f22&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/team-onboarding-handbook-deck/98df55fd-ad5d-4e4c-87d7-af104edc0f22/shot_desktop.d91418b78d.webp" width="100%" alt="Team Onboarding Handbook Deck — Distributed engineering guild onboarding, built by GLM-5.4 in ZCode"></a><br>
<b>Distributed engineering guild onboarding</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/zcode.svg"><img src="https://vibefather.ai/icons/tools/zcode.svg" width="12" height="12" alt=""></picture>&nbsp;GLM-5.4 in ZCode · <a href="https://vibefather.ai/templates/team-onboarding-handbook-deck?case=98df55fd-ad5d-4e4c-87d7-af104edc0f22&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/team-onboarding-handbook-deck?case=53e3d1ad-8d1d-4b15-b31d-ea5fe32a4e29&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/team-onboarding-handbook-deck/53e3d1ad-8d1d-4b15-b31d-ea5fe32a4e29/shot_desktop.ead8ac3f8c.webp" width="100%" alt="Team Onboarding Handbook Deck — Remote-first design studio handbook, built by Gemini 4 Neon in Antigravity"></a><br>
<b>Remote-first design studio handbook</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/gemini.svg" width="12" height="12" alt="">&nbsp;Gemini 4 Neon in Antigravity · <a href="https://vibefather.ai/templates/team-onboarding-handbook-deck?case=53e3d1ad-8d1d-4b15-b31d-ea5fe32a4e29&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Studio name | Hearthstone Studio |
| `[WELCOME_TITLE]` | Cover headline | Welcome Home: Your First 90 Days With Us |
| `[BUDDY_NAME]` | Onboarding host | Hannah Lin, People Lead |
| `[STUDIO_LOCATION]` | Remote footprint | Remote-First · 14 Cities |
| `[CORE_VALUE]` | Culture principle | Write it down, protect deep work, assume goodwill. |

## How to use it

1. Copy [prompt.md](prompt.md), or run `npx vibefather add team-onboarding-handbook-deck` in your project.
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A design studio hiring its first remote teammates: set [BRAND] and [BUDDY_NAME], then rewrite the four operating principles around how your team actually works.
- A distributed engineering guild: relabel the who-to-ask filters to platform, mobile and data, and replace the weekly rituals with your standup and review rhythm.
- A people operations lead at a small startup: keep the 30/60/90 milestones but swap the benefits snapshot for your stipends, holiday allowance and feedback cadence.
- A founder welcoming a single contractor: trim the org directory to the few people they will work with and point the coffee chats slide at real intro meetings.

## FAQ

### How do I change the studio name and welcome headline in the Team Onboarding Handbook Deck?
The Team Onboarding Handbook Deck keeps all copy in one content file, so you set [BRAND] to your studio name, [WELCOME_TITLE] to your cover headline, [BUDDY_NAME] to the onboarding host, [STUDIO_LOCATION] to your remote footprint and [CORE_VALUE] to your culture principle in that single place. The prompt asks you to rewrite every headline, paragraph and label that referenced the defaults, keeping the same length, tone and structure.

### What does the First-Week Checklist do and does my progress survive a page reload?
Slide 08 of the Team Onboarding Handbook Deck is an interactive First-Week Checklist with eight clickable tasks and a live completion bar. Checked items are saved in the browser's localStorage, so a new hire's progress survives reloads and they can work through the list across their first days. In the prompt you can swap the eight tasks for your own onboarding steps while keeping the progress bar and saved state.

### Can I present the onboarding deck fullscreen and export it as a PDF?
The Team Onboarding Handbook Deck is built for presenting in a browser. Arrow keys and the Spacebar move between slides, F opens fullscreen, G shows a thumbnail overview grid and N opens presenter notes with a live session timer. A print stylesheet lays the slides out in landscape, so you can save the deck as a PDF from the browser's print dialog for new hires who prefer to read it offline.

### How do I edit the org directory and the 30/60/90-day milestones for my team?
Slide 04 of the Team Onboarding Handbook Deck is a filterable who-to-ask directory with department filters for Product, Design, Engineering and Ops, and Slide 07 is a 30/60/90-day milestone view with an interactive phase selector. Both are driven by the content file, so you replace the departments, names and milestones there and the filters, cards and progression arc update to match your team.

### Is the Team Onboarding Handbook Deck free to use and can I run it for my own studio?
The Team Onboarding Handbook Deck prompt and its DESIGN.md are free for personal, non-commercial use under CC BY-NC 4.0. Commercial use, including onboarding decks for a company or a client, needs a VibeFather Pro license, which also includes the source code of the demos. You can install the template with npx vibefather add team-onboarding-handbook-deck and edit the content file for your studio.

### How do I build a team onboarding handbook deck template with AI?
Copy the prompt from this page or run npx vibefather add team-onboarding-handbook-deck, replace [BRAND], [WELCOME_TITLE], [BUDDY_NAME] and [STUDIO_LOCATION] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the Team Onboarding Handbook Deck template demo?
The Distributed engineering guild onboarding case was built by GLM-5.4 in ZCode; the Remote-first design studio handbook case was built by Gemini 4 Neon in Antigravity. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the Team Onboarding Handbook Deck template use?
Team Onboarding Handbook Deck is a single-page website template tailored for teaching & explaining and showcasing work, built with React and Tailwind CSS and micro-interactions and page transitions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the Team Onboarding Handbook Deck template for a client or a business?
The Team Onboarding Handbook Deck template prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the Team Onboarding Handbook Deck template work on mobile?
Yes. Every Team Onboarding Handbook Deck build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More Interactive Explainers & Slides](../../README.md#interactive-explainers--slides) · [Team Onboarding Handbook Deck on VibeFather](https://vibefather.ai/templates/team-onboarding-handbook-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
