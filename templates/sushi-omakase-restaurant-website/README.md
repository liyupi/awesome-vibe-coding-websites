# Sushi Omakase Restaurant Website

> A dark, quiet-luxury omakase counter site with scroll-served courses and a seat-picker diagram.

<a href="https://vibefather.ai/templates/sushi-omakase-restaurant-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/sushi-omakase-restaurant-website/a2aa2a3b-9d85-47e7-a73b-a3109c0095ab/webp.082863201f.webp" width="100%" alt="Sushi Omakase Restaurant Website — Dark Omakase Restaurant Site with Scroll Menu built by DeepSeek V4.1 Flash and GLM-5.3"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/sushi-omakase-restaurant-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

A single-page site for a high-end sushi counter, built around one idea: luxury that stays quiet. The page opens on a full-bleed macro photograph of nigiri on dark lacquered cedar, lit by a single warm lamp, with the headline set into the shadow. Below it come the house philosophy, the season's eight courses, the chef's story, an interactive counter-seat reservation, and the practical details of finding the door. The seasonal menu is the centerpiece: each course reveals itself as you scroll, one dish at a time, while a thin progress rail fills amber as the meal moves forward. The reservation section replaces a booking form with a diagram of the eight-seat counter: pick a date from the next seven days, choose the 17:30 or 20:00 seating, and click a seat; a quiet inline confirmation closes the loop. Everything ships as static files with no backend, so the picker is pure interface. Design-wise the template commits to lacquer black, charred surfaces, cedar hairlines and one muted amber accent, with Cormorant Garamond display type over Karla text. Motion is deliberately slow: smooth scrolling, gentle parallax on the photography, and 750ms reveals that honor prefers-reduced-motion. There are no white cards, no pill buttons and no gradients; structure comes from hairlines, whitespace and type on the lacquer ground. It suits any tasting-counter business: sushi, kaiseki, tempura, a wine or whisky flight bar, a cupping room. Swap brand, chef, price and seat count in one content file, replace the six photographs with your own shoot, and the design holds; the second demo case rebuilds the same layout as a coffee cupping counter to prove it.

