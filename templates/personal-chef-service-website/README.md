# Personal Chef Service Website

> Moody personal-chef site with tasting-menu cards and a per-guest pricing calculator built in.

<a href="https://vibefather.ai/templates/personal-chef-service-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/personal-chef-service-website/bd5566ab-41a5-42a2-b9bd-7e9ceb2fc98f/webp.78363c27a5.webp" width="100%" alt="Personal Chef Service Website — Personal Chef with Price Calculator built by DeepSeek V4.1 Flash and GLM-5.3"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/personal-chef-service-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Personal Chef Service Website is an intimate, candlelit template for an invented private chef. The first screen anchors on a moody macro of a plated dish in candlelight, the chef's name set in an elegant serif, and one quiet promise — then the page walks a client through everything they need to book: sample menus, how a dinner actually runs, what kinds of gatherings work, and what it costs.

Menus are the heart: three tasting menus as course cards with per-guest sample rates, from a four-course garden menu to a seven-course long table. A four-step timeline explains the rhythm of a dinner — the consult, the market run, the cook, the table — and three quiet event cards pair photography with realistic group sizes. The interactive centerpiece is a per-guest pricing calculator: slide the guest count, pick a menu tier, and the estimate updates with an honest small-party supplement and a ten-guest floor on the long table. An inquiry form validates and saves locally.

The look is chiaroscuro restraint: near-black warm ground, candlelight amber accents, cream type, Cormorant Garamond headlines over Karla body text, and six photographs from one candlelit shoot — plated dishes, table settings, hands at work, no faces.

Swap the chef, city, cuisine, and promise to tune the voice; menus, tiers, steps, quotes, and rates are records in one content file. This template suits private chefs, supper clubs, catering studios, and tasting-event hosts. The stack is Vite, React, Tailwind, and Motion; static output, self-hosted fonts, no booking backend, no payments, and no dates tied to the real clock.

