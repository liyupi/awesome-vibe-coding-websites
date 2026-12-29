# Biometric Passkey Auth Card <sup>PRO</sup>

> Refractive dark-glass passkey auth card with vector fingerprint scan, handshake badge, emerald unlock, and chime audio.

<a href="https://vibefather.ai/templates/biometric-passkey-auth-card?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/biometric-passkey-auth-card/778898c4-043f-413c-8d48-158601d37895/webp.c7b374e7c6.webp" width="100%" alt="Biometric Passkey Auth Card — Dark Glass Biometric Passkey Auth Card built by Claude Opus 5.6"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/biometric-passkey-auth-card?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

A Pure Studio Stage standalone authentication component crafted for security-first SaaS sign-in modals, fintech vault unlocks, developer identity portals, and modern passwordless onboarding flows. Centered on a uniform deep midnight obsidian canvas with generous studio breathing room and zero surrounding page chrome, the refractive dark-glass card contains its luminous sapphire-and-violet aurora sheen strictly within its own beveled glass shell so the outer backdrop remains pristine. At the visual heart of the card sits a glowing concentric vector SVG fingerprint and optical reticle verification ring paired with a clean identity pill and an interactive Verify with Passkey primary button. Clicking Verify with Passkey orchestrates a crisp, deterministic three-phase verification sequence: a sweeping cyan biometric scan wave glides across the illuminated fingerprint ridges, transitions smoothly into a cryptographic ECDSA key handshake badge displaying an ephemeral signed nonce, and resolves in a buoyant emerald lock-unlock burst with a crisp verified shield state and one-click replay reset. Two compact in-card mode and state controls directly below let designers and engineers switch instantly to Hardware Key mode—morphing the optical sensor into a tactile FIDO security token tap indicator—or trigger Simulate Retry to inspect the smooth horizontal shake detent and rose-amber recovery banner. Soft gesture-gated Web Audio synthesizes crystalline scan harmonics and an emerald unlock chord, while Mute, Controls, and a clean decoupled shadcn/Tailwind React TypeScript code drawer remain folded inside a bottom-right floating corner pill tagged with data-vf-stage-chrome.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) |
| Site type | UI Component, [SaaS](../../types/saas.md) |
| Style | [Glass](../../styles/glass.md), [Aurora](../../styles/aurora.md), [Dark](../../styles/dark.md) |
| Effects | Micro-interactions, Tactile Sound |
| Stack | Vite 6 + React 19 + TypeScript + Tailwind CSS 4 + lucide-react + @tailwindcss/vite |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Claude Code |
| Access | Pro — brief, stack and variables are public; [full prompt with VibeFather Pro](https://vibefather.ai/templates/biometric-passkey-auth-card?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/biometric-passkey-auth-card?case=778898c4-043f-413c-8d48-158601d37895&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/biometric-passkey-auth-card/778898c4-043f-413c-8d48-158601d37895/shot_desktop.3e5fe367bc.webp" width="100%" alt="Biometric Passkey Auth Card — Meridian Vault Passkey, built by Claude Opus 5.6 in Claude Code"></a><br>
<b>Meridian Vault Passkey</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Claude Code · <a href="https://vibefather.ai/templates/biometric-passkey-auth-card?case=778898c4-043f-413c-8d48-158601d37895&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Fictional workspace or vault name shown in the card identity header | Meridian Vault |
| `[USER_EMAIL]` | Fictional user account email displayed in the passkey identity pill | maya.lin@meridian.dev |
| `[DEVICE_LABEL]` | Local authenticator enclave description shown beneath the account | Platform Enclave |
| `[KEY_ALGO]` | Cryptographic signature curve badge shown during verification | ECDSA P-256 |

## How to use it

1. Get the full prompt on the [template page](https://vibefather.ai/templates/biometric-passkey-auth-card?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) (VibeFather Pro), or read the public part in [prompt.md](prompt.md).
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A fintech vault app: set BRAND to your product name, swap USER_EMAIL and DEVICE_LABEL for real account details, and wire Verify with Passkey to your WebAuthn endpoint.
- A developer identity portal: keep Hardware Key mode as the default, set KEY_ALGO to your signing curve, and link the code drawer snippet into your internal component library.
- A SaaS sign-in modal: place the card over your existing login dialog, replace the retry banner copy with your support message, and point Verify Again at your session refresh.
- A security product demo page: use Simulate Retry and Hardware Key toggles as a guided tour of your auth flow, with BRAND set to your workspace and sound left on.

## FAQ

### What does the Biometric Passkey Auth Card actually do when someone clicks Verify with Passkey?
The Biometric Passkey Auth Card runs a three-phase sequence. A cyan scan wave sweeps across the fingerprint ridges, then the card shows a cryptographic handshake badge with a signed challenge, and finally an emerald burst confirms the session is unlocked with a Verify Again action. Two in-card toggles switch to Hardware Key mode or trigger Simulate Retry to see the shake and retry banner.

### Can I change the brand name, email and key algorithm shown in the passkey card?
Yes. The Biometric Passkey Auth Card prompt uses four variables: BRAND for the workspace name shown in the identity header, USER_EMAIL for the account email, DEVICE_LABEL for the authenticator enclave line, and KEY_ALGO for the signature curve badge. The defaults are Meridian Vault, maya.lin@meridian.dev, Platform Enclave and ECDSA P-256. Replace them with your own values and rewrite any copy that references them.

### Does the passkey card play sound, and can I turn it off?
The Biometric Passkey Auth Card synthesizes its own audio in the browser with Web Audio, so there are no external sound files. It plays a rising shimmer when scanning starts, a click on the handshake, an emerald chord on unlock and a soft double thud on retry. A Mute toggle sits in the bottom-right corner pill, and the sound also respects reduced-motion preferences.

### Can I copy the React code for the passkey auth card into my own project?
The Biometric Passkey Auth Card includes a code drawer in the bottom-right corner pill with a one-click Copy TSX action. The exported snippet is a self-contained shadcn and Tailwind CSS React TypeScript component for the card itself, kept separate from the corner controls. The full prompt and demo source code come with VibeFather Pro.

### Where would a passwordless passkey card like this fit in a real product?
The Biometric Passkey Auth Card is built as a standalone authentication component, not a full site. It suits sign-in modals for security-first SaaS products, vault unlocks in fintech apps, developer identity portals and passwordless onboarding flows. Drop it into an existing page or modal, set the four identity variables, and connect the Verify action to your own WebAuthn flow.

### How do I build a biometric passkey auth card website template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add biometric-passkey-auth-card, replace [BRAND], [USER_EMAIL], [DEVICE_LABEL] and [KEY_ALGO] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the Biometric Passkey Auth Card website template demo?
The Meridian Vault Passkey case was built by Claude Opus 5.6 in Claude Code. Each build used the published prompt with nothing added.

### What tech stack and pages does the Biometric Passkey Auth Card website template use?
Biometric Passkey Auth Card is a single-page website template tailored for waitlists & signups and product launches, built with React and Tailwind CSS and micro-interactions and tactile sound. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the Biometric Passkey Auth Card website template free to use?
Biometric Passkey Auth Card is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the Biometric Passkey Auth Card website template work on mobile?
Yes. Every Biometric Passkey Auth Card build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) · [Biometric Passkey Auth Card on VibeFather](https://vibefather.ai/templates/biometric-passkey-auth-card?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
