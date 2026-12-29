# OAuth 2.1 PKCE & JWT Inspector <sup>PRO</sup>

> Daylight Swiss browser-local JWT decoder, real Web Crypto HMAC-SHA256 verifier, OAuth 2.1 PKCE SHA-256 flow simulator, and claim auditor.

<a href="https://vibefather.ai/templates/oauth-2-1-pkce-jwt-inspector?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/oauth-2-1-pkce-jwt-inspector/5c662064-1b07-45c3-a65e-7891593a9f32/webp.5c93fa67f6.webp" width="100%" alt="OAuth 2.1 PKCE &amp; JWT Inspector — OAuth 2.1 PKCE &amp; JWT Security Tool built by Gemini 4 Neon"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/oauth-2-1-pkce-jwt-inspector?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

A daylight Swiss security engineering console running 100% locally in the browser via native `crypto.subtle` Web Crypto API. Styled in Clean Audit White, Deep Navy Ink, Verified Emerald, Signature-Invalid Crimson, and Claim-Warning Amber, it pairs a color-coded JWT Header / Payload / Signature Workbench (live HS256 signing & tampering detection, instant claim editing, relative TTL status, and automated Security Vulnerability Auditor catching `alg: none`, weak secrets, wildcard scopes, missing `aud`/`iss`, and unencrypted PII) with an interactive **OAuth 2.1 + PKCE Authorization Code Sequence Diagram SVG** that generates genuine live cryptographic `code_verifier` + Base64URL SHA-256 `code_challenge` pairs, steps through Client -> Auth Server -> Token Exchange -> Refresh Rotation, and exports copy-ready TypeScript Web Crypto verification snippets.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../categories/saas-ai-apps.md) |
| Site type | [WebApp SaaS](../../types/webapp-saas.md), [SaaS](../../types/saas.md) |
| Style | [Swiss](../../styles/swiss.md), [Light](../../styles/light.md), [Minimal](../../styles/minimal.md) |
| Effects | Interactive Diagram, Live Preview |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/gemini.svg" width="13" height="13" alt=""> [Gemini 4 Neon](../../models/gemini-4-neon.md) in Antigravity |
| Access | Pro — brief, stack and variables are public; [full prompt & source with VibeFather Pro](https://vibefather.ai/templates/oauth-2-1-pkce-jwt-inspector?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/oauth-2-1-pkce-jwt-inspector?case=5c662064-1b07-45c3-a65e-7891593a9f32&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/oauth-2-1-pkce-jwt-inspector/5c662064-1b07-45c3-a65e-7891593a9f32/shot_desktop.9408326a47.webp" width="100%" alt="OAuth 2.1 PKCE &amp; JWT Inspector — TokenLens — OAuth 2.1 PKCE &amp; JWT Security Workbench, built by Gemini 4 Neon in Antigravity"></a><br>
<b>TokenLens — OAuth 2.1 PKCE &amp; JWT Security Workbench</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/gemini.svg" width="12" height="12" alt="">&nbsp;Gemini 4 Neon in Antigravity · <a href="https://vibefather.ai/templates/oauth-2-1-pkce-jwt-inspector?case=5c662064-1b07-45c3-a65e-7891593a9f32&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | JWT & OAuth debugger brand | TokenLens |
| `[BRAND_SLUG]` | Lowercase domain handle | tokenlens |
| `[PRIVACY_BADGE]` | Local execution guarantee pill | Browser-Local crypto.subtle · Zero Server Upload |
| `[ISSUER_SAMPLE]` | Sample OAuth issuer URL | https://id.northstar-api.dev |
| `[CLIENT_SAMPLE]` | Sample OAuth client_id | web_dashboard_pkce_01 |

## How to use it

1. Get the full prompt on the [template page](https://vibefather.ai/templates/oauth-2-1-pkce-jwt-inspector?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) (VibeFather Pro), or read the public part in [prompt.md](prompt.md).
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- An API platform team: set the brand to your product, point the sample issuer at your identity provider, and keep the PKCE diagram as onboarding docs for client developers.
- A DevSecOps training course: keep the claim auditor and tampering workbench, and rewrite the copy around the token mistakes your engineers should recognize during code review.
- An identity startup: replace the sample client_id with your own OAuth client and use the exported TypeScript Web Crypto snippets as starter code in your SDK docs.
- A security consultancy: rebrand the workbench for client workshops, with the privacy badge stating that tokens never leave the laptop during a review.

## FAQ

### Does the JWT inspector in this template actually verify signatures, or does it just decode the token?
The OAuth 2.1 PKCE & JWT Inspector template verifies signatures for real. It uses the browser's native Web Crypto API to sign and verify HS256 tokens with HMAC and SHA-256, so editing one character of the payload or the secret flips the verdict from Verified Emerald to Invalid Signature Crimson. Decoding is only half of what the workbench does.

### What security problems does the claim auditor catch in a JWT?
The claim auditor in the OAuth 2.1 PKCE & JWT Inspector flags alg: none tokens, weak HMAC secrets, wildcard scopes, missing aud or iss claims, and unencrypted PII in the payload. Findings appear in Claim-Warning Amber next to the Header, Payload and Signature workbench, so you can edit a claim and watch the audit and signature verdict update immediately.

### How does the PKCE flow simulator generate a code verifier and code challenge?
The OAuth 2.1 PKCE sequence diagram generates a genuine code_verifier with the browser's random value API, then derives the Base64URL code_challenge with a SHA-256 digest through Web Crypto. You step through Client, Auth Server, Token Exchange and Refresh Rotation on the SVG diagram, seeing the real values travel between each actor rather than placeholder text.

### Can I use the OAuth 2.1 PKCE & JWT Inspector template for client work or a commercial security product?
Commercial and client use of the OAuth 2.1 PKCE & JWT Inspector template needs a Pro membership. Pro templates show the brief, stack and variables publicly and the full prompt to Pro members, and the source code of the demo comes with Pro. The prompt and every DESIGN.md are free for personal, non-commercial use under CC BY-NC 4.0.

### What should I change first to turn this template into my own token debugging tool?
Start with the brand variables: set the brand name and lowercase domain handle, replace the privacy badge text with your own local-execution guarantee, and swap the sample issuer URL and client_id for values from your identity provider. Then rewrite the headlines and labels for your audience, since the default copy is written for the TokenLens sample.

### How do I build an OAuth 2.1 PKCE & JWT inspector website template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add oauth-2-1-pkce-jwt-inspector, replace [BRAND], [BRAND_SLUG], [PRIVACY_BADGE] and [ISSUER_SAMPLE] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the OAuth 2.1 PKCE & JWT Inspector website template demo?
The TokenLens — OAuth 2.1 PKCE & JWT Security Workbench case was built by Gemini 4 Neon in Antigravity. Each build used the published prompt with nothing added.

### What tech stack and pages does the OAuth 2.1 PKCE & JWT Inspector website template use?
OAuth 2.1 PKCE & JWT Inspector is a single-page website template tailored for security and developer tools, built with React, Tailwind CSS and Vite and interactive diagram and live preview. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the OAuth 2.1 PKCE & JWT Inspector website template free to use?
OAuth 2.1 PKCE & JWT Inspector is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the OAuth 2.1 PKCE & JWT Inspector website template work on mobile?
Yes. Every OAuth 2.1 PKCE & JWT Inspector build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All assets](../../README.md) · [More SaaS, AI & App Sites](../../categories/saas-ai-apps.md) · [OAuth 2.1 PKCE & JWT Inspector on VibeFather](https://vibefather.ai/templates/oauth-2-1-pkce-jwt-inspector?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
