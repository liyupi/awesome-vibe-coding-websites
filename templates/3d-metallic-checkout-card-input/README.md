# 3D Metallic Checkout Card Input <sup>PRO</sup>

> Interactive 3D anisotropic metallic payment card with auto-flip CVV reveal, live network detection, and tactile sound.

<a href="https://vibefather.ai/templates/3d-metallic-checkout-card-input?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/3d-metallic-checkout-card-input/22e433ea-3930-4106-8172-ed5a5868882c/webp.7050c7f280.webp" width="100%" alt="3D Metallic Checkout Card Input — Luxury 3D Metallic Card Checkout Component built by Claude Opus 5.6"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/3d-metallic-checkout-card-input?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

A standalone Pure Studio Stage checkout card component built for SaaS billing flows, fintech dashboards, and high-trust digital storefronts. Centered on a uniform deep obsidian canvas with generous breathing room, the component pairs a sculpted 3D brushed-metal payment card directly above a compact synchronized input tray. Moving the pointer across the card tilts it smoothly in real-time 3D perspective while sweeping an anisotropic champagne-gold specular sheen across chamfered metallic edges. Typing into the card number field auto-groups digits in monospaced clusters and detects three original fictional payment networks (Aurelia, Meridian, and Solstice), cross-fading bespoke geometric SVG marks and subtle finish accents in real time. Cardholder name and MM/YY expiry mirror instantly onto the embossed metallic face, while focusing the CVV input smoothly flips the entire card 180 degrees along its Y-axis to expose a brushed-gold magnetic strip, hatched signature band, and backlit CVV cutout window. Subtle user-gesture Web Audio mechanical key clicks, card-flip metallic sweeps, and authorization chimes reinforce every interaction. Swap the issuer wordmark, sample card details, alloy finish, or checkout amount in a single content file, and copy the decoupled shadcn/Tailwind React TypeScript snippet directly from the collapsible corner drawer.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) |
| Site type | [E-commerce](../../types/ecommerce.md), [SaaS](../../types/saas.md) |
| Style | [Luxury](../../styles/luxury.md), [Dark](../../styles/dark.md), [Tactile](../../styles/tactile.md) |
| Effects | 3D / WebGL, Micro-interactions, Tactile Sound |
| Stack | Vite 6 + React 19 + TypeScript + Tailwind CSS 4 + lucide-react + @tailwindcss/vite |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Claude Code |
| Access | Pro — brief, stack and variables are public; [full prompt with VibeFather Pro](https://vibefather.ai/templates/3d-metallic-checkout-card-input?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/3d-metallic-checkout-card-input?case=22e433ea-3930-4106-8172-ed5a5868882c&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/3d-metallic-checkout-card-input/22e433ea-3930-4106-8172-ed5a5868882c/shot_desktop.a168c9ed65.webp" width="100%" alt="3D Metallic Checkout Card Input — Vespera Private Aurelia, built by Claude Opus 5.6 in Claude Code"></a><br>
<b>Vespera Private Aurelia</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Claude Code · <a href="https://vibefather.ai/templates/3d-metallic-checkout-card-input?case=22e433ea-3930-4106-8172-ed5a5868882c&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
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

1. Get the full prompt on the [template page](https://vibefather.ai/templates/3d-metallic-checkout-card-input?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) (VibeFather Pro), or read the public part in [prompt.md](prompt.md).
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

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

### How do I build a 3D metallic checkout card input website template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add 3d-metallic-checkout-card-input, replace [BRAND], [DEFAULT_NUMBER], [DEFAULT_HOLDER] and [DEFAULT_EXPIRY] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the 3D Metallic Checkout Card Input website template demo?
The Vespera Private Aurelia case was built by Claude Opus 5.6 in Claude Code. Each build used the published prompt with nothing added.

### What tech stack and pages does the 3D Metallic Checkout Card Input website template use?
3D Metallic Checkout Card Input is a single-page website template tailored for selling online and showcasing work, built with React and Tailwind CSS and 3d / webgl, micro-interactions and tactile sound. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the 3D Metallic Checkout Card Input website template free to use?
3D Metallic Checkout Card Input is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the 3D Metallic Checkout Card Input website template work on mobile?
Yes. Every 3D Metallic Checkout Card Input build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) · [3D Metallic Checkout Card Input on VibeFather](https://vibefather.ai/templates/3d-metallic-checkout-card-input?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
