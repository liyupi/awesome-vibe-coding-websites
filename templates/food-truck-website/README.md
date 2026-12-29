# Food Truck Website

> A sunlit food truck site with a weekly location map, today's menu, and a simple catering request.

<a href="https://vibefather.ai/templates/food-truck-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/food-truck-website/f0a156d0-f605-45dd-acea-b1437bee0527/webp.e2a9d432be.webp" width="100%" alt="Food Truck Website — Food Truck Website with Weekly Schedule built by Kimi K3.1 Pro and DeepSeek V4.1 Flash"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/food-truck-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Food Truck Website is a single-page template for mobile food businesses that need to make their changing whereabouts as clear as their menu. It suits taco trucks, sandwich trailers, and other small teams that rotate between markets, office districts, and private events. The design combines sun-washed editorial photography, bold Bricolage Grotesque headings, warm paper tones, and an original illustrated neighborhood map. A large truck photograph and next-stop card establish the business immediately, while a daily-special banner gives returning visitors a quick reason to scan the menu.

The central feature is a seven-day schedule connected to the map. Visitors can select a day to highlight its stop, hours, and address without loading a mapping service. The menu balances three photographed dishes with compact text rows, clear prices, and dietary labels. A story section adds the people and rituals behind the truck, and catering content explains two service formats with realistic starting prices. The inquiry form checks details in the browser, prepares a summary, and opens an email draft; it never pretends that a request was transmitted.

The defaults present Ember & Route, an invented Sonoran street-food truck in Tucson, with a second set of values for a New Mexican taco truck in Santa Fe. Six variables control the brand, cuisine, city, signature dish, catering address, and social handle. All schedule entries, dishes, copy, image references, and links are centralized so another operator can adapt the site coherently. React, Tailwind CSS, Motion, and Lucide support a responsive static build, restrained reveals, accessible day selection, and reduced-motion preferences. Six coordinated generated photographs keep the food and truck imagery specific to the invented brand.

