# Yoga Studio Website

> Calm two-page yoga site with teacher portraits, a filterable weekly schedule, membership tiers and a booking modal.

<a href="https://vibefather.ai/templates/yoga-studio-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/yoga-studio-website/bb062395-d5bd-4c4c-ac71-7ca1530df14a/webp.fcceed2812.webp" width="100%" alt="Yoga Studio Website — Calm Yoga Studio Site built by DeepSeek V4.1 Flash and GLM-5.3"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/yoga-studio-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

A two-page website for a neighborhood yoga studio: a home page with the practice styles, an intro offer, teacher bios, membership comparison and a first-timer FAQ, and a schedule page with the full weekly class grid filterable by level and style. The default content follows an invented studio in Boulder teaching vinyasa, yin and restorative classes, but the structure suits any studio or movement space: change the brand, city, street, practice styles and founding year and every section still reads true. The home page opens on an airy photograph of the empty studio in morning light, then moves through three practice-style cards, a warm intro-offer band, four teacher cards with AI-generated teaching portraits (fictional people users swap for their own staff photos), specialties and a one-line philosophy each, a three-tier membership comparison that shows the per-class math, and a plain-spoken FAQ. The schedule page lays the week out as day columns with class cards (time, name, level pill, duration, teacher), filter chips for level and style, and a booking modal that confirms in the browser with a saved spot card — no backend, nothing submitted. The palette is warm sand and shell with deep green-grey text and a single dusty clay accent; Marcellus sets the headlines in a calm Roman serif and Mulish the body, both self-hosted. To adapt it, swap the variables and rewrite the copy in one content file; classes, teachers, tiers and hours all read from it.

| | |
|---|---|
| Category | [Local Business & Services](../../README.md#local-business--services) |
| Site type | [Landing Page](../../types/landing-page.md) |
| Style | [Minimal](../../styles/minimal.md), [Editorial](../../styles/editorial.md) |
| Effects | Scroll Animation, Micro-interactions |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + motion + lucide-react |
| Pages | 2 |
| Built with | <img src="https://vibefather.ai/icons/tools/deepseek.svg" width="13" height="13" alt=""> [DeepSeek V4.1 Flash](../../models/deepseek-v4-1-flash.md) in DeepSeek Harness, <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/zcode.svg"><img src="https://vibefather.ai/icons/tools/zcode.svg" width="13" height="13" alt=""></picture> [GLM-5.3](../../models/glm-5-3.md) in ZCode |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/yoga-studio-website?case=bb062395-d5bd-4c4c-ac71-7ca1530df14a&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/yoga-studio-website/bb062395-d5bd-4c4c-ac71-7ca1530df14a/shot_desktop.c3bbdc6e70.webp" width="100%" alt="Yoga Studio Website — Boutique yoga in Savannah, built by DeepSeek V4.1 Flash in DeepSeek Harness"></a><br>
<b>Boutique yoga in Savannah</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/deepseek.svg" width="12" height="12" alt="">&nbsp;DeepSeek V4.1 Flash in DeepSeek Harness · <a href="https://vibefather.ai/templates/yoga-studio-website?case=bb062395-d5bd-4c4c-ac71-7ca1530df14a&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/yoga-studio-website?case=79fd69b8-6438-4026-aef5-4872c68a7b8f&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/yoga-studio-website/79fd69b8-6438-4026-aef5-4872c68a7b8f/shot_desktop.7df7928071.webp" width="100%" alt="Yoga Studio Website — Neighborhood yoga in Boulder, built by GLM-5.3 in ZCode"></a><br>
<b>Neighborhood yoga in Boulder</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/zcode.svg"><img src="https://vibefather.ai/icons/tools/zcode.svg" width="12" height="12" alt=""></picture>&nbsp;GLM-5.3 in ZCode · <a href="https://vibefather.ai/templates/yoga-studio-website?case=79fd69b8-6438-4026-aef5-4872c68a7b8f&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Studio name | Stillwater Yoga |
| `[CITY]` | City | Boulder, Colorado |
| `[STREET]` | Street | Linden Court |
| `[PRACTICE]` | Practice styles | Vinyasa, Yin and Restorative |
| `[FOUNDED]` | Year opened | 2018 |

## How to use it

1. Copy [prompt.md](prompt.md), or run `npx vibefather add yoga-studio-website` in your project.
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A single-teacher studio: set BRAND to your own name, reduce the four teacher cards to one with your photo, and keep the intro offer and FAQ as they are.
- A pilates or movement space: change PRACTICE to your three class styles, rename the level pills, and rewrite the style cards in plain words about equipment and pace.
- A studio with a real booking system: keep the schedule grid and filter chips, then link each class card to your booking tool instead of the in-browser modal.
- A new studio without memberships yet: set FOUNDED to your opening year, replace the three-tier comparison with a single class-pack price, and keep the first-timer FAQ.

## FAQ

### Is there a free yoga classes website template I can build with AI?
The Yoga Studio Website template on VibeFather is free. You get the published brief, the stack and the variables, and the prompt and DESIGN.md are free for personal, non-commercial use under CC BY-NC 4.0. Commercial or client work needs Pro, which also unlocks the full prompt and the source code of the demos.

### What sections does the Yoga Studio Website template include?
The Yoga Studio Website template has two pages. The home page carries the hero photograph, three practice-style cards, an intro-offer band, four teacher cards, a three-tier membership comparison with per-class math and a first-timer FAQ. The schedule page holds the weekly class grid with filter chips for level and style, plus a booking modal that confirms in the browser.

### How do I change the studio name, city and practice styles in this template?
Set BRAND, CITY, STREET, FOUNDED and PRACTICE in the content file, then rewrite the copy around them. PRACTICE takes exactly three comma-separated style names and drives the style cards, the twenty weekly classes, the filter chips and the teacher specialties. The brand name also feeds the email address and the browser storage keys.

### Does the booking modal actually take payments or send bookings anywhere?
No. The booking modal in the Yoga Studio Website template confirms entirely in the browser and saves a spot card to local storage, so nothing is submitted to a server. It does prevent booking a class that is already full, using the capacity and seeded taken counts from the content file. You would connect a real booking system yourself.

### How do I swap the AI-generated teacher portraits for my own staff photos?
The four teacher cards use AI-generated portraits of fictional people, and every image path sits in the content file. Replace those files with your own staff photographs at the same paths and aspect ratio, then update each teacher's name, specialty and one-line philosophy. Keep the portraits in the same warm, natural light as the empty-studio hero so the page stays calm.

### How do I build a yoga studio website template with AI?
Copy the prompt from this page or run npx vibefather add yoga-studio-website, replace [BRAND], [CITY], [STREET] and [PRACTICE] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the Yoga Studio Website template demo?
The Boutique yoga in Savannah case was built by DeepSeek V4.1 Flash in DeepSeek Harness; the Neighborhood yoga in Boulder case was built by GLM-5.3 in ZCode. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the Yoga Studio Website template use?
Yoga Studio Website is a 2-page website template tailored for bookings & reservations and health, built with React, Tailwind CSS and Motion and scroll animation and micro-interactions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the Yoga Studio Website template for a client or a business?
The Yoga Studio Website template prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the Yoga Studio Website template work on mobile?
Yes. Every Yoga Studio Website build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More Local Business & Services](../../README.md#local-business--services) · [Yoga Studio Website on VibeFather](https://vibefather.ai/templates/yoga-studio-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