| | |
|---|---|
| Category | [Restaurants, Hotels & Travel](../../README.md#restaurants-hotels--travel) |
| Site type | [Restaurant](../../types/restaurant.md), [Landing Page](../../types/landing-page.md) |
| Style | [Luxury](../../styles/luxury.md), [Dark](../../styles/dark.md), [Editorial](../../styles/editorial.md) |
| Effects | Micro-interactions, Scroll Animation |
| Stack | Vite 6 + React 18 + TypeScript + Tailwind CSS 3.4 + motion + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/deepseek.svg" width="13" height="13" alt=""> [DeepSeek V4.1 Flash](../../models/deepseek-v4-1-flash.md) in DeepSeek Harness, <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/zcode.svg"><img src="https://vibefather.ai/icons/tools/zcode.svg" width="13" height="13" alt=""></picture> [GLM-5.3](../../models/glm-5-3.md) in ZCode |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/personal-chef-service-website?case=bd5566ab-41a5-42a2-b9bd-7e9ceb2fc98f&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/personal-chef-service-website/bd5566ab-41a5-42a2-b9bd-7e9ceb2fc98f/shot_desktop.6c45ba7f69.webp" width="100%" alt="Personal Chef Service Website — Kaiseki-style private chef, built by DeepSeek V4.1 Flash in DeepSeek Harness"></a><br>
<b>Kaiseki-style private chef</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/deepseek.svg" width="12" height="12" alt="">&nbsp;DeepSeek V4.1 Flash in DeepSeek Harness · <a href="https://vibefather.ai/templates/personal-chef-service-website?case=bd5566ab-41a5-42a2-b9bd-7e9ceb2fc98f&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/personal-chef-service-website?case=b7ed0257-5d53-471e-a005-b1f5113f128b&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/personal-chef-service-website/b7ed0257-5d53-471e-a005-b1f5113f128b/shot_desktop.ffcc9a839c.webp" width="100%" alt="Personal Chef Service Website — Mediterranean private chef (Maren Holt), built by GLM-5.3 in ZCode"></a><br>
<b>Mediterranean private chef (Maren Holt)</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/zcode.svg"><img src="https://vibefather.ai/icons/tools/zcode.svg" width="12" height="12" alt=""></picture>&nbsp;GLM-5.3 in ZCode · <a href="https://vibefather.ai/templates/personal-chef-service-website?case=b7ed0257-5d53-471e-a005-b1f5113f128b&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Chef name | Maren Holt |
| `[CITY]` | City | Bridgehaven |
| `[CUISINE]` | Cuisine | Mediterranean coastal |
| `[PROMISE]` | Promise | One menu, written for your table — nothing reheated, nothing rushed. |

## How to use it

1. Copy [prompt.md](prompt.md), or run `npx vibefather add personal-chef-service-website` in your project.
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A supper club host: set BRAND to your club name, CUISINE to your rotating theme, and swap the three tasting menus for your upcoming dinner dates and per-seat rates.
- A catering studio: keep the calculator but change the menu tiers to your buffet, plated and family-style packages, and rewrite the event cards for weddings, corporate lunches and private parties.
- A tasting-event organizer: replace the four-step dinner timeline with your tasting flow, and turn the inquiry form into a waitlist note for your next seated event.
- A weekly meal-prep chef: set PROMISE to your weekly service, change the menu cards to weekly plans, and adjust the calculator tiers to per-week pricing instead of per-guest dinners.

## FAQ

### How does the per-guest pricing calculator on the Personal Chef Service Website template work?
The Personal Chef Service Website template includes an interactive calculator with a guest slider from 2 to 30 people and three menu tiers. The Garden menu is $78 per guest, Cellar is $95, and Long Table is $135. A $60 kitchen supplement applies to parties under six, and the Long Table tier has a ten-guest minimum. The estimate updates as you move the slider or change tiers.

### What do I need to change to make the Personal Chef Service Website template my own?
Set the four variables in the Personal Chef Service Website template: BRAND for the chef or studio name, CITY for where you cook, CUISINE for your cooking style, and PROMISE for your one-line creed. Then rewrite the sample menus, course lists, per-guest rates, four-step dinner timeline, event cards and client quotes in the single content file so they match your real service.

### Can the Personal Chef Service Website template take real bookings or payments?
No. The Personal Chef Service Website template has no booking backend and no payment processing. The inquiry form validates entries and saves them locally in the browser, but it never submits anywhere. To take real bookings you would connect the form to your own email service, booking tool or payment provider after adapting the template.

### Is the Personal Chef Service Website template free to use?
The Personal Chef Service Website template is free for personal, non-commercial use, and its DESIGN.md is free under CC BY-NC 4.0. Commercial use, client work and access to the full prompt and demo source code require Pro membership. The live demos show what the published brief produces before you commit.

### What sections does the Personal Chef Service Website template include for a private chef?
The Personal Chef Service Website template is a one-page site with a candlelit hero, three tasting menus as course cards with per-guest rates, a four-step timeline of how a dinner runs, three event-type cards with group sizes, two client quotes, a per-guest pricing calculator and a local inquiry form. Six candlelit photographs cover plated dishes, table settings and hands at work.

### How do I build a personal chef service website template with AI?
Copy the prompt from this page or run npx vibefather add personal-chef-service-website, replace [BRAND], [CITY], [CUISINE] and [PROMISE] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the Personal Chef Service Website template demo?
The Kaiseki-style private chef case was built by DeepSeek V4.1 Flash in DeepSeek Harness; the Mediterranean private chef (Maren Holt) case was built by GLM-5.3 in ZCode. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the Personal Chef Service Website template use?
Personal Chef Service Website is a single-page website template tailored for bookings & reservations and lead generation, built with React, Tailwind CSS and Motion and micro-interactions and scroll animation. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the Personal Chef Service Website template for a client or a business?
The Personal Chef Service Website template prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the Personal Chef Service Website template work on mobile?
Yes. Every Personal Chef Service Website build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More Restaurants, Hotels & Travel](../../README.md#restaurants-hotels--travel) · [Personal Chef Service Website on VibeFather](https://vibefather.ai/templates/personal-chef-service-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
