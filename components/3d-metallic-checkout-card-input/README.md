# 3D Metallic Checkout Card Input <sup>PRO</sup>

> Interactive 3D anisotropic metallic payment card with auto-flip CVV reveal, live network detection, and tactile sound.

<a href="https://vibefather.ai/components/3d-metallic-checkout-card-input?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/3d-metallic-checkout-card-input/22e433ea-3930-4106-8172-ed5a5868882c/webp.7050c7f280.webp" width="100%" alt="3D Metallic Checkout Card Input — Luxury 3D Metallic Card Checkout Component built by Claude Opus 5.6"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/components/3d-metallic-checkout-card-input?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

A standalone Pure Studio Stage checkout card component built for SaaS billing flows, fintech dashboards, and high-trust digital storefronts. Centered on a uniform deep obsidian canvas with generous breathing room, the component pairs a sculpted 3D brushed-metal payment card directly above a compact synchronized input tray. Moving the pointer across the card tilts it smoothly in real-time 3D perspective while sweeping an anisotropic champagne-gold specular sheen across chamfered metallic edges. Typing into the card number field auto-groups digits in monospaced clusters and detects three original fictional payment networks (Aurelia, Meridian, and Solstice), cross-fading bespoke geometric SVG marks and subtle finish accents in real time. Cardholder name and MM/YY expiry mirror instantly onto the embossed metallic face, while focusing the CVV input smoothly flips the entire card 180 degrees along its Y-axis to expose a brushed-gold magnetic strip, hatched signature band, and backlit CVV cutout window. Subtle user-gesture Web Audio mechanical key clicks, card-flip metallic sweeps, and authorization chimes reinforce every interaction. Swap the issuer wordmark, sample card details, alloy finish, or checkout amount in a single content file, and copy the decoupled shadcn/Tailwind React TypeScript snippet directly from the collapsible corner drawer.

