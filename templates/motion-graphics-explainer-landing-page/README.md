# Motion Graphics Explainer Landing Page <sup>PRO</sup>

> An app landing page whose hero is a 60-second explainer film drawn live in code, with a real player.

<a href="https://vibefather.ai/templates/motion-graphics-explainer-landing-page?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/motion-graphics-explainer-landing-page/e0f3222a-8041-4f18-afe2-159db2f9ff4c/webp.7e21e2a6bf.webp" width="100%" alt="Motion Graphics Explainer Landing Page — App Landing Page with Code-Drawn Explainer built by Claude Fable 5.2 and Claude Opus 5.5"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/motion-graphics-explainer-landing-page?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文译文](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md)

Motion Graphics Explainer Landing Page is a single-page app landing page whose hero is a film rather than a screenshot. A 60-second explainer plays inside a player frame, drawn live in the browser from inline SVG and a small canvas, with no video file behind it. The default content tells the story of Burble, an invented app that turns rambling voice memos into finished to-do lists, in five chapters: the ramble, the tap, the words, the sort and the list. Paused on its first frame, the film is a finished poster, so the page looks complete before anyone presses play. The player is a real one. Visitors can play and pause, scrub a timeline split into five chapter segments, jump with the keyboard, toggle captions, mute a soundtrack that is synthesized in the browser, and replay. Because everything on screen is derived from one timeline, any frame can be reached by scrubbing. Below the hero, four feature sections reuse scenes from the film as looping illustrations that start when they scroll into view, followed by beta numbers, three pricing tiers, an FAQ accordion and an early-access sign-up. The look is flat motion design: tomato and cobalt in large fields and shapes on cream, ink black type and outlines, a chunky condensed display face, and no gradients, shadows or photos. Motion follows a 120 BPM grid with named easing curves and holds between beats. Visitors who prefer reduced motion get a five-frame storyboard instead. It suits indie hackers and founders launching an app, tool or service that is easier to show than to describe. To adapt it, change the brand, the one-line product description, the audience, the two-sentence headline, the five chapter labels and the price; the prompt asks the builder to rewrite the film's words, captions and task cards to match while keeping the timing, palette and compositions.

