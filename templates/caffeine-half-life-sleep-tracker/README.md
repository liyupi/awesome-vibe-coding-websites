# Caffeine Half-Life & Sleep Tracker <sup>PRO</sup>

> Zero-bezel warm espresso-paper mobile PWA logging daily coffee & matcha doses with live half-life decay curve and sleep cutoff timer.

<a href="https://vibefather.ai/templates/caffeine-half-life-sleep-tracker?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/caffeine-half-life-sleep-tracker/1d26b2e8-285d-4b05-8228-5df2ab4b16ef/webp.f600d8d2e6.webp" width="100%" alt="Caffeine Half-Life &amp; Sleep Tracker — Caffeine Half-Life &amp; Sleep Cutoff PWA built by Gemini 4 Neon"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/caffeine-half-life-sleep-tracker?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文译文](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md)

A serene, zero-bezel warm coffeehouse-paper mobile PWA built for coffee enthusiasts, founders, and sleep-conscious builders to track real-time blood caffeine levels and protect deep sleep. Styled in Steamed Oat Cream, Double-Espresso Ink, Crema Ochre, Matcha Sage, and Bedtime Indigo (strictly edge-to-edge on mobile with zero fake iPhone bezel, expanding cleanly to a 2-column centered layout on desktop), it pairs a 1-tap Drink Quick-Log Strip (Single Espresso 63mg, Double Shot 126mg, V60 Pour-Over 160mg, Cold Brew 200mg, Ceremonial Matcha 70mg, Sencha 35mg, plus Custom Dose & Time picker) with a live **Exponential Pharmacokinetics Decay Curve SVG** (`C(t) = Σ dose × 0.5^((t - t_i)/halfLife)`), displaying live Active Caffeine (mg), Projected Bedtime Residual (mg), Sleep-Safe Cutoff Clock, Personal Half-Life Calibrator (3.5h–7.5h), and a 7-day intake history persisted in `localStorage`.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) |
| Site type | [Mobile App](../../types/mobile-app.md) |
| Style | [Minimal](../../styles/minimal.md), [Warm](../../styles/warm.md), [Tactile](../../styles/tactile.md) |
| Effects | Micro-interactions, Local Storage, Interactive Chart |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/gemini.svg" width="13" height="13" alt=""> [Gemini 4 Neon](../../models/gemini-4-neon.md) in Antigravity |
| Access | Pro — brief, stack and variables are public; [full prompt with VibeFather Pro](https://vibefather.ai/templates/caffeine-half-life-sleep-tracker?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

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

- A specialty coffee roastery: set BRAND to your shop name, replace the quick-log strip with your house espresso and filter offerings, and tune DAILY_CAP to your recommended intake.
- A sleep coach or wellness practitioner: keep the decay curve, set BEDTIME_DEFAULT to each client's target bedtime, and adjust HALF_LIFE_DEFAULT to a conservative metabolism estimate.
- A matcha and tea studio: swap the espresso doses for your ceremonial matcha and sencha menu items, rename the brand slug, and keep the same half-life math.
- A founder bio-hacking their own routine: set BRAND to a personal handle, use the Custom Dose & Time picker for ad-hoc drinks, and calibrate the half-life over a week of logs.

## FAQ

### How does the caffeine half-life decay curve work in this sleep tracker?
The Caffeine Half-Life & Sleep Tracker template plots an exponential pharmacokinetics curve from 06:00 to 02:00 using the formula C(t) = sum of dose times 0.5 raised to (t minus dose time) divided by half-life. Each logged drink adds a 30-minute smooth rise to peak, then decays at your personal half-life. The SVG chart updates live and includes an interactive time scrubber so you can see active caffeine at any hour.

### Can I adjust the half-life to match my own caffeine metabolism?
Yes. The Caffeine Half-Life & Sleep Tracker template includes a Personal Half-Life Calibrator that ranges from 3.5 to 7.5 hours, with a default label of 5.2h Average Half-Life. Changing the calibrator recalculates the decay curve, active caffeine total and projected bedtime residual immediately. The setting persists in localStorage alongside your drink logs, so your metabolism estimate carries over between sessions on the same device.

### What drinks can I log and how does the one-tap quick log strip work?
The Caffeine Half-Life & Sleep Tracker template provides a one-tap Drink Quick-Log Strip with Single Espresso 63mg, Double Shot 126mg, V60 Pour-Over 160mg, Cold Brew 200mg, Ceremonial Matcha 70mg and Sencha 35mg. A Custom Dose & Time picker covers anything else. Tapping a drink records it at the current time, adds it to the decay curve and updates the Active Caffeine and Projected Bedtime Residual readouts.

### Where is my drink history stored and does it need a server or account?
The Caffeine Half-Life & Sleep Tracker template stores all drinks, your personal half-life, bedtime and 7-day summaries in the browser's localStorage under a key prefixed by the brand slug. There is no backend, no server code and no external API, so nothing leaves the device and no account is needed. Clearing browser data erases the history, so it stays on one browser on one device.

### How do I change the bedtime target and daily caffeine limit?
The Caffeine Half-Life & Sleep Tracker template exposes three variables in the prompt: BEDTIME_DEFAULT for the sleep target and milligram threshold badge, shown by default as 22:30 Bedtime with a 50 mg target, HALF_LIFE_DEFAULT for the metabolism label, and DAILY_CAP for the progress bar ceiling, defaulting to 320 mg Daily Limit. Set your own values and rewrite the matching headlines, labels and paragraphs before generating.

### How do I build a caffeine Half-Life & sleep tracker website template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add caffeine-half-life-sleep-tracker, replace [BRAND], [BRAND_SLUG], [BEDTIME_DEFAULT] and [HALF_LIFE_DEFAULT] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the Caffeine Half-Life & Sleep Tracker website template demo?
The HalfCup — Caffeine Half-Life & Sleep Cutoff PWA case was built by Gemini 4 Neon in Antigravity. Each build used the published prompt with nothing added.

### What tech stack and pages does the Caffeine Half-Life & Sleep Tracker website template use?
Caffeine Half-Life & Sleep Tracker is a single-page website template tailored for habit tracker and health, built with Tailwind CSS, React and Vite and micro-interactions, local storage and interactive chart. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the Caffeine Half-Life & Sleep Tracker website template free to use?
Caffeine Half-Life & Sleep Tracker is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the Caffeine Half-Life & Sleep Tracker website template work on mobile?
Yes. Every Caffeine Half-Life & Sleep Tracker build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) · [Caffeine Half-Life & Sleep Tracker on VibeFather](https://vibefather.ai/templates/caffeine-half-life-sleep-tracker?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