| | |
|---|---|
| Asset kind | [Standalone UI Component](../README.md) |
| Style | Luxury, Dark, Tactile |
| Effects | 3D / WebGL, Micro-interactions, Tactile Sound |
| Stack | Vite 6 + React 19 + TypeScript + Tailwind CSS 4 + lucide-react + @tailwindcss/vite |
| shadcn CLI | `npx shadcn@latest add https://vibefather.ai/r/3d-metallic-checkout-card-input.json` |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Claude Code |
| Access | Pro — brief, stack and variables are public; [full prompt & source with VibeFather Pro](https://vibefather.ai/components/3d-metallic-checkout-card-input?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/components/3d-metallic-checkout-card-input?case=22e433ea-3930-4106-8172-ed5a5868882c&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/3d-metallic-checkout-card-input/22e433ea-3930-4106-8172-ed5a5868882c/shot_desktop.a168c9ed65.webp" width="100%" alt="3D Metallic Checkout Card Input — Vespera Private Aurelia, built by Claude Opus 5.6 in Claude Code"></a><br>
<b>Vespera Private Aurelia</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Claude Code · <a href="https://vibefather.ai/components/3d-metallic-checkout-card-input?case=22e433ea-3930-4106-8172-ed5a5868882c&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Fictional card issuer wordmark | Vespera Private |
| `[DEFAULT_NUMBER]` | Pre-filled 16-digit fictional card number | 4829 6104 7392 8410 |
| `[DEFAULT_HOLDER]` | Pre-filled fictional cardholder name | ELENA VANCE |
| `[DEFAULT_EXPIRY]` | Pre-filled MM/YY expiry | 08/29 |
| `[DEFAULT_CVV]` | Pre-filled 3-digit security code | 482 |
| `[PRIMARY_CTA]` | Checkout authorization button label | Authorize $240.00 |

## How to use it

1. Install via your Pro `@vibefather` shadcn Registry or get the full prompt on the [component page](https://vibefather.ai/components/3d-metallic-checkout-card-input?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto).
2. Replace the `[VARIABLES]` with your own brand, labels and palette.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent to adapt to React, Vue, Svelte or plain HTML. [DESIGN.md](DESIGN.md) holds the standalone tokens.

## Make it yours

- A fintech onboarding flow: set the issuer wordmark to your brand, pre-fill a sample card, and wire the authorize button to your account creation step.
- A subscription billing page: change the confirm label to your plan amount, keep the CVV flip, and connect the authorization state to your billing provider.
- A luxury digital storefront checkout: swap the alloy finish and network accents to match your brand palette, then place the card above your cart summary.
- A design-system demo for a product team: keep the fictional networks, use the finish controls to show variants, and embed the card as a living component reference.

## FAQ

### How does the card flip to reveal the CVV, and can I change what happens on focus?
The 3D Metallic Checkout Card Input flips the card 180 degrees along its Y-axis the moment the CVV field receives focus, exposing a brushed-gold magnetic strip, a hatched signature band and a backlit CVV window, then flips back when focus leaves. The flip is driven by CSS perspective transforms with backface visibility hidden, so you can adjust the rotation angle, duration or easing in the card component without touching the input tray.

### Can I use my own payment network names and logos instead of Aurelia, Meridian and Solstice?
Yes. The 3D Metallic Checkout Card Input detects networks from the first digit of the card number and cross-fades three original fictional marks: Aurelia for a leading 4, Meridian for 5, and Solstice for 6 or 3, falling back to Aurelia. To use your own names, accents and geometric marks, edit the network definitions and the mark components; keep the prefix mapping so detection still fires as the number is typed.

### Does the metallic card input play sounds, and how do I turn them off?
The 3D Metallic Checkout Card Input synthesizes its own audio with the Web Audio API and no audio files: a short mechanical key click on typing, a filtered metallic sweep on the card flip, a detent click on finish changes and a two-note confirmation chord on authorization. Sound only starts after a user gesture, and the mute toggle in the floating corner pill switches all of it off.

### Is the 3D Metallic Checkout Card Input a working payment form or just a visual demo?
The 3D Metallic Checkout Card Input is a front-end component, not a payment integration. It groups card digits, formats the expiry as MM/YY, validates locally and shows an authorization state, but it sends nothing to a processor. Connect its confirm action to your own payment provider or billing flow, and replace the fictional card data with values your checkout collects.

### How do I change the issuer name, card details and checkout amount in the template?
Every editable value lives in one content file: the issuer wordmark, the pre-filled card number, cardholder name, expiry and CVV, and the authorization button label such as Authorize $240.00. Change those and the card face, embossed name, expiry and confirm button all update. If your values differ, rewrite the supporting labels to match the same tone and length.

### How do I install or reuse the 3D Metallic Checkout Card Input UI component in my project?
Run npx shadcn@latest add https://vibefather.ai/r/3d-metallic-checkout-card-input.json for direct React + Tailwind integration, or copy the full Pro prompt (npx vibefather add 3d-metallic-checkout-card-input) and replace [BRAND], [DEFAULT_NUMBER], [DEFAULT_HOLDER] and [DEFAULT_EXPIRY] inside Claude Code, Cursor, or Codex.

### Does 3D Metallic Checkout Card Input work with Vue, Svelte, Ant Design, or non-shadcn apps?
Yes. Alongside React/Tailwind source and shadcn Registry JSON, 3D Metallic Checkout Card Input includes a framework-agnostic prompt and Google Labs DESIGN.md tokens so any AI coding agent can adapt the exact physics, surfaces, and states to your stack.

### Is the 3D Metallic Checkout Card Input component free or Pro?
You can play with the live 3D Metallic Checkout Card Input demo and copy its DESIGN.md for free. The complete prompt, downloadable source code, private shadcn Registry access, and commercial client-delivery license come with VibeFather Pro.

---

[← All assets](../../README.md) · [All UI components](../README.md) · [3D Metallic Checkout Card Input on VibeFather](https://vibefather.ai/components/3d-metallic-checkout-card-input?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
