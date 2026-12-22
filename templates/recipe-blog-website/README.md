# Recipe Blog Website

> Kitchen-editorial recipe blog with course and diet filters, a live servings scaler, ingredient checklist, step timers and a print view.

<a href="https://vibefather.ai/templates/recipe-blog-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/recipe-blog-website/66133727-6936-4cb2-b968-0ae074b54993/webp.1ffbcaf098.webp" width="100%" alt="Recipe Blog Website — Recipe Blog with Servings Scaler built by DeepSeek V4.1 Flash and GLM-5.3"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/recipe-blog-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

A two-page recipe blog: a home with a lead recipe card over a filterable grid (course and diet chips) of five recipe cards carrying times, difficulty and diet tags; and recipe pages (?r=<slug>, first recipe without one) with a hero photo, a servings scaler that recalculates every ingredient live, an ingredient checklist that persists per recipe, a step-by-step method where each step can run its own timer (start/pause, done state), a print view that outputs a clean one-page recipe sheet, an about-the-cook block with an AI-generated fictional portrait, and a subscribe line (client-side, honest). The default blog is written by an invented home cook, but the structure suits any food blog. The look is kitchen editorial: warm cream ground, ink serif headlines, one tomato-red accent, generous photography. Five editorial food photographs and the cook's portrait anchor the cards. All copy lives in one typed file; swapping the variables rewrites the blog. No dates from the real clock.

| | |
|---|---|
| Category | [Portfolios, Studios & Blogs](../../README.md#portfolios-studios--blogs) |
| Site type | [Blog](../../types/blog.md) |
| Style | [Editorial](../../styles/editorial.md), [Warm](../../styles/warm.md) |
| Effects | Micro-interactions, Scroll Animation |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + motion + lucide-react |
| Pages | 2 |
| Built with | <img src="https://vibefather.ai/icons/tools/deepseek.svg" width="13" height="13" alt=""> [DeepSeek V4.1 Flash](../../models/deepseek-v4-1-flash.md) in DeepSeek Harness, <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/zcode.svg"><img src="https://vibefather.ai/icons/tools/zcode.svg" width="13" height="13" alt=""></picture> [GLM-5.3](../../models/glm-5-3.md) in ZCode |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/recipe-blog-website?case=66133727-6936-4cb2-b968-0ae074b54993&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/recipe-blog-website/66133727-6936-4cb2-b968-0ae074b54993/shot_desktop.be9b8a4130.webp" width="100%" alt="Recipe Blog Website — Sourdough baking blog, built by DeepSeek V4.1 Flash in DeepSeek Harness"></a><br>
<b>Sourdough baking blog</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/deepseek.svg" width="12" height="12" alt="">&nbsp;DeepSeek V4.1 Flash in DeepSeek Harness · <a href="https://vibefather.ai/templates/recipe-blog-website?case=66133727-6936-4cb2-b968-0ae074b54993&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/recipe-blog-website?case=74802fd1-44b5-48bf-8d4d-2c7eb759a848&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/recipe-blog-website/74802fd1-44b5-48bf-8d4d-2c7eb759a848/shot_desktop.785d5e8dcc.webp" width="100%" alt="Recipe Blog Website — Weeknight home cooking blog, built by GLM-5.3 in ZCode"></a><br>
<b>Weeknight home cooking blog</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/zcode.svg"><img src="https://vibefather.ai/icons/tools/zcode.svg" width="12" height="12" alt=""></picture>&nbsp;GLM-5.3 in ZCode · <a href="https://vibefather.ai/templates/recipe-blog-website?case=74802fd1-44b5-48bf-8d4d-2c7eb759a848&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[COOK]` | Cook name | June Halloran |
| `[ANGLE]` | Blog angle | weeknight cooking that survives a Tuesday |

## How to use it

1. Copy [prompt.md](prompt.md), or run `npx vibefather add recipe-blog-website` in your project.
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A sourdough baker: set COOK to your name and ANGLE to slow fermentation, then swap the five recipes for loaves with long step timers and gram-precise ingredients.
- A meal-prep creator: keep the course and diet chips, replace the recipes with weekly batch plans, and use the ingredient checklist as a shopping list across each plan.
- A small cooking school: point the about block at your classes, use the subscribe line for class announcements, and print recipe sheets as handouts for students.
- A family recipe archive: set COOK to the family name, rewrite each story as a memory, and use the print view to make keepsake recipe cards.

## FAQ

### Is there a free food blog website template I can build with AI?
The Recipe Blog Website template on VibeFather is free. Its prompt and DESIGN.md are free for personal, non-commercial use under CC BY-NC 4.0, so you can build your own food blog without paying. Commercial and client use needs Pro, which also unlocks the full prompt and the demo source code.

### How do the servings scaler and ingredient checklist work on a recipe page?
The Recipe Blog Website template has a servings stepper from 1 to 12 that recalculates every ingredient quantity live, rounding grams, spoons and countable items sensibly. Each ingredient row can be ticked off, and the ticks persist per recipe in the browser. Step timers sit beside method steps and count down in minutes and seconds.

### How do I change the cook name and the blog angle in the Recipe Blog Website template?
Two variables drive the whole blog: COOK sets the invented cook's name used in the wordmark, about block, footer and email, and ANGLE sets the lowercase phrase for the blog's angle. Swapping them rewrites the hero line, the about block and each recipe story, so the copy fits your own kitchen voice.

### What should I change first to make this recipe blog my own?
Start in the single content file: replace the five recipes with your own dishes, keeping each one's slug, course, diet tags, time, difficulty, serves, story, ingredients and steps. Then set COOK and ANGLE, swap the five food photographs and the cook portrait, and check the print view still fits one clean sheet.

### Does the Recipe Blog Website template have a print view for recipes?
Yes. The Recipe Blog Website template includes a print stylesheet and a print button in the recipe header. Printing hides the header, filters, timers, scaler and footer, and outputs one clean sheet with the title, meta line, ingredients in two columns and numbered steps, with 15mm page margins.

### How do I build a recipe blog website template with AI?
Copy the prompt from this page or run npx vibefather add recipe-blog-website, replace [COOK] and [ANGLE] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the Recipe Blog Website template demo?
The Sourdough baking blog case was built by DeepSeek V4.1 Flash in DeepSeek Harness; the Weeknight home cooking blog case was built by GLM-5.3 in ZCode. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the Recipe Blog Website template use?
Recipe Blog Website is a 2-page website template tailored for publish content and personal branding, built with React, Tailwind CSS and Motion and micro-interactions and scroll animation. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the Recipe Blog Website template for a client or a business?
The Recipe Blog Website template prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the Recipe Blog Website template work on mobile?
Yes. Every Recipe Blog Website build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More Portfolios, Studios & Blogs](../../README.md#portfolios-studios--blogs) · [Recipe Blog Website on VibeFather](https://vibefather.ai/templates/recipe-blog-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