| | |
|---|---|
| Category | [Interactive Explainers & Slides](../../README.md#interactive-explainers--slides) |
| Site type | [Interactive Explainer](../../types/explainer.md), [App Landing](../../types/app-landing.md) |
| Style | [Swiss](../../styles/swiss.md), [Playful](../../styles/playful.md) |
| Effects | Text Animation, Scroll Animation, Micro-interactions |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + gsap + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Fable 5.2](../../models/claude-fable-5-2.md) in Claude Code, <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.5](../../models/claude-opus-5-5.md) in Claude Code |
| Access | Pro — brief, stack and variables are public; [full prompt with VibeFather Pro](https://vibefather.ai/templates/motion-graphics-explainer-landing-page?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/motion-graphics-explainer-landing-page?case=e0f3222a-8041-4f18-afe2-159db2f9ff4c&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/motion-graphics-explainer-landing-page/e0f3222a-8041-4f18-afe2-159db2f9ff4c/shot_desktop.9413d97aba.webp" width="100%" alt="Motion Graphics Explainer Landing Page — Voice memo to-do app, built by Claude Fable 5.2 in Claude Code"></a><br>
<b>Voice memo to-do app</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Fable 5.2 in Claude Code · <a href="https://vibefather.ai/templates/motion-graphics-explainer-landing-page?case=e0f3222a-8041-4f18-afe2-159db2f9ff4c&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/motion-graphics-explainer-landing-page?case=f72a6d28-078a-4e1c-acf7-4bd3ca05519b&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/motion-graphics-explainer-landing-page/f72a6d28-078a-4e1c-acf7-4bd3ca05519b/shot_desktop.f2dcbe65ca.webp" width="100%" alt="Motion Graphics Explainer Landing Page — Site punch-list app, built by Claude Opus 5.5 in Claude Code"></a><br>
<b>Site punch-list app</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.5 in Claude Code · <a href="https://vibefather.ai/templates/motion-graphics-explainer-landing-page?case=f72a6d28-078a-4e1c-acf7-4bd3ca05519b&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | App name | Burble |
| `[PRODUCT]` | What it is, in one line | an app that turns rambling voice memos into finished to-do lists |
| `[AUDIENCE]` | Who it is for | people who think out loud: freelancers, parents and team leads with a full week |
| `[HEADLINE]` | Poster headline | Say it messy. Get it sorted. |
| `[CHAPTERS]` | Five chapter labels | The ramble, The tap, The words, The sort, The list |
| `[PRO_PRICE]` | Middle plan price per month | $6 |

## How to use it

1. Get the full prompt on the [template page](https://vibefather.ai/templates/motion-graphics-explainer-landing-page?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) (VibeFather Pro), or read the public part in [prompt.md](prompt.md).
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A freelance bookkeeping service: set BRAND to your practice, rewrite the five chapters around messy receipts becoming a clean monthly report, and point the early-access form at your enquiry list.
- A site punch-list app for builders: keep the film's five beats, swap the task cards for snag items and rename the pricing tiers to match your plans.
- A language-learning tool: use HEADLINE for a two-line promise, retime captions so each chapter shows a phrase becoming a sentence, and link the sign-up to your waitlist.
- A team-lead productivity app: set AUDIENCE to managers, rewrite the ramble words and transcript for meeting notes, and adjust PRO_PRICE for your middle plan.

## FAQ

### How do I change the explainer film to tell my own product's story?
The Motion Graphics Explainer Landing Page template keeps every word in one content file, including the film's captions with their start and end times, the five chapter labels, the transcript and the task cards. Change BRAND, PRODUCT, AUDIENCE, HEADLINE and CHAPTERS, then rewrite the film's words and captions to match while keeping the same lengths, counts and timing so the 60-second timeline still fits.

### Is there a real video file behind the hero explainer?
No. The Motion Graphics Explainer Landing Page template draws its 60-second explainer live in the browser from inline SVG and one small canvas, with no video, image or audio files. The soundtrack is synthesized with the Web Audio API only when a visitor presses Play. Because every element is derived from one master timeline, scrubbing to any point redraws the same frame.

### Can visitors skip the film and still understand the product?
Yes. The Motion Graphics Explainer Landing Page template pauses the film on its first frame, which is a finished poster with the headline, shapes and product name, so the first screen reads as a complete still before anyone presses play. Visitors who prefer reduced motion get a five-frame storyboard instead, and the feature sections below reuse scenes from the film as looping illustrations.

### What can visitors do with the explainer player controls?
The Motion Graphics Explainer Landing Page template ships a working player: play and pause, a timeline split into five chapter segments you can scrub, keyboard jumps, captions, a mute toggle for the synthesized soundtrack and replay. Any frame can be reached by scrubbing, and the active chapter and caption follow the master timeline, so seeking to a time draws exactly the same frame as playing to it.

### How do I adapt the Motion Graphics Explainer Landing Page for a service instead of an app?
The Motion Graphics Explainer Landing Page template suits any product or service that is easier to show than to describe. Set BRAND and PRODUCT to your offer, rewrite AUDIENCE for your customers, keep the five chapters in the same order (problem, capture, input to text, sorting, payoff) and replace the task cards, beta numbers, three pricing tiers, FAQ and early-access sign-up with your own copy.

### How do I build a motion graphics explainer landing page with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add motion-graphics-explainer-landing-page, replace [BRAND], [PRODUCT], [AUDIENCE] and [HEADLINE] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the Motion Graphics Explainer Landing Page demo?
The Voice memo to-do app case was built by Claude Fable 5.2 in Claude Code; the Site punch-list app case was built by Claude Opus 5.5 in Claude Code. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the Motion Graphics Explainer Landing Page template use?
Motion Graphics Explainer Landing Page is a single-page site built with React, GSAP and Tailwind CSS, with text animation, scroll animation and micro-interactions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the Motion Graphics Explainer Landing Page template free to use?
Motion Graphics Explainer Landing Page is a Pro template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the Motion Graphics Explainer Landing Page template work on mobile?
Yes. Every Motion Graphics Explainer Landing Page build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

## Credits

- Inspired by [Post about a motion-graphics explainer film drawn entirely in code by an AI model from a short prompt](https://agihunt.info/en/p/1a1c1b7a7367252d9ae2c698d71) by @MatthewBerman
- Everything in the demos — code, copy and imagery — was generated for VibeFather; nothing was copied from the source of inspiration.

---

[← All templates](../../README.md) · [More Interactive Explainers & Slides](../../README.md#interactive-explainers--slides) · [Motion Graphics Explainer Landing Page on VibeFather](https://vibefather.ai/templates/motion-graphics-explainer-landing-page?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
