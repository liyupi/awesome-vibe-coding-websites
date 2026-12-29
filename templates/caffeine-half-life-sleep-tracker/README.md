# Caffeine Half-Life & Sleep Tracker <sup>PRO</sup>

> Zero-bezel warm espresso-paper mobile PWA logging daily coffee & matcha doses with live half-life decay curve and sleep cutoff timer.

<a href="https://vibefather.ai/templates/caffeine-half-life-sleep-tracker?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/caffeine-half-life-sleep-tracker/1d26b2e8-285d-4b05-8228-5df2ab4b16ef/webp.f600d8d2e6.webp" width="100%" alt="Caffeine Half-Life &amp; Sleep Tracker — Caffeine Half-Life &amp; Sleep Cutoff PWA built by Gemini 4 Neon"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/caffeine-half-life-sleep-tracker?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

A serene, zero-bezel warm coffeehouse-paper mobile PWA built for coffee enthusiasts, founders, and sleep-conscious builders to track real-time blood caffeine levels and protect deep sleep. Styled in Steamed Oat Cream, Double-Espresso Ink, Crema Ochre, Matcha Sage, and Bedtime Indigo (strictly edge-to-edge on mobile with zero fake iPhone bezel, expanding cleanly to a 2-column centered layout on desktop), it pairs a 1-tap Drink Quick-Log Strip (Single Espresso 63mg, Double Shot 126mg, V60 Pour-Over 160mg, Cold Brew 200mg, Ceremonial Matcha 70mg, Sencha 35mg, plus Custom Dose & Time picker) with a live **Exponential Pharmacokinetics Decay Curve SVG** (`C(t) = Σ dose × 0.5^((t - t_i)/halfLife)`), displaying live Active Caffeine (mg), Projected Bedtime Residual (mg), Sleep-Safe Cutoff Clock, Personal Half-Life Calibrator (3.5h–7.5h), and a 7-day intake history persisted in `localStorage`.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../categories/saas-ai-apps.md) |
| Site type | [Mobile App](../../types/mobile-app.md) |
| Style | [Warm](../../styles/warm.md), [Minimal](../../styles/minimal.md), [Tactile](../../styles/tactile.md) |
| Effects | Interactive Chart, Local Storage, Micro-interactions |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/gemini.svg" width="13" height="13" alt=""> [Gemini 4 Neon](../../models/gemini-4-neon.md) in Antigravity |
| Access | Pro — brief, stack and variables are public; [full prompt & source with VibeFather Pro](https://vibefather.ai/templates/caffeine-half-life-sleep-tracker?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/caffeine-half-life-sleep-tracker?case=1d26b2e8-285d-4b05-8228-5df2ab4b16ef&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/caffeine-half-life-sleep-tracker/1d26b2e8-285d-4b05-8228-5df2ab4b16ef/shot_desktop.7bec5d934a.webp" width="100%" alt="Caffeine Half-Life &amp; Sleep Tracker — HalfCup — Caffeine Half-Life &amp; Sleep Cutoff PWA, built by Gemini 4 Neon in Antigravity"></a><br>
<b>HalfCup — Caffeine Half-Life &amp; Sleep Cutoff PWA</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/gemini.svg" width="12" height="12" alt="">&nbsp;Gemini 4 Neon in Antigravity · <a href="https://vibefather.ai/templates/caffeine-half-life-sleep-tracker?case=1d26b2e8-285d-4b05-8228-5df2ab4b16ef&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Caffeine tracker PWA name | HalfCup |
| `[BRAND_SLUG]` | Lowercase domain handle | halfcup |
| `[BEDTIME_DEFAULT]` | Target sleep & mg threshold badge | 22:30 Bedtime · <50 mg Target |
| `[HALF_LIFE_DEFAULT]` | Default metabolism rate label | 5.2h Average Half-Life |
| `[DAILY_CAP]` | Daily recommended intake cap | 320 mg Daily Limit |

## How to use it

1. Get the full prompt on the [template page](https://vibefather.ai/templates/caffeine-half-life-sleep-tracker?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) (VibeFather Pro), or read the public part in [prompt.md](prompt.md).
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A specialty coffee roastery: set BRAND to your shop name, swap the quick-log doses for your espresso and filter menu, and link the footer to your bean subscriptions.
- A sleep coach or wellness creator: set BEDTIME_DEFAULT and DAILY_CAP to your program's recommendations, then rewrite the cutoff warnings as coaching prompts for clients.
- A matcha and tea brand: replace the coffee presets with your ceremonial and sencha gram doses, and recolor the Matcha Sage accents to your packaging palette.
- A biohacking or founder community: keep the pharmacokinetics curve, set HALF_LIFE_DEFAULT to your group's average, and use the 7-day history as a shared morning review.

## FAQ

### How does the caffeine decay curve in the Caffeine Half-Life & Sleep Tracker actually calculate blood caffeine?
The Caffeine Half-Life & Sleep Tracker template models each logged drink with a 30-minute smooth rise to peak, then exponential decay using C(t) = sum of dose times 0.5 raised to (t minus t_i) divided by halfLife. It renders that curve as an SVG from 06:00 to 02:00 with a time scrubber, so you can see active caffeine and the projected bedtime residual for every logged espresso, pour-over, cold brew or matcha dose.

### Can I change the bedtime, daily caffeine limit and half-life to match my own body?
Yes. The Caffeine Half-Life & Sleep Tracker template exposes four variables in the prompt: BRAND for the app name, BEDTIME_DEFAULT for the target sleep time and milligram threshold, HALF_LIFE_DEFAULT for your metabolism rate, and DAILY_CAP for the daily intake ceiling. The app also includes a Personal Half-Life Calibrator that adjusts between 3.5h and 7.5h, and the chosen value persists in localStorage along with your drinks and 7-day history.

### What drink presets and custom logging options come with the Caffeine Half-Life & Sleep Tracker?
The Caffeine Half-Life & Sleep Tracker template includes a one-tap Drink Quick-Log Strip with Single Espresso at 63mg, Double Shot at 126mg, V60 Pour-Over at 160mg, Cold Brew at 200mg, Ceremonial Matcha at 70mg and Sencha at 35mg, plus a Custom Dose & Time picker for anything else. Logged drinks feed the live decay curve, the active caffeine readout, the sleep-safe cutoff clock and the 7-day intake history.

### How do I turn the Caffeine Half-Life & Sleep Tracker into a branded app for a coffee shop or wellness coach?
Start by setting BRAND and BRAND_SLUG so the app name and localStorage key prefix match your business, then rewrite the headlines, labels and drink presets in the content file for your menu or coaching program. Set BEDTIME_DEFAULT, HALF_LIFE_DEFAULT and DAILY_CAP to your recommended defaults, and keep the warm Steamed Oat Cream, Double-Espresso Ink and Crema Ochre palette or adjust it to your own brand colors.

### Does the Caffeine Half-Life & Sleep Tracker need a backend or account system to save drinks?
No. The Caffeine Half-Life & Sleep Tracker template is a static Vite and React build with no backend, server code or external APIs. Drinks, personal half-life, bedtime and 7-day summaries are persisted in the browser's localStorage under a key prefixed with BRAND_SLUG, so the app works offline after loading and builds to static files in a dist folder you can host anywhere.

### How do I build a caffeine Half-Life & sleep tracker website template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add caffeine-half-life-sleep-tracker, replace [BRAND], [BRAND_SLUG], [BEDTIME_DEFAULT] and [HALF_LIFE_DEFAULT] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the Caffeine Half-Life & Sleep Tracker website template demo?
The HalfCup — Caffeine Half-Life & Sleep Cutoff PWA case was built by Gemini 4 Neon in Antigravity. Each build used the published prompt with nothing added.

### What tech stack and pages does the Caffeine Half-Life & Sleep Tracker website template use?
Caffeine Half-Life & Sleep Tracker is a single-page website template tailored for habit tracker and health, built with React, Tailwind CSS and Vite and interactive chart, local storage and micro-interactions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the Caffeine Half-Life & Sleep Tracker website template free to use?
Caffeine Half-Life & Sleep Tracker is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the Caffeine Half-Life & Sleep Tracker website template work on mobile?
Yes. Every Caffeine Half-Life & Sleep Tracker build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All assets](../../README.md) · [More SaaS, AI & App Sites](../../categories/saas-ai-apps.md) · [Caffeine Half-Life & Sleep Tracker on VibeFather](https://vibefather.ai/templates/caffeine-half-life-sleep-tracker?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
