# 3D Specular Membership Card <sup>PRO</sup>

> 3D optical glass and brushed-metal membership card studio with cursor tilt, foil sheen, and TSX export.

<a href="https://vibefather.ai/components/3d-specular-membership-card?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/3d-specular-membership-card/3cb7ca79-3189-4f9e-955b-653a477b8146/webp.c92dad8704.webp" width="100%" alt="3D Specular Membership Card — 3D Optical Glass Card Component Studio built by Claude Opus 5.6"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/components/3d-specular-membership-card?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

This standalone atomic UI component studio showcases a generously scaled, interactive 3D specular membership card floating above the fold on a responsive studio stage. Designed for frontend engineers, design engineers, and product designers crafting founder passes, developer credentials, or hardware-inspired access keys, the component combines spring-damped pointer and touch tilt physics with layered depth parallax, procedural brushed-metal grain, and cursor-tracking prismatic foil diffraction. Clicking the card or pressing Space smoothly rotates it 180 degrees to reveal an etched verification back face with an inline geometric optical matrix and metallic security seal. A minimal top studio bar switches cleanly between Ambient Gradient, Dark Studio, and Light Gallery backdrops and toggles optional Web Audio synthesized tactile clicks that honor user gesture rules. Beneath the stage, a compact control dock lets visitors switch between four distinct finishes—Optical Prism, Brushed Titanium, Obsidian Chrome, and Solar Amber—while tuning tilt depth, foil intensity, glass refraction, and gentle auto-orbit motion in real time. A slide-up bottom code drawer dynamically reflects the active preset and prop values across clean React TSX, Tailwind CSS v4, and shadcn-compatible usage tabs with one-click copy and custom syntax highlighting. All brand copy, pass codes, and member labels live in a single content file so teams can adapt the credential to any membership club, developer tier, or product launch in minutes without touching core physics.

| | |
|---|---|
| Asset kind | [Standalone UI Component](../README.md) |
| Style | Glass, Dark, Luxury |
| Effects | 3D / WebGL, Micro-interactions, Tactile Sound |
| Stack | Vite 6 + React 19 + TypeScript + Tailwind CSS 4 + motion + lucide-react + @tailwindcss/vite |
| shadcn CLI | `npx shadcn@latest add https://vibefather.ai/r/3d-specular-membership-card.json` |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Claude Code |
| Access | Pro — brief, stack and variables are public; [full prompt & source with VibeFather Pro](https://vibefather.ai/components/3d-specular-membership-card?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/components/3d-specular-membership-card?case=3cb7ca79-3189-4f9e-955b-653a477b8146&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/3d-specular-membership-card/3cb7ca79-3189-4f9e-955b-653a477b8146/shot_desktop.408b21a050.webp" width="100%" alt="3D Specular Membership Card — Meridian optical studio pass, built by Claude Opus 5.6 in Claude Code"></a><br>
<b>Meridian optical studio pass</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Claude Code · <a href="https://vibefather.ai/components/3d-specular-membership-card?case=3cb7ca79-3189-4f9e-955b-653a477b8146&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Studio or club brand name | MERIDIAN LAB |
| `[STUDIO_TITLE]` | Component studio header title | Specular Card Studio |
| `[MEMBER_NAME]` | Default cardholder name | Elena Vance |
| `[TIER_LABEL]` | Membership tier badge | FOUNDER KEY |
| `[PASS_CODE]` | Credential serial code | MRD-8420-K9X |

## How to use it

1. Install via your Pro `@vibefather` shadcn Registry or get the full prompt on the [component page](https://vibefather.ai/components/3d-specular-membership-card?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto).
2. Replace the `[VARIABLES]` with your own brand, labels and palette.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent to adapt to React, Vue, Svelte or plain HTML. [DESIGN.md](DESIGN.md) holds the standalone tokens.

## Make it yours

- A founder community: set the brand to your collective, change the tier label to Founder Key and the pass code to a short serial, then copy the TSX into your member portal.
- A hardware access key: use Obsidian Chrome with a Light Gallery backdrop and lower glass refraction so the card reads as a physical device credential on a product page.
- A developer tier badge: replace the member name with a plan name, switch to Brushed Titanium and keep the verification back face as a tier detail panel for your pricing page.
- A product launch pass: set Solar Amber and Ambient Gradient, tune foil intensity up, and embed the exported component above the fold of a launch announcement page.

## FAQ

### How do I change the name, tier and pass code printed on the 3D membership card?
Every piece of card copy lives in one content file, so you swap the brand, studio title, member name, tier label and pass code in a single place and the whole studio updates. The default values are MERIDIAN LAB, Specular Card Studio, Elena Vance, FOUNDER KEY and MRD-8420-K9X. Keep the pass code alphanumeric and non-payment, and no dates, then check the front and back faces on mobile.

### Can I get the membership card component as React and Tailwind code I can drop into my own project?
The studio includes a code drawer that reflects the active finish and prop values as React TSX, Tailwind CSS v4 and shadcn-compatible usage tabs, with one-click copy and syntax highlighting. The exported TSX is self-contained with no external CDN links, so you can paste the card into an existing React project and keep the spring tilt physics and flip animation.

### What finishes and backdrop themes can I switch the 3D card between?
The control dock switches the card between four finishes: Optical Prism, Brushed Titanium, Obsidian Chrome and Solar Amber. The top studio bar switches the backdrop between Ambient Gradient, Dark Studio and Light Gallery, and the same dock tunes tilt depth, foil intensity, glass refraction and gentle auto-orbit motion in real time. The code drawer follows whichever finish and values are active.

### How does the card flip and tilt interaction actually work?
The 3D Specular Membership Card uses spring-damped pointer and touch tilt physics with layered depth parallax, procedural brushed-metal grain and cursor-tracking prismatic foil diffraction. Clicking the card or pressing Space rotates it 180 degrees to reveal an etched verification back face with an inline geometric optical matrix and metallic security seal. Optional synthesized Web Audio clicks follow user gesture rules, and reduced-motion preferences are respected.

### Can I use this card component for a client project or a paid membership club?
The 3D Specular Membership Card is a Pro template, so commercial and client use is covered by Pro membership. Pro members see the brief, stack and variables publicly and get the full prompt plus the demo source code. Free templates' prompts and every DESIGN.md are for personal, non-commercial use under CC BY-NC 4.0, so a paid club pass needs Pro.

### How do I install or reuse the 3D Specular Membership Card UI component in my project?
Run npx shadcn@latest add https://vibefather.ai/r/3d-specular-membership-card.json for direct React + Tailwind integration, or copy the full Pro prompt (npx vibefather add 3d-specular-membership-card) and replace [BRAND], [STUDIO_TITLE], [MEMBER_NAME] and [TIER_LABEL] inside Claude Code, Cursor, or Codex.

### Does 3D Specular Membership Card work with Vue, Svelte, Ant Design, or non-shadcn apps?
Yes. Alongside React/Tailwind source and shadcn Registry JSON, 3D Specular Membership Card includes a framework-agnostic prompt and Google Labs DESIGN.md tokens so any AI coding agent can adapt the exact physics, surfaces, and states to your stack.

### Is the 3D Specular Membership Card component free or Pro?
You can play with the live 3D Specular Membership Card demo and copy its DESIGN.md for free. The complete prompt, downloadable source code, private shadcn Registry access, and commercial client-delivery license come with VibeFather Pro.

---

[← All assets](../../README.md) · [All UI components](../README.md) · [3D Specular Membership Card on VibeFather](https://vibefather.ai/components/3d-specular-membership-card?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
