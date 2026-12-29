# Biometric Passkey Auth Card <sup>PRO</sup>

> Refractive dark-glass passkey auth card with vector fingerprint scan, handshake badge, emerald unlock, and chime audio.

<a href="https://vibefather.ai/components/biometric-passkey-auth-card?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/biometric-passkey-auth-card/778898c4-043f-413c-8d48-158601d37895/webp.c7b374e7c6.webp" width="100%" alt="Biometric Passkey Auth Card — Dark Glass Biometric Passkey Auth Card built by Claude Opus 5.6"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/components/biometric-passkey-auth-card?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

A Pure Studio Stage standalone authentication component crafted for security-first SaaS sign-in modals, fintech vault unlocks, developer identity portals, and modern passwordless onboarding flows. Centered on a uniform deep midnight obsidian canvas with generous studio breathing room and zero surrounding page chrome, the refractive dark-glass card contains its luminous sapphire-and-violet aurora sheen strictly within its own beveled glass shell so the outer backdrop remains pristine. At the visual heart of the card sits a glowing concentric vector SVG fingerprint and optical reticle verification ring paired with a clean identity pill and an interactive Verify with Passkey primary button. Clicking Verify with Passkey orchestrates a crisp, deterministic three-phase verification sequence: a sweeping cyan biometric scan wave glides across the illuminated fingerprint ridges, transitions smoothly into a cryptographic ECDSA key handshake badge displaying an ephemeral signed nonce, and resolves in a buoyant emerald lock-unlock burst with a crisp verified shield state and one-click replay reset. Two compact in-card mode and state controls directly below let designers and engineers switch instantly to Hardware Key mode—morphing the optical sensor into a tactile FIDO security token tap indicator—or trigger Simulate Retry to inspect the smooth horizontal shake detent and rose-amber recovery banner. Soft gesture-gated Web Audio synthesizes crystalline scan harmonics and an emerald unlock chord, while Mute, Controls, and a clean decoupled shadcn/Tailwind React TypeScript code drawer remain folded inside a bottom-right floating corner pill tagged with data-vf-stage-chrome.

| | |
|---|---|
| Asset kind | [Standalone UI Component](../README.md) |
| Style | Glass, Aurora, Dark |
| Effects | Micro-interactions, Tactile Sound |
| Stack | Vite 6 + React 19 + TypeScript + Tailwind CSS 4 + lucide-react + @tailwindcss/vite |
| shadcn CLI | `npx shadcn@latest add https://vibefather.ai/r/biometric-passkey-auth-card.json` |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Claude Code |
| Access | Pro — brief, stack and variables are public; [full prompt & source with VibeFather Pro](https://vibefather.ai/components/biometric-passkey-auth-card?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/components/biometric-passkey-auth-card?case=778898c4-043f-413c-8d48-158601d37895&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/biometric-passkey-auth-card/778898c4-043f-413c-8d48-158601d37895/shot_desktop.3e5fe367bc.webp" width="100%" alt="Biometric Passkey Auth Card — Meridian Vault Passkey, built by Claude Opus 5.6 in Claude Code"></a><br>
<b>Meridian Vault Passkey</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Claude Code · <a href="https://vibefather.ai/components/biometric-passkey-auth-card?case=778898c4-043f-413c-8d48-158601d37895&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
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

1. Install via your Pro `@vibefather` shadcn Registry or get the full prompt on the [component page](https://vibefather.ai/components/biometric-passkey-auth-card?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto).
2. Replace the `[VARIABLES]` with your own brand, labels and palette.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent to adapt to React, Vue, Svelte or plain HTML. [DESIGN.md](DESIGN.md) holds the standalone tokens.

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

### How do I install or reuse the Biometric Passkey Auth Card UI component in my project?
Run npx shadcn@latest add https://vibefather.ai/r/biometric-passkey-auth-card.json for direct React + Tailwind integration, or copy the full Pro prompt (npx vibefather add biometric-passkey-auth-card) and replace [BRAND], [USER_EMAIL], [DEVICE_LABEL] and [KEY_ALGO] inside Claude Code, Cursor, or Codex.

### Does Biometric Passkey Auth Card work with Vue, Svelte, Ant Design, or non-shadcn apps?
Yes. Alongside React/Tailwind source and shadcn Registry JSON, Biometric Passkey Auth Card includes a framework-agnostic prompt and Google Labs DESIGN.md tokens so any AI coding agent can adapt the exact physics, surfaces, and states to your stack.

### Is the Biometric Passkey Auth Card component free or Pro?
You can play with the live Biometric Passkey Auth Card demo and copy its DESIGN.md for free. The complete prompt, downloadable source code, private shadcn Registry access, and commercial client-delivery license come with VibeFather Pro.

---

[← All assets](../../README.md) · [All UI components](../README.md) · [Biometric Passkey Auth Card on VibeFather](https://vibefather.ai/components/biometric-passkey-auth-card?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