| | |
|---|---|
| Category | [Restaurants, Hotels & Travel](../../README.md#restaurants-hotels--travel) |
| Site type | [Restaurant](../../types/restaurant.md), [Landing Page](../../types/landing-page.md) |
| Style | [Editorial](../../styles/editorial.md), [Playful](../../styles/playful.md), [Hand-drawn](../../styles/hand-drawn.md) |
| Effects | Scroll Animation, Micro-interactions |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + motion + lucide-react |
| Pages | 1 |
| Built with | <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/kimi.svg"><img src="https://vibefather.ai/icons/tools/kimi.svg" width="13" height="13" alt=""></picture> [Kimi K3.1 Pro](../../models/kimi-k3-1-pro.md) in Kimi Code, <img src="https://vibefather.ai/icons/tools/deepseek.svg" width="13" height="13" alt=""> [DeepSeek V4.1 Flash](../../models/deepseek-v4-1-flash.md) in DeepSeek Harness |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/food-truck-website?case=f0a156d0-f605-45dd-acea-b1437bee0527&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/food-truck-website/f0a156d0-f605-45dd-acea-b1437bee0527/shot_desktop.5a2ebd7b37.webp" width="100%" alt="Food Truck Website — Sonoran taco truck, built by Kimi K3.1 Pro in Kimi Code"></a><br>
<b>Sonoran taco truck</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/kimi.svg"><img src="https://vibefather.ai/icons/tools/kimi.svg" width="12" height="12" alt=""></picture>&nbsp;Kimi K3.1 Pro in Kimi Code · <a href="https://vibefather.ai/templates/food-truck-website?case=f0a156d0-f605-45dd-acea-b1437bee0527&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/food-truck-website?case=9e9f180b-7cb9-478c-91d3-5b3369ee8a68&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/food-truck-website/9e9f180b-7cb9-478c-91d3-5b3369ee8a68/shot_desktop.bab083ff25.webp" width="100%" alt="Food Truck Website — Santa Fe taco truck, built by DeepSeek V4.1 Flash in DeepSeek Harness"></a><br>
<b>Santa Fe taco truck</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/deepseek.svg" width="12" height="12" alt="">&nbsp;DeepSeek V4.1 Flash in DeepSeek Harness · <a href="https://vibefather.ai/templates/food-truck-website?case=9e9f180b-7cb9-478c-91d3-5b3369ee8a68&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Food truck name | Ember & Route |
| `[CUISINE]` | Cuisine description | Sonoran street food |
| `[CITY]` | Service city | Tucson, Arizona |
| `[SIGNATURE_DISH]` | Signature dish | Mesquite chicken taco |
| `[CATERING_EMAIL]` | Catering email | hola@emberandroute.example |
| `[SOCIAL_HANDLE]` | Social handle | @emberandroute |

## How to use it

1. Copy [prompt.md](prompt.md), or run `npx vibefather add food-truck-website` in your project.
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A taco trailer with no fixed route: set the city and cuisine, then rewrite the seven-day schedule and map pins each week so the next-stop card matches your confirmed stops.
- A coffee cart serving office districts: change the brand, signature dish, and menu rows to drinks and pastries, and point the catering email at your workplace order inbox.
- A market stall operator: keep the schedule and map, swap the menu for seasonal produce, and reword the catering section around market hampers and event boxes.
- A sandwich truck branching into private events: raise the catering starting prices, rewrite the two service formats for weddings and office lunches, and update the social handle for event photos.

## FAQ

### Is there a free food truck website template I can build with AI?
Yes. The Food Truck Website template on VibeFather is free, and its prompt and DESIGN.md are free for personal, non-commercial use under CC BY-NC 4.0. You can run the prompt through an AI coding agent and get a single-page site with a weekly location schedule, a menu, and a catering form. Commercial or client work requires Pro, which also includes the demo source code.

### How does the weekly location schedule and neighborhood map work?
The Food Truck Website template connects a seven-day schedule to an original illustrated neighborhood map. Visitors pick a day and the matching pin grows while its stop, hours, and address crossfade into view. The map is drawn as inline SVG with local labels and pins, so no mapping service, geolocation, or address lookup loads and the page stays a static build.

### What does the catering inquiry form actually do when someone submits it?
The catering form on the Food Truck Website template checks the details in the browser, shows a summary of the request, and then offers an Open email draft link addressed to the catering email you set. It never transmits the request and never claims to. The visitor sends the email from their own mail app, so the site needs no backend or form service.

### Which parts of the Food Truck Website do I change first for my own truck?
Start with the six variables: brand name, cuisine, city, signature dish, catering email, and social handle. The defaults describe an invented Sonoran street-food truck in Tucson, with a second set of values for a New Mexican taco truck in Santa Fe. Then rewrite the seven-day schedule, addresses, dishes, prices, and image alt text so the whole page reads coherently.

### Can I use this food cart website template if my truck has no fixed weekly route?
Yes. The Food Truck Website template is built for trucks that rotate between markets, office districts, and private events, so a changing route is the point. If your stops vary week to week, edit the seven-day schedule entries and their map pins together, and keep the next-stop card in the hero showing your nearest confirmed stop so visitors know where to find you.

### How do I build a food truck website template with AI?
Copy the prompt from this page or run npx vibefather add food-truck-website, replace [BRAND], [CUISINE], [CITY] and [SIGNATURE_DISH] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the Food Truck Website template demo?
The Sonoran taco truck case was built by Kimi K3.1 Pro in Kimi Code; the Santa Fe taco truck case was built by DeepSeek V4.1 Flash in DeepSeek Harness. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the Food Truck Website template use?
Food Truck Website is a single-page website template tailored for lead generation and bookings & reservations, built with React, Tailwind CSS and Motion and scroll animation and micro-interactions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the Food Truck Website template for a client or a business?
The Food Truck Website template prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the Food Truck Website template work on mobile?
Yes. Every Food Truck Website build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More Restaurants, Hotels & Travel](../../README.md#restaurants-hotels--travel) · [Food Truck Website on VibeFather](https://vibefather.ai/templates/food-truck-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
