# Summer Camp Website

> Paper-cut lake-camp charm: age-group programs, a week-at-camp schedule, and sign-ups saved in the browser.

<a href="https://vibefather.ai/templates/summer-camp-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/summer-camp-website/4c490712-1ad0-4ced-8c87-75dd90cab9ac/webp.07934cefe0.webp" width="100%" alt="Summer Camp Website — Summer Camp with Week Schedule built by DeepSeek V4.1 Flash and GLM-5.3"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/summer-camp-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Summer Camp Website is a hand-crafted site for a fictional lakeside sleepaway camp, made for camp directors and program coordinators who need warmth and reassurance on one page. The hero is a layered paper-cut scene drawn entirely in SVG — a cut sun, blue hill bands, a dock with canoes, pines, an A-frame cabin and tents — with each layer drifting on its own slow loop. Cream craft paper, sun-yellow and lake-blue accents, rounded Baloo 2 type and a static grain overlay carry the hand-made feel through the whole page. Content does the reassuring: programs split into three age bands with activity chips, a Monday-to-Sunday week-at-camp strip with an everyday rhythm bar, cabin cards and a plainly written safety list, an illustrated staff row, and a session-labeled fees table. Three real-camp photographs in one warm golden-hour grade hang like taped prints, proving the place exists; people appear only as illustrated avatars. The registration form saves to the browser through localStorage and says so in plain words — no backend, no emails, no payments. Parents get honest FAQ answers, kids get a week that sounds worth packing for. Adaptation runs through four variables — camp name, focus, age range and session length — with every list kept in one content file. The alternate case reworks the template for a farm day camp, showing how the same paper-craft system absorbs a different program without losing its shape. Motion stays gentle throughout — drifting paper layers, soft reveals and chip pops — and everything calms under prefers-reduced-motion while the page holds cleanly from a 1440px desktop down to a 390px phone.