| | |
|---|---|
| Category | [Restaurants, Hotels & Travel](../../README.md#restaurants-hotels--travel) |
| Site type | [Restaurant](../../types/restaurant.md) |
| Style | [Dark](../../styles/dark.md), [Luxury](../../styles/luxury.md), [Editorial](../../styles/editorial.md) |
| Effects | Scroll Animation, Parallax, Micro-interactions |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lenis + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/deepseek.svg" width="13" height="13" alt=""> [DeepSeek V4.1 Flash](../../models/deepseek-v4-1-flash.md) in DeepSeek Harness, <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/zcode.svg"><img src="https://vibefather.ai/icons/tools/zcode.svg" width="13" height="13" alt=""></picture> [GLM-5.3](../../models/glm-5-3.md) in ZCode |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/sushi-omakase-restaurant-website?case=a2aa2a3b-9d85-47e7-a73b-a3109c0095ab&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/sushi-omakase-restaurant-website/a2aa2a3b-9d85-47e7-a73b-a3109c0095ab/shot_desktop.2e00fb218e.webp" width="100%" alt="Sushi Omakase Restaurant Website — Coffee cupping room, built by DeepSeek V4.1 Flash in DeepSeek Harness"></a><br>
<b>Coffee cupping room</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/deepseek.svg" width="12" height="12" alt="">&nbsp;DeepSeek V4.1 Flash in DeepSeek Harness · <a href="https://vibefather.ai/templates/sushi-omakase-restaurant-website?case=a2aa2a3b-9d85-47e7-a73b-a3109c0095ab&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/sushi-omakase-restaurant-website?case=d7a34626-11e3-4939-b7a6-4095c4af279e&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/sushi-omakase-restaurant-website/d7a34626-11e3-4939-b7a6-4095c4af279e/shot_desktop.507511a2d2.webp" width="100%" alt="Sushi Omakase Restaurant Website — Omakase counter, built by GLM-5.3 in ZCode"></a><br>
<b>Omakase counter</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/zcode.svg"><img src="https://vibefather.ai/icons/tools/zcode.svg" width="12" height="12" alt=""></picture>&nbsp;GLM-5.3 in ZCode · <a href="https://vibefather.ai/templates/sushi-omakase-restaurant-website?case=d7a34626-11e3-4939-b7a6-4095c4af279e&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Restaurant name | Kurosumi |
| `[CONCEPT]` | Menu concept | seasonal omakase |
| `[PRICE]` | Tasting price | $185 per guest |
| `[SEATS]` | Counter seats | 8 |
| `[CHEF]` | Chef name | Ren Ishida |

## How to use it

1. Copy [prompt.md](prompt.md), or run `npx vibefather add sushi-omakase-restaurant-website` in your project.
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A kaiseki or tempura counter: set [BRAND] and [CHEF] to your house, rewrite the eight courses as your own sequence, and keep the seat diagram with your real [SEATS] count.
- A whisky or wine flight bar: change [CONCEPT] to your tasting flight, replace the nigiri photographs with pours on dark wood, and adjust [PRICE] for your flight.
- A coffee roaster's cupping room: follow the second demo, set [CONCEPT] to a guided cupping flight, and swap the courses for the day's lots and origins.
- A supper club with one shared table: set [SEATS] to your table size, relabel the two seatings as arrival times, and point the confirmation panel at your inbox.

## FAQ

### How does the seat-picker reservation work on the Sushi Omakase Restaurant Website?
The reservation section replaces a booking form with a diagram of the counter. A visitor picks a date from the next seven days, chooses the 17:30 or 20:00 seating, and clicks a seat token; a quiet inline confirmation panel fades in. The picker is pure interface state with no backend, so you would connect it to your own booking system or inbox to receive real requests.

### How do I change the number of courses and the price on the omakase site?
The Sushi Omakase Restaurant Website template keeps every user-facing string in one content file, and the price comes from the [PRICE] variable, shown in the hero sub-line, under the course list and in the reservation section. The default menu is eight courses that reveal one at a time on scroll; edit the course entries in that content file to change names, descriptions or their number.

### Can I reuse this dark counter layout for a non-sushi tasting business?
Yes. The second live demo rebuilds the same layout as a coffee cupping room, which shows the design holds beyond sushi. Set [BRAND], [CONCEPT], [PRICE], [SEATS] and [CHEF] in the content file, then replace the six photographs with your own shoot in the same lighting style: dark lacquered surface, one warm side light, shallow depth of field.

### What should I change first after adding the Sushi Omakase Restaurant Website template?
Start with the five variables: [BRAND] for the wordmark and email, [CONCEPT] for how the tasting is described, [PRICE], [SEATS] for the seat diagram tokens and spelled-out count, and [CHEF] for the chef story. Then swap the six photographs, and rewrite the hero headline and course copy so they match your own menu rather than the default eight-course omakase.

### Is the Sushi Omakase Restaurant Website template free, and what do I get with Pro?
The Sushi Omakase Restaurant Website template is free. Its prompt and DESIGN.md are free for personal, non-commercial use under CC BY-NC 4.0, and the live demos are public. Commercial or client work needs Pro, which also covers the source code of the demos and the full prompt for Pro templates. The page shows the brief, stack and variables openly.

### How do I build a sushi omakase restaurant website template with AI?
Copy the prompt from this page or run npx vibefather add sushi-omakase-restaurant-website, replace [BRAND], [CONCEPT], [PRICE] and [SEATS] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the Sushi Omakase Restaurant Website template demo?
The Coffee cupping room case was built by DeepSeek V4.1 Flash in DeepSeek Harness; the Omakase counter case was built by GLM-5.3 in ZCode. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the Sushi Omakase Restaurant Website template use?
Sushi Omakase Restaurant Website is a single-page website template tailored for bookings & reservations, built with React, Tailwind CSS and Lenis and scroll animation, parallax and micro-interactions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the Sushi Omakase Restaurant Website template for a client or a business?
The Sushi Omakase Restaurant Website template prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the Sushi Omakase Restaurant Website template work on mobile?
Yes. Every Sushi Omakase Restaurant Website build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More Restaurants, Hotels & Travel](../../README.md#restaurants-hotels--travel) · [Sushi Omakase Restaurant Website on VibeFather](https://vibefather.ai/templates/sushi-omakase-restaurant-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
