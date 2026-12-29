# Preschool Website

> Single-page preschool site with programs by age, a day-in-the-life timeline, teacher portraits, tuition and tour booking.

<a href="https://vibefather.ai/templates/preschool-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/preschool-website/743f06f4-eecc-4db3-8b73-d37d38190e82/webp.3a265bb363.webp" width="100%" alt="Preschool Website — Preschool Site with Tour Booking built by DeepSeek V4.1 Flash and GLM-5.3"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/preschool-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

A single-page website for a preschool: the school's promise over a bright classroom photograph with a tour-booking CTA; three programs by age (toddlers, preschool, pre-K) with daily rhythms and ratios; a horizontal day-in-the-life timeline from arrival to pickup; three teacher profiles with AI-generated portraits (fictional people users swap for their own staff photos); a transparent tuition table by days per week; a parent FAQ answering the real questions (potty training, naps, food, separation, screen time); and a tour-booking form with day chips and a child-age select confirming client-side. The default content follows an invented neighborhood preschool, but the structure suits any early-childhood school. The look is playful calm: warm white and soft sky, a crayon-orange accent, rounded storybook headlines over a friendly sans, empty-classroom photography (never children's faces) and a drawn day-timeline. To adapt it, swap the variables and rewrite the copy in one content file.

| | |
|---|---|
| Category | [Local Business & Services](../../README.md#local-business--services) |
| Site type | [Landing Page](../../types/landing-page.md) |
| Style | [Playful](../../styles/playful.md), [Minimal](../../styles/minimal.md) |
| Effects | Scroll Animation, Micro-interactions |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + motion + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/deepseek.svg" width="13" height="13" alt=""> [DeepSeek V4.1 Flash](../../models/deepseek-v4-1-flash.md) in DeepSeek Harness, <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/zcode.svg"><img src="https://vibefather.ai/icons/tools/zcode.svg" width="13" height="13" alt=""></picture> [GLM-5.3](../../models/glm-5-3.md) in ZCode |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/preschool-website?case=743f06f4-eecc-4db3-8b73-d37d38190e82&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/preschool-website/743f06f4-eecc-4db3-8b73-d37d38190e82/shot_desktop.aa34664bb6.webp" width="100%" alt="Preschool Website — Bilingual preschool, built by DeepSeek V4.1 Flash in DeepSeek Harness"></a><br>
<b>Bilingual preschool</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/deepseek.svg" width="12" height="12" alt="">&nbsp;DeepSeek V4.1 Flash in DeepSeek Harness · <a href="https://vibefather.ai/templates/preschool-website?case=743f06f4-eecc-4db3-8b73-d37d38190e82&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/preschool-website?case=da545f0a-cfec-4343-8bb1-f6cc5427c11f&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/preschool-website/da545f0a-cfec-4343-8bb1-f6cc5427c11f/shot_desktop.77f230828e.webp" width="100%" alt="Preschool Website — Neighborhood preschool, built by GLM-5.3 in ZCode"></a><br>
<b>Neighborhood preschool</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/zcode.svg"><img src="https://vibefather.ai/icons/tools/zcode.svg" width="12" height="12" alt=""></picture>&nbsp;GLM-5.3 in ZCode · <a href="https://vibefather.ai/templates/preschool-website?case=da545f0a-cfec-4343-8bb1-f6cc5427c11f&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[SCHOOL]` | School name | Bluebird Garden Preschool |
| `[CITY]` | City | Boulder, Colorado |
| `[FOCUS]` | Focus | play-based learning with real mud |
| `[RATIO_NOTE]` | Ratio note | 1:8 in every room, 1:6 for toddlers |

## How to use it

1. Copy [prompt.md](prompt.md), or run `npx vibefather add preschool-website` in your project.
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A bilingual preschool: set SCHOOL and FOCUS to your language program, rewrite program cards and the FAQ for dual-language days, and swap in photos of your own classrooms.
- A home daycare: use SCHOOL for your provider name, shorten the day timeline to your hours, and replace the tuition table with your weekly rates by days attended.
- A Montessori or forest school: change FOCUS to your pedagogy, adjust the day timeline for outdoor blocks, and update RATIO_NOTE to your actual staff-to-child ratios.
- A parent-run co-op: keep the tour form, add co-op duties to the FAQ, and set RATIO_NOTE to explain how participating families share classroom time.

## FAQ

### Is there a free preschool website template I can build with AI?
The Preschool Website template on VibeFather is free to use. Its prompt and DESIGN.md are published under a non-commercial license, so you can build a personal or school demo without paying. Commercial or client work needs Pro, which also unlocks the full prompt and the demo source code. The page is a single-page React site with programs, a day timeline, teachers, tuition and a tour form.

### What sections does the Preschool Website template include?
The Preschool Website template is one page with a hero over a classroom photo, three programs by age with daily rhythms and ratios, a horizontal day-in-the-life timeline from arrival to pickup, three teacher profiles, a tuition table by days per week, a parent FAQ, and a tour-booking form with day chips and a child-age select. The form confirms in the browser and stores the booking locally.

### How do I adapt the Preschool Website template for my own daycare or nursery school?
Set the SCHOOL, CITY, FOCUS and RATIO_NOTE variables in the content file, then rewrite the headlines, program copy, timeline stops, teacher bios, tuition rows and FAQ answers for your school. Replace the AI-generated teacher portraits with your own staff photos and swap the empty-classroom photography for images of your rooms. The layout, colors, type and motion stay as designed, so only the words and images change.

### Does the tour-booking form on the Preschool Website template actually send bookings?
The tour-booking form on the Preschool Website template confirms client-side only. Selecting a day and child age, entering a name and phone, and submitting swaps the panel to a booked state with a sticker and an echo of the chosen day and age. Nothing is sent to a server or external service, and the booking is saved in the browser. To receive real requests, connect the form to your own email or booking service.

### What should I watch out for when using a preschool website template with AI-generated teacher photos?
The teacher portraits in the Preschool Website template are AI-generated fictional people, so swap them for real staff photos before publishing. The photography shows empty classrooms rather than children's faces, which is the safer choice for a school site. Review the parent FAQ answers, tuition figures and ratio note against your own policies, since the default content describes an invented neighborhood preschool.

### How do I build a preschool website template with AI?
Copy the prompt from this page or run npx vibefather add preschool-website, replace [SCHOOL], [CITY], [FOCUS] and [RATIO_NOTE] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the Preschool Website template demo?
The Bilingual preschool case was built by DeepSeek V4.1 Flash in DeepSeek Harness; the Neighborhood preschool case was built by GLM-5.3 in ZCode. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the Preschool Website template use?
Preschool Website is a single-page website template tailored for bookings & reservations and lead generation, built with React, Tailwind CSS and Motion and scroll animation and micro-interactions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the Preschool Website template for a client or a business?
The Preschool Website template prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the Preschool Website template work on mobile?
Yes. Every Preschool Website build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More Local Business & Services](../../README.md#local-business--services) · [Preschool Website on VibeFather](https://vibefather.ai/templates/preschool-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