| | |
|---|---|
| Category | [Local Business & Services](../../README.md#local-business--services) |
| Site type | [Landing Page](../../types/landing-page.md) |
| Style | [Playful](../../styles/playful.md), [Hand-drawn](../../styles/hand-drawn.md) |
| Effects | Parallax, Scroll Animation, Micro-interactions |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + motion + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/deepseek.svg" width="13" height="13" alt=""> [DeepSeek V4.1 Flash](../../models/deepseek-v4-1-flash.md) in DeepSeek Harness, <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/zcode.svg"><img src="https://vibefather.ai/icons/tools/zcode.svg" width="13" height="13" alt=""></picture> [GLM-5.3](../../models/glm-5-3.md) in ZCode |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/summer-camp-website?case=4c490712-1ad0-4ced-8c87-75dd90cab9ac&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/summer-camp-website/4c490712-1ad0-4ced-8c87-75dd90cab9ac/shot_desktop.27912e09ff.webp" width="100%" alt="Summer Camp Website — Farm day camp, built by DeepSeek V4.1 Flash in DeepSeek Harness"></a><br>
<b>Farm day camp</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/deepseek.svg" width="12" height="12" alt="">&nbsp;DeepSeek V4.1 Flash in DeepSeek Harness · <a href="https://vibefather.ai/templates/summer-camp-website?case=4c490712-1ad0-4ced-8c87-75dd90cab9ac&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/summer-camp-website?case=550093fc-fe7e-4242-9ca5-0e3b797427b6&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/summer-camp-website/550093fc-fe7e-4242-9ca5-0e3b797427b6/shot_desktop.bd2a310f67.webp" width="100%" alt="Summer Camp Website — Lakeside sleepaway camp, built by GLM-5.3 in ZCode"></a><br>
<b>Lakeside sleepaway camp</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/zcode.svg"><img src="https://vibefather.ai/icons/tools/zcode.svg" width="12" height="12" alt=""></picture>&nbsp;GLM-5.3 in ZCode · <a href="https://vibefather.ai/templates/summer-camp-website?case=550093fc-fe7e-4242-9ca5-0e3b797427b6&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Camp name | Camp Bluejay |
| `[CAMP_FOCUS]` | Camp focus | canoeing, forest crafts and campfire cooking |
| `[AGE_RANGE]` | Age range | 7 to 14 |
| `[SESSION_LENGTH]` | Session length | one week |

## How to use it

1. Copy [prompt.md](prompt.md), or run `npx vibefather add summer-camp-website` in your project.
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A farm day camp: set BRAND to your farm name, rewrite CAMP_FOCUS around animals, garden beds and harvest cooking, and swap the lake activities in the program chips for farm chores and barn crafts.
- A nature preschool or forest school: set AGE_RANGE to your youngest group, shorten SESSION_LENGTH to half days, and rewrite the safety cards to cover outdoor supervision and pick-up routines.
- A music or arts summer program: keep the paper-cut hero but rewrite CAMP_FOCUS around instruments, rehearsal and a final showcase, and relabel the week strip with practice, workshop and performance days.
- A youth sports camp: set CAMP_FOCUS to your sport, replace the water and land activity chips with drills and match days, and rewrite the fees table by session length for each age band.

## FAQ

### What comes with the free Summer Camp Website template?
The Summer Camp Website template is a free single-page site for a lakeside sleepaway camp. You get the full prompt, the DESIGN.md and the live demos built from it. The prompt covers the layered paper-cut hero, age-band programs, a Monday-to-Sunday week strip, cabin and safety cards, an illustrated staff row, a session-labeled fees table and a registration form that saves to the browser. The prompt and DESIGN.md are free for personal, non-commercial use; commercial or client work needs Pro.

### How does the registration form work if there is no backend?
The registration form on the Summer Camp Website saves each sign-up in the visitor's own browser through localStorage under the camp-registration key, and the page says so in plain words. There is no backend, no email sending and no payment step. To take real bookings you would connect the form to your own form service or booking system after generating the site, or treat it as a demo request form.

### What do the four variables change on this camp template?
The Summer Camp Website template runs on four variables: BRAND sets the camp name in the wordmark, copy, fees and footer; CAMP_FOCUS sets what camp days are built around and drives the program lists, week schedule and hero subline; AGE_RANGE sets the campers' ages that the three program bands split between them; and SESSION_LENGTH names and prices sessions by length, never by calendar dates. Every list lives in one content file so you can swap copy without touching layout.

### Can the Summer Camp Website template be reworked for a farm day camp or another program?
Yes. The Summer Camp Website template's alternate demo is a farm day camp built from the same prompt by DeepSeek V4.1 Flash in DeepSeek Harness, showing how the paper-cut system absorbs a different program without losing its shape. Set BRAND to the camp name, rewrite CAMP_FOCUS around farm days, adjust AGE_RANGE and SESSION_LENGTH, then rewrite the programs, week strip, cabins, staff, fees and FAQs to match. Colors, type and motion stay as described.

### What should I change first after generating the Summer Camp Website?
After generating the Summer Camp Website, start with the four variables: set BRAND to your camp name, rewrite CAMP_FOCUS around your actual activities, confirm AGE_RANGE and set SESSION_LENGTH. Then rewrite the three age-band programs with your real activity chips, the Monday-to-Sunday week strip, the cabin and safety cards, the staff row, the fees table and the FAQs. Replace the three camp photographs with your own golden-hour shots and point the registration form at your booking process.

### How do I build a summer camp website template with AI?
Copy the prompt from this page or run npx vibefather add summer-camp-website, replace [BRAND], [CAMP_FOCUS], [AGE_RANGE] and [SESSION_LENGTH] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the Summer Camp Website template demo?
The Farm day camp case was built by DeepSeek V4.1 Flash in DeepSeek Harness; the Lakeside sleepaway camp case was built by GLM-5.3 in ZCode. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the Summer Camp Website template use?
Summer Camp Website is a single-page website template tailored for bookings & reservations and education, built with React, Tailwind CSS and Motion and parallax, scroll animation and micro-interactions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the Summer Camp Website template for a client or a business?
The Summer Camp Website template prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the Summer Camp Website template work on mobile?
Yes. Every Summer Camp Website build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More Local Business & Services](../../README.md#local-business--services) · [Summer Camp Website on VibeFather](https://vibefather.ai/templates/summer-camp-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
