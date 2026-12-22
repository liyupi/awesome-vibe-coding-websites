# Hair Salon and Barbershop Website

> Two-page salon site with stylist portraits, services with prices, a four-step booking flow stored in the browser.

<a href="https://vibefather.ai/templates/hair-salon-and-barbershop-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/hair-salon-and-barbershop-website/eeb70b05-6934-4ce6-bb0a-920780400605/webp.d7500952f0.webp" width="100%" alt="Hair Salon and Barbershop Website — Salon Site with Booking Flow built by MiniMax M4 and DeepSeek V4.1 Flash"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/hair-salon-and-barbershop-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

A two-page website for an independent salon and barbershop: a home page with services, prices and durations, stylist profiles, a work gallery and reviews, and a dedicated booking page with a four-step appointment flow. The default content follows an invented six-chair shop in Chicago with four stylists, but the structure suits any salon, barbershop or grooming studio: change the brand, city, street and founding year and every section still holds. The home page opens on a full-bleed photograph of the room — deep green walls, brass-framed mirrors, leather chairs — then a price list grouped into cuts, color, beard and treatments with durations, four stylist cards each with their chair, specialties and working days, a gallery of finished work shot from behind and tool still lifes (no faces anywhere), three customer reviews and a marquee of short pull quotes. The booking page walks through service, stylist, day and time slot, and name, with client-side validation, then shows a confirmation card with a reference number, saved in the browser — no backend, no accounts, nothing submitted. The palette is forest green, warm cream and brass; Bodoni Moda sets the headlines in high-contrast fashion serif and Karla the body, both self-hosted. Closed weekdays disable their dates in the picker, and each stylist's working days filter the calendar. To adapt it, swap the variables and rewrite the copy in one content file; services, stylists, hours and slots all read from it.

