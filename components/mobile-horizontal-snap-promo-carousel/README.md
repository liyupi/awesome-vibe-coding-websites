# Mobile Horizontal Snap Promo Carousel <sup>PRO</sup>

> Standalone zero-chrome horizontal scroll-snap promo carousel with center-scale parallax, vector cards, and morphing pill dots.

<a href="https://vibefather.ai/components/mobile-horizontal-snap-promo-carousel?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/mobile-horizontal-snap-promo-carousel/b3553d0b-b808-42f0-b0e5-c2499a6dbcdf/webp.dac16d9d99.webp" width="100%" alt="Mobile Horizontal Snap Promo Carousel — Tonal Mobile Horizontal Snap Promo Carousel built by Claude Opus 5.6"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/components/mobile-horizontal-snap-promo-carousel?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

This standalone mobile horizontal scroll-snap promo carousel component sits alone on a pure zero-chrome daylight studio stage so designers and frontend engineers can inspect its drag physics, card proportions, and parallax craft without page clutter. Centered on a crisp #F5F7FA backdrop at generous scale, the carousel opens on Card 2 of 5 so both adjacent cards peek symmetrically at reduced scale and opacity. Dragging with mouse or touch, scrolling horizontally, tapping peeking neighbors, or pressing arrow keys snaps smoothly between five tonal-expressive vector feature cards—each styled with rich layered gradients, frosted pill badges, bespoke geometric SVG illustrations that shift gently with scroll-linked counter-parallax, concise single-line descriptions, and interactive card action pills. Directly beneath the track sits a morphing pill-dot pagination bar where the active indicator elongates into an animated progress capsule paired with a discreet play/pause auto-advance toggle and optional Web Audio snap detent ticks. Every optional inspector control lives tucked inside a compact floating Controls and Code pill pinned at fixed bottom-4 right-4 with data-vf-stage-chrome, exposing live props sliders for auto-advance cadence, parallax intensity, card gap, studio surface tint, sound toggle, and a copyable TSX component drawer. Swap the brand name, primary hero card headline, accent badge, and default auto-advance interval variables to drop the carousel cleanly into any mobile app onboarding, storefront, or feature showcase.

