# Specular Glass Action Button

> Interactive optical glass CTA button studio with Fresnel rim light, async state morphing, and shadcn TSX.

<a href="https://vibefather.ai/components/specular-glass-action-button?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/specular-glass-action-button/2da8ec02-671d-4f09-a21d-0742259ea54a/webp.2b22135fde.webp" width="100%" alt="Specular Glass Action Button — Optical Glass CTA Button with Fresnel Rim built by Claude Opus 5.6"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/components/specular-glass-action-button?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Specular Glass Action Button is a standalone atomic UI component studio built around one high-craft primary call-to-action button that is immediately playable above the fold. Instead of burying a control inside a crowded marketing site or a sprawling design system gallery, the entire viewport operates as a precision optical workbench centered on a single generously scaled interactive button. Moving the pointer across the surface traces a live Fresnel specular rim light along the rounded bevel, shifts an internal caustic highlight, and applies a damped magnetic micro-pull driven by requestAnimationFrame spring physics. Pressing the control triggers a weighted physical detent with crisp shadow compression and an optional Web Audio API mechanical click, followed by a seamless idle-to-loading-to-success morph featuring an SVG orbital progress arc, a path-drawn confirmation checkmark, radial vector sparkle ticks, and a gentle harmonic completion chime. Designers and front-end engineers can audition four distinct surface materials on demand—Liquid Glass, Obsidian Glow, Swiss Paper, and Brushed Brass—against Light, Dark, and Gradient studio backdrops. A minimal floating inspector strip directly beneath the stage exposes live controls for size, button label, Fresnel light intensity, and lifecycle state locking. When the finish feels right, a collapsible bottom code drawer reveals production-ready, self-contained React, Tailwind CSS v4, and shadcn-compatible TSX alongside a live-synced usage snippet and token sheet ready for one-click copy. Swap the brand, default action copy, and accent variable to turn the studio into a tailored component showcase for any developer tool, SaaS workflow, or digital storefront.

| | |
|---|---|
| Asset kind | [Standalone UI Component](../README.md) |
| Style | Glass, Dark, Minimal |
| Effects | Micro-interactions, Cursor Effects, Tactile Sound |
| Stack | Vite 6 + React 19 + TypeScript + Tailwind CSS v4 + lucide-react + @tailwindcss/vite + clsx |
| shadcn CLI | `npx shadcn@latest add https://vibefather.ai/r/specular-glass-action-button.json` |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Claude Code |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/components/specular-glass-action-button?case=2da8ec02-671d-4f09-a21d-0742259ea54a&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/specular-glass-action-button/2da8ec02-671d-4f09-a21d-0742259ea54a/shot_desktop.43038ef89f.webp" width="100%" alt="Specular Glass Action Button — Edge cloud deploy CTA, built by Claude Opus 5.6 in Claude Code"></a><br>
<b>Edge cloud deploy CTA</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Claude Code · <a href="https://vibefather.ai/components/specular-glass-action-button?case=2da8ec02-671d-4f09-a21d-0742259ea54a&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Studio or product name shown in the minimal top bar | Vetra Cloud |
| `[CTA_LABEL]` | Default idle button label | Publish Release |
| `[LOADING_LABEL]` | Label shown while the button is in its loading morph state | Verifying Build |
| `[SUCCESS_LABEL]` | Label shown when the button morphs into its confirmed state | Release Live |
| `[ACCENT_HEX]` | Primary prism accent hex color used for Fresnel highlights and active controls | #2563EB |

## How to use it

1. Install directly with `npx shadcn@latest add https://vibefather.ai/r/specular-glass-action-button.json`, or copy [prompt.md](prompt.md) / run `npx vibefather add specular-glass-action-button`.
2. Replace the `[VARIABLES]` with your own brand, labels and palette.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent to adapt to React, Vue, Svelte or plain HTML. [DESIGN.md](DESIGN.md) holds the standalone tokens.

## Make it yours

- A developer tool launch page: set the brand to your product, make the idle label your primary action, and keep the success state as the confirmation message.
- A design system showcase: point the accent color at your brand token and use the four material finishes to present button variants for your component library.
- A SaaS workflow demo: rename the loading and success labels to match your onboarding steps so visitors feel the async state morph before signing up.
- A digital storefront checkout: swap the labels for add-to-cart and order confirmed, and use the Brushed Brass finish for a premium product feel.

## FAQ

### What does the Specular Glass Action Button actually do when you move the cursor over it?
Moving the pointer across the Specular Glass Action Button traces a live Fresnel rim light along the rounded bevel, shifts an internal caustic highlight, and applies a damped magnetic pull of up to six pixels driven by spring physics. Pressing it triggers a weighted detent with shadow compression, then morphs from idle to loading to success with an orbital progress arc, a drawn checkmark and radial sparkle ticks.

### Can I hear the click sound, and how do I turn it off?
The Specular Glass Action Button synthesizes its own audio with the browser Web Audio API, so there are no audio files to host. A short filtered noise burst and oscillator give the mechanical detent click, a soft tick plays on hover and pill switches, and a dual-sine chime marks success. Audio starts only after a user gesture and the floating Controls popover has an SFX toggle to mute it.

### How do I change the button label, brand name and accent color in the Specular Glass Action Button?
The Specular Glass Action Button keeps its default copy in one content file, so editing the brand name, the idle label, the loading label and the success label updates the whole studio and the generated code strings together. The accent color drives the Fresnel highlights and active controls. You can also audition the label and Fresnel intensity live in the floating inspector before copying code.

### Is the Specular Glass Action Button free to use, and what do I get without a paid plan?
The Specular Glass Action Button is a free template on VibeFather. Its prompt and DESIGN.md are free for personal, non-commercial use under CC BY-NC 4.0. Commercial or client work needs Pro, and the source code of the demos comes with Pro. The live demo, the four material finishes and the copyable code snippets are all visible on the page.

### Which material finishes and studio backdrops can I compare in the Specular Glass Action Button?
The Specular Glass Action Button offers four surface materials: Liquid Glass, Obsidian Glow, Swiss Paper and Brushed Brass. Each can be viewed against Light, Dark and Gradient studio backdrops from the floating Controls popover. Swiss Paper switches the capsule to crisp architectural corners while the other three keep full capsule geometry, so you can judge the finish and shape on the same button.

### How do I install or reuse the Specular Glass Action Button UI component in my project?
Run npx shadcn@latest add https://vibefather.ai/r/specular-glass-action-button.json for direct React + Tailwind integration, or copy the prompt (npx vibefather add specular-glass-action-button) and replace [BRAND], [CTA_LABEL], [LOADING_LABEL] and [SUCCESS_LABEL] inside Claude Code, Cursor, or Codex.

### Does Specular Glass Action Button work with Vue, Svelte, Ant Design, or non-shadcn apps?
Yes. Alongside React/Tailwind source and shadcn Registry JSON, Specular Glass Action Button includes a framework-agnostic prompt and Google Labs DESIGN.md tokens so any AI coding agent can adapt the exact physics, surfaces, and states to your stack.

### Can I use Specular Glass Action Button in personal and commercial projects?
Specular Glass Action Button's live demo, prompt, DESIGN.md, and shadcn Registry endpoint are free for personal non-commercial projects under CC BY-NC 4.0. Commercial apps and client delivery require VibeFather Pro.

---

[← All assets](../../README.md) · [All UI components](../README.md) · [Specular Glass Action Button on VibeFather](https://vibefather.ai/components/specular-glass-action-button?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