| | |
|---|---|
| Category | [Local Business & Services](../../README.md#local-business--services) |
| Site type | [Landing Page](../../types/landing-page.md) |
| Style | [Editorial](../../styles/editorial.md), [Luxury](../../styles/luxury.md) |
| Effects | Scroll Animation, Marquee, Micro-interactions |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + motion + lucide-react |
| Pages | 2 |
| Built with | <img src="https://vibefather.ai/icons/tools/minimax.svg" width="13" height="13" alt=""> [MiniMax M4](../../models/minimax-m4.md) in MiniMax Code, <img src="https://vibefather.ai/icons/tools/deepseek.svg" width="13" height="13" alt=""> [DeepSeek V4.1 Flash](../../models/deepseek-v4-1-flash.md) in DeepSeek Harness |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/hair-salon-and-barbershop-website?case=eeb70b05-6934-4ce6-bb0a-920780400605&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/hair-salon-and-barbershop-website/eeb70b05-6934-4ce6-bb0a-920780400605/shot_desktop.ec0f8ff45c.webp" width="100%" alt="Hair Salon and Barbershop Website — Neighborhood salon in Chicago, built by MiniMax M4 in MiniMax Code"></a><br>
<b>Neighborhood salon in Chicago</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/minimax.svg" width="12" height="12" alt="">&nbsp;MiniMax M4 in MiniMax Code · <a href="https://vibefather.ai/templates/hair-salon-and-barbershop-website?case=eeb70b05-6934-4ce6-bb0a-920780400605&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/hair-salon-and-barbershop-website?case=6c66894e-9023-4420-96be-6aed1cd05490&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/hair-salon-and-barbershop-website/6c66894e-9023-4420-96be-6aed1cd05490/shot_desktop.dd5ec2c064.webp" width="100%" alt="Hair Salon and Barbershop Website — Barbershop in Seattle, built by DeepSeek V4.1 Flash in DeepSeek Harness"></a><br>
<b>Barbershop in Seattle</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/deepseek.svg" width="12" height="12" alt="">&nbsp;DeepSeek V4.1 Flash in DeepSeek Harness · <a href="https://vibefather.ai/templates/hair-salon-and-barbershop-website?case=6c66894e-9023-4420-96be-6aed1cd05490&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Salon name | The Juniper Chair |
| `[CITY]` | City | Chicago, Illinois |
| `[STREET]` | Street | Rowan Street |
| `[FOUNDED]` | Year opened | 2019 |

## How to use it

1. Copy [prompt.md](prompt.md), or run `npx vibefather add hair-salon-and-barbershop-website` in your project.
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A two-chair barbershop: set BRAND and STREET to your shop, keep the cuts and beard groups, drop the color list and give each barber their chair and days.
- A color-focused salon: expand the color group with your own services and durations, and let each stylist card list the color specialties they take.
- A mobile grooming studio: replace the street address with your service area, swap the gallery for finished cuts and adjust the hours table to your route days.
- A salon opening a second location: duplicate the content file, change CITY and STREET, and keep one booking page per shop with its own hours and stylists.

## FAQ

### How does the booking flow in the Hair Salon and Barbershop Website template work without a backend?
The booking page walks through four steps: service, stylist, day and time slot, then name and phone. Each choice filters the next, so closed weekdays are disabled and each stylist's working days limit the calendar. A confirmation card with a reference number is saved in the browser, so it survives a reload. Nothing is sent anywhere and no accounts are created. To take real appointments you connect the form to your own booking system.

### How do I change the stylists, services and prices in the salon template?
Every service, price, duration, stylist, working day, review and gallery item lives in one content file, so you edit that file rather than the page components. Replace the four stylist cards with your own team, adjust the cuts, color, beard and treatments groups, and update the opening hours table. The booking calendar and open-now indicator read from the same hours and stylist data, so they update with your edits.

### Is there a free hair salon website template I can build with an AI coding agent?
The Hair Salon and Barbershop Website template on VibeFather is free. Its prompt and DESIGN.md are free for personal, non-commercial use under CC BY-NC 4.0. Commercial use, including building a site for a paying client, needs Pro, which also gives you the source code of the demos. The template covers two pages: a home page with services, stylists, gallery and reviews, and a booking page.

### What should I change first when adapting the salon template to my own shop?
Start with the four variables: BRAND, CITY, STREET and FOUNDED. They drive the wordmark, page titles, address, email domain, booking reference prefix and storage keys. Then rewrite the copy in the content file for your own tone, and replace the photography of the room, tools and finished work. Check the opening hours table next, because it controls both the open-now indicator and which dates the booking calendar offers.

### Can I use the Hair Salon and Barbershop Website template for a barbershop rather than a salon?
Yes. The Hair Salon and Barbershop Website template is built for an independent salon or barbershop, and the default content follows an invented six-chair shop. For a barbershop, keep the cuts and beard service groups, trim or replace the color group, rename the stylist cards to your barbers and set their chairs and working days. The Seattle barbershop demo built with DeepSeek V4.1 Flash shows the same structure with different content.

### How do I build a hair salon and barbershop website template with AI?
Copy the prompt from this page or run npx vibefather add hair-salon-and-barbershop-website, replace [BRAND], [CITY], [STREET] and [FOUNDED] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the Hair Salon and Barbershop Website template demo?
The Neighborhood salon in Chicago case was built by MiniMax M4 in MiniMax Code; the Barbershop in Seattle case was built by DeepSeek V4.1 Flash in DeepSeek Harness. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the Hair Salon and Barbershop Website template use?
Hair Salon and Barbershop Website is a 2-page website template tailored for bookings & reservations and beauty, built with React, Tailwind CSS and Motion and scroll animation, marquee and micro-interactions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the Hair Salon and Barbershop Website template for a client or a business?
The Hair Salon and Barbershop Website template prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the Hair Salon and Barbershop Website template work on mobile?
Yes. Every Hair Salon and Barbershop Website build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More Local Business & Services](../../README.md#local-business--services) · [Hair Salon and Barbershop Website on VibeFather](https://vibefather.ai/templates/hair-salon-and-barbershop-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