| | |
|---|---|
| Asset kind | [Standalone UI Component](../README.md) |
| Style | Dynamic Tonal Pill UI, Frosted Daylight Product, Minimal |
| Effects | Drag & Physics, Parallax, Micro-interactions |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| shadcn CLI | `npx shadcn@latest add https://vibefather.ai/r/mobile-horizontal-snap-promo-carousel.json` |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Claude Code |
| Access | Pro — brief, stack and variables are public; [full prompt & source with VibeFather Pro](https://vibefather.ai/components/mobile-horizontal-snap-promo-carousel?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/components/mobile-horizontal-snap-promo-carousel?case=b3553d0b-b808-42f0-b0e5-c2499a6dbcdf&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/mobile-horizontal-snap-promo-carousel/b3553d0b-b808-42f0-b0e5-c2499a6dbcdf/shot_desktop.de5ce61a9c.webp" width="100%" alt="Mobile Horizontal Snap Promo Carousel — Creative app feature carousel, built by Claude Opus 5.6 in Claude Code"></a><br>
<b>Creative app feature carousel</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Claude Code · <a href="https://vibefather.ai/components/mobile-horizontal-snap-promo-carousel?case=b3553d0b-b808-42f0-b0e5-c2499a6dbcdf&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Product suite name | Veloa |
| `[HERO_CARD_TITLE]` | Center featured card title | Adaptive Focus Timer |
| `[HERO_CARD_BADGE]` | Center featured card pill label | Editor's Pick |
| `[AUTOPLAY_MS]` | Default auto-advance interval (ms) | 3800 |

## How to use it

1. Install via your Pro `@vibefather` shadcn Registry or get the full prompt on the [component page](https://vibefather.ai/components/mobile-horizontal-snap-promo-carousel?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto).
2. Replace the `[VARIABLES]` with your own brand, labels and palette.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent to adapt to React, Vue, Svelte or plain HTML. [DESIGN.md](DESIGN.md) holds the standalone tokens.

## Make it yours

- A mobile app onboarding flow: set BRAND to your app name, replace the five card headlines with your first-run steps, and turn auto-advance off so new users drag at their own pace.
- A subscription storefront feature strip: swap the vector illustrations for your plan artwork, rewrite the card descriptions as plan benefits, and link each card's action pill to a signup page.
- A design-system showcase: keep the studio backdrop, set the hero badge to your component status, and use the parallax and gap sliders to demonstrate motion tokens to your team.
- A product launch teaser: point BRAND at your release, make the centered card the flagship feature, and shorten the auto-advance interval so the five highlights cycle quickly on a kiosk screen.

## FAQ

### What variables do I change to rebrand the Mobile Horizontal Snap Promo Carousel?
The Mobile Horizontal Snap Promo Carousel exposes four variables: BRAND sets the product suite name used in card tags and the code snippet, HERO_CARD_TITLE sets the headline on the centered card, HERO_CARD_BADGE sets its top-left pill label, and AUTOPLAY_MS sets how long each slide holds when auto-advance is on. The prompt asks you to rewrite the card descriptions and labels to match your new values, keeping the same length and tone.

### How does the drag and snap interaction work in this carousel?
The Mobile Horizontal Snap Promo Carousel uses horizontal scroll-snap, so you can drag with a mouse or finger, scroll sideways, tap a peeking neighbor card, or press the arrow keys, and the track settles on the nearest card. The active card scales up while neighbors sit smaller and more transparent, and the artwork inside each card shifts with a scroll-linked counter-parallax so the illustrations move at a different rate than the card.

### Can I turn off the snap sound and the auto-advance in the carousel?
Both are optional and controlled from the floating Controls and Code pill pinned at the bottom right. The pill exposes sliders for auto-advance cadence, parallax intensity and card gap, a studio surface tint control, and a sound toggle for the quiet Web Audio snap tick, which only starts after the first user interaction. The pagination bar also carries a play/pause toggle for auto-advance.

### Is the Mobile Horizontal Snap Promo Carousel a full website or a single component?
The Mobile Horizontal Snap Promo Carousel is a single standalone component, not a full website: one page that places the carousel alone on a plain light studio backdrop so you can judge its drag physics, card proportions and parallax without surrounding page clutter. The prompt keeps the carousel isolated from the card content and the copyable source snippet, so you can lift it into a larger site.

### Can I use the Mobile Horizontal Snap Promo Carousel for a client project?
The Mobile Horizontal Snap Promo Carousel is a Pro template, so its full prompt and the demo source code come with a Pro membership, and commercial and client work requires Pro. The brief, stack and variables are shown publicly on the template page, and the live demo built with Claude Code and Claude Opus 5.6 is free to try before you decide.

### How do I install or reuse the Mobile Horizontal Snap Promo Carousel UI component in my project?
Run npx shadcn@latest add https://vibefather.ai/r/mobile-horizontal-snap-promo-carousel.json for direct React + Tailwind integration, or copy the full Pro prompt (npx vibefather add mobile-horizontal-snap-promo-carousel) and replace [BRAND], [HERO_CARD_TITLE], [HERO_CARD_BADGE] and [AUTOPLAY_MS] inside Claude Code, Cursor, or Codex.

### Does Mobile Horizontal Snap Promo Carousel work with Vue, Svelte, Ant Design, or non-shadcn apps?
Yes. Alongside React/Tailwind source and shadcn Registry JSON, Mobile Horizontal Snap Promo Carousel includes a framework-agnostic prompt and Google Labs DESIGN.md tokens so any AI coding agent can adapt the exact physics, surfaces, and states to your stack.

### Is the Mobile Horizontal Snap Promo Carousel component free or Pro?
You can play with the live Mobile Horizontal Snap Promo Carousel demo and copy its DESIGN.md for free. The complete prompt, downloadable source code, private shadcn Registry access, and commercial client-delivery license come with VibeFather Pro.

---

[← All assets](../../README.md) · [All UI components](../README.md) · [Mobile Horizontal Snap Promo Carousel on VibeFather](https://vibefather.ai/components/mobile-horizontal-snap-promo-carousel?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
