# Meal Planner & Grocery List App

> Fresh linen responsive weekly meal planner PWA with dynamic servings scaler and aisle grocery list.

<a href="https://vibefather.ai/templates/meal-planner-grocery-list-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/meal-planner-grocery-list-app/4969345a-5b36-490d-80ab-c05cd63fd317/webp.eee61cb5a5.webp" width="100%" alt="Meal Planner &amp; Grocery List App — Weekly Meal Planner &amp; Grocery List PWA built by GLM-5.4 and Gemini 4 Neon"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/meal-planner-grocery-list-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Meal Planner & Grocery List App is a sunlit, kitchen-friendly responsive weekly meal planning and smart grocery checklist PWA crafted for home cooks and busy households. Adapting natively across all screen sizes with zero fake phone frames, mobile viewports under 768px use a clean four-tab bottom navigation bar (Plan, Recipes, Groceries, Pantry), while desktop screens open into a full-height sidebar and a split weekly meal calendar alongside a live aisle-grouped grocery list. Six cohesive sunlit home-cooking photographs anchor the recipe library across Breakfast, Lunch, and Dinner slots for Monday through Sunday. Tapping any planned meal opens a quick Swap Meal sheet to substitute another recipe, or launches the full Recipe Detail view featuring a dynamic servings multiplier (1× to 6×) that scales ingredient quantities live alongside a step-by-step cook-mode checklist. One tap on Send Week to Grocery List aggregates ingredients cleanly into Produce, Dairy, Pantry, and Bakery supermarket aisles with strikethrough check-offs and a custom item input, all persisted in localStorage. Styled in fresh linen (#FBF9F4) and forest ink (#1B2A22) accented by herb green (#2D6A4F) and tomato red (#DC4A2D), it self-hosts Fraunces, Plus Jakarta Sans, and JetBrains Mono. Customize the kitchen brand, household name, and default servings inside src/content.ts.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) |
| Site type | [Mobile App](../../types/mobile-app.md) |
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
<a href="https://vibefather.ai/templates/meal-planner-grocery-list-app?case=4969345a-5b36-490d-80ab-c05cd63fd317&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/meal-planner-grocery-list-app/4969345a-5b36-490d-80ab-c05cd63fd317/shot_desktop.f195793cc6.webp" width="100%" alt="Meal Planner &amp; Grocery List App — Mediterranean family dinner planner, built by GLM-5.4 in ZCode"></a><br>
<b>Mediterranean family dinner planner</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/zcode.svg"><img src="https://vibefather.ai/icons/tools/zcode.svg" width="12" height="12" alt=""></picture>&nbsp;GLM-5.4 in ZCode · <a href="https://vibefather.ai/templates/meal-planner-grocery-list-app?case=4969345a-5b36-490d-80ab-c05cd63fd317&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/meal-planner-grocery-list-app?case=ad6d859f-7df8-4edf-acdf-5b9fa5c5af8c&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/meal-planner-grocery-list-app/ad6d859f-7df8-4edf-acdf-5b9fa5c5af8c/shot_desktop.3b27e18998.webp" width="100%" alt="Meal Planner &amp; Grocery List App — Home kitchen weekly meal planner, built by Gemini 4 Neon in Antigravity"></a><br>
<b>Home kitchen weekly meal planner</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/gemini.svg" width="12" height="12" alt="">&nbsp;Gemini 4 Neon in Antigravity · <a href="https://vibefather.ai/templates/meal-planner-grocery-list-app?case=ad6d859f-7df8-4edf-acdf-5b9fa5c5af8c&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Meal app name | BasilNote |
| `[HOUSEHOLD_NAME]` | Household greeting | Clara & Ben's Kitchen |
| `[DEFAULT_SERVINGS]` | Default servings | 2 Servings |
| `[WEEK_LABEL]` | Planner heading | Weekly Table Plan |
| `[MARKET_NOTE]` | Grocery tip | Grouped cleanly by supermarket aisle |

## How to use it

1. Copy [prompt.md](prompt.md), or run `npx vibefather add meal-planner-grocery-list-app` in your project.
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A personal meal-prep coach: set BRAND to your coaching name, HOUSEHOLD_NAME to your client's kitchen, and swap the six seeded recipes for your own prep-friendly dishes.
- A small recipe blog: replace the seeded recipe library and photographs with your published dishes, keep the 1x-6x scaler and cook-mode checklist as the reading experience.
- A family household: set DEFAULT_SERVINGS to your table size, rename WEEK_LABEL to your own planner heading, and edit the pantry staples list to match what you keep.
- A health-focused food creator: adjust MARKET_NOTE to your shopping tip, rework the recipe copy for your diet angle, and keep the aisle-grouped grocery list as the shareable feature.

## FAQ

### How does the meal planner turn a week of meals into a grocery list?
The Meal Planner & Grocery List App aggregates every ingredient from the planned Breakfast, Lunch and Dinner slots and sorts them into Produce, Dairy, Pantry and Bakery aisles. The Send Week to Grocery List action fills the live aisle rail on desktop and the Groceries tab on mobile, where items get strikethrough check-offs, a remaining item counter and an Add Custom Item bar. Everything is saved in the browser with localStorage.

### How do the serving scaler and cook mode work in the recipe detail sheet?
Opening any of the six seeded recipes launches a detail sheet with a servings stepper from 1x to 6x. Changing the multiplier rescales every ingredient quantity live, and the step-by-step cook-mode checklist lets you tick off each instruction as you work. The default multiplier comes from the DEFAULT_SERVINGS variable, so a household that usually cooks for two starts at that setting.

### What can I change in the content file to make this meal planner my own?
The Meal Planner & Grocery List App keeps its copy in one content file. Set BRAND to your app name, HOUSEHOLD_NAME to the greeting in the header, DEFAULT_SERVINGS to your usual portion count, WEEK_LABEL to the planner heading and MARKET_NOTE to the grocery list subtitle. The seeded recipes, week plan, aisle groceries and pantry staples live in the data file, so swap those for your own dishes and staples.

### Is the Meal Planner & Grocery List App free to use and can I sell it to a client?
The Meal Planner & Grocery List App is a free template. Its prompt and DESIGN.md are free for personal, non-commercial use under CC BY-NC 4.0. Commercial use, client work and the demo source code need Pro, which shows the brief, stack and variables publicly and the full prompt to Pro members. You can install it with npx vibefather add meal-planner-grocery-list-app.

### Does the meal planner need a backend or grocery store API?
No. The Meal Planner & Grocery List App builds to static files with Vite and React, with no backend, server code or external APIs. The week plan, scaled recipes, aisle groceries and pantry toggles persist in localStorage in the visitor's browser. That keeps hosting simple and means each household's plan stays on their own device rather than in a shared account.

### How do I build a meal planner & grocery list app template with AI?
Copy the prompt from this page or run npx vibefather add meal-planner-grocery-list-app, replace [BRAND], [HOUSEHOLD_NAME], [DEFAULT_SERVINGS] and [WEEK_LABEL] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the Meal Planner & Grocery List App template demo?
The Mediterranean family dinner planner case was built by GLM-5.4 in ZCode; the Home kitchen weekly meal planner case was built by Gemini 4 Neon in Antigravity. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the Meal Planner & Grocery List App template use?
Meal Planner & Grocery List App is a single-page website template tailored for fun & play and bookings & reservations, built with React and Tailwind CSS and micro-interactions and page transitions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the Meal Planner & Grocery List App template for a client or a business?
The Meal Planner & Grocery List App template prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the Meal Planner & Grocery List App template work on mobile?
Yes. Every Meal Planner & Grocery List App build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) · [Meal Planner & Grocery List App on VibeFather](https://vibefather.ai/templates/meal-planner-grocery-list-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
