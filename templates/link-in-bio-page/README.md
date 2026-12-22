# Link in Bio Page

> Mobile-first link-in-bio page with the creator's portrait, big tap targets, a video card, product minis and a local email capture.

<a href="https://vibefather.ai/templates/link-in-bio-page?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/link-in-bio-page/8eb17451-de07-4a0b-83d7-6b7f002ab32c/webp.de56665065.webp" width="100%" alt="Link in Bio Page — Mobile-First Link in Bio Page built by DeepSeek V4.1 Flash and GLM-5.3"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/link-in-bio-page?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

A single-page, mobile-first link hub for a creator: a ringed avatar and one-line bio, four big link buttons built for thumbs, the latest video card with a drawn play badge, two product mini-cards with prices, a social row of drawn generic glyphs and an email capture that saves locally and says so. The default content follows an invented ceramicist and slow-living creator, but the page suits anyone with a phone audience — streamers, bakers, musicians, coaches: change the creator, tagline, links and products and every block still reads true. The layout lives in a 420px column that centers on desktop with a soft page backdrop; every tap target is at least 52px tall; buttons bounce gently on press and the email form validates inline. The look is warm creator minimal: cream canvas, charcoal ink, one coral accent, rounded-friendly Baloo 2 display over Karla body — wait, the body is Figtree — and an illustrated monogram avatar rather than a photo, so no face is needed anywhere. Socials are drawn generic glyphs, never real platform marks. To adapt it, swap the variables and rewrite the copy in one content file; links, products and video all read from it.

| | |
|---|---|
| Category | [Portfolios, Studios & Blogs](../../README.md#portfolios-studios--blogs) |
| Site type | [Personal Site](../../types/personal.md) |
| Style | [Playful](../../styles/playful.md), [Minimal](../../styles/minimal.md) |
| Effects | Micro-interactions |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + motion + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/deepseek.svg" width="13" height="13" alt=""> [DeepSeek V4.1 Flash](../../models/deepseek-v4-1-flash.md) in DeepSeek Harness, <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/zcode.svg"><img src="https://vibefather.ai/icons/tools/zcode.svg" width="13" height="13" alt=""></picture> [GLM-5.3](../../models/glm-5-3.md) in ZCode |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/link-in-bio-page?case=8eb17451-de07-4a0b-83d7-6b7f002ab32c&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/link-in-bio-page/8eb17451-de07-4a0b-83d7-6b7f002ab32c/shot_desktop.15322b3d43.webp" width="100%" alt="Link in Bio Page — Baking creator link page, built by DeepSeek V4.1 Flash in DeepSeek Harness"></a><br>
<b>Baking creator link page</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/deepseek.svg" width="12" height="12" alt="">&nbsp;DeepSeek V4.1 Flash in DeepSeek Harness · <a href="https://vibefather.ai/templates/link-in-bio-page?case=8eb17451-de07-4a0b-83d7-6b7f002ab32c&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/link-in-bio-page?case=7d2d1a23-34bf-45dc-af24-43319f86bf8d&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/link-in-bio-page/7d2d1a23-34bf-45dc-af24-43319f86bf8d/shot_desktop.51653f7adf.webp" width="100%" alt="Link in Bio Page — Ceramics creator link page, built by GLM-5.3 in ZCode"></a><br>
<b>Ceramics creator link page</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/zcode.svg"><img src="https://vibefather.ai/icons/tools/zcode.svg" width="12" height="12" alt=""></picture>&nbsp;GLM-5.3 in ZCode · <a href="https://vibefather.ai/templates/link-in-bio-page?case=7d2d1a23-34bf-45dc-af24-43319f86bf8d&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[CREATOR]` | Creator name | Hearth & Hallow |
| `[TAGLINE]` | One-line bio | Small-batch ceramics, big-batch calm |
| `[NICHE]` | Niche | slow pottery and studio life |
| `[SHOP_HINT]` | Shop hint | the mug shop |

## How to use it

1. Copy [prompt.md](prompt.md), or run `npx vibefather add link-in-bio-page` in your project.
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A streamer: set CREATOR to your handle, TAGLINE to your schedule, and point the four link buttons at your latest VOD, Discord, merch drop and tip page.
- A home baker: set NICHE to sourdough and cakes, rename the product minis to your boxes with real prices, and swap the video card for your latest bake reel.
- A musician: use the video card for your newest single, turn the two product minis into vinyl and ticket links, and rewrite the email pitch as a tour mailing list.
- A coach: set TAGLINE to what you help with, make the link buttons booking, free guide and testimonials, and keep the socials row for the platforms you actually post on.

## FAQ

### Is there a link in bio website template I can build with an AI coding agent?
Yes. The Link in Bio Page template on VibeFather is a free, single-page link hub you can hand to an AI coding agent as a published prompt. It builds a 420px phone column with a ringed avatar, one-line bio, four large link buttons, a video card, two product minis, a socials row and a local email capture. The default content follows an invented ceramicist, and you swap the creator, tagline and niche to make it yours.

### What should I change first when I turn this link in bio page into my own?
Change the three variables first: CREATOR, TAGLINE and NICHE. CREATOR sets the name, monogram, page title, email address and browser storage keys; TAGLINE is the single bio line under the name; NICHE drives the video title, product names and two link subtitles. Then rewrite the link titles, product names and prices and the email pitch in the single content file so every block reads in your voice.

### Can I use a photo of myself instead of the drawn monogram avatar?
The Link in Bio Page template is built so no face is needed anywhere: the avatar is a coral-ringed circle with a monogram fallback. To use a portrait, point the avatar at your own image and keep the ring, the presence dot and the 'shipping week — studio open' caption. The rest of the layout does not depend on the avatar, so a photo or a logo mark both fit the same 88px circle.

### Where do the email signups from the link in bio page go?
Email signups on the Link in Bio Page template save only in the visitor's browser, and the page says so. The form validates inline, shows a hint if the address is missing a dot, and swaps to a success panel that can be reset with 'Use a different address'. Nothing is submitted to a server, so to collect real addresses you connect the form to your own mailing list provider.

### What does a good link in bio page example include for a creator?
A good link in bio page puts the newest video, the shop and the newsletter within thumb reach. The Link in Bio Page template shows that shape: a ringed avatar and bio, four tall link buttons with verb-led titles, a video card with a drawn play badge, two product minis with prices, generic social glyphs and an email capture. Every tap target is at least 52px tall and the whole page fits one 420px column.

### How do I build a link in bio page website template with AI?
Copy the prompt from this page or run npx vibefather add link-in-bio-page, replace [CREATOR], [TAGLINE], [NICHE] and [SHOP_HINT] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the Link in Bio Page website template demo?
The Baking creator link page case was built by DeepSeek V4.1 Flash in DeepSeek Harness; the Ceramics creator link page case was built by GLM-5.3 in ZCode. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the Link in Bio Page website template use?
Link in Bio Page is a single-page website template tailored for personal branding, built with React, Tailwind CSS and Motion and micro-interactions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the Link in Bio Page website template for a client or a business?
The Link in Bio Page website template prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the Link in Bio Page website template work on mobile?
Yes. Every Link in Bio Page build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More Portfolios, Studios & Blogs](../../README.md#portfolios-studios--blogs) · [Link in Bio Page on VibeFather](https://vibefather.ai/templates/link-in-bio-page?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
