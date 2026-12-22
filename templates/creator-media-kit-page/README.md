# Creator Media Kit Page

> An editorial media kit with animated audience stats, partnership cases, rates, and a sponsor inquiry flow.

<a href="https://vibefather.ai/templates/creator-media-kit-page?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/creator-media-kit-page/aaa9b8da-656b-4c93-8be5-c29365011cc1/webp.8c9c78d3d3.webp" width="100%" alt="Creator Media Kit Page — Creator Media Kit with Animated Stats built by Kimi K3.1 Pro and DeepSeek V4.1 Flash"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/creator-media-kit-page?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Creator Media Kit Page is a one-page sponsorship site for independent video makers, newsletter writers, educators, and creative personalities. It gives a prospective partner the whole story in a deliberate sequence: a personal introduction, a compact reach snapshot, animated audience charts, channel formats, campaign examples, transparent packages, and a focused inquiry form. All people, partners, prices, and performance figures are fictional; sample-data labels remain visible wherever numbers appear.

The visual system pairs warm paper surfaces and fine editorial rules with dark ink, persimmon accents, expressive Newsreader headlines, and compact mono labels. A spacious working portrait anchors the first screen, while a second studio photograph adds texture to the collaboration story. Hand-built SVG charts animate into view and remain readable without motion. Campaign covers are original code-drawn compositions, not client logos or borrowed advertising.

Three rate packages connect directly to the inquiry form. Choosing a package updates the form, and valid entries produce a copyable project brief with an explicit notice that nothing has been sent. This keeps the demo useful without a backend or false submission state. Responsive layouts, keyboard-operable controls, visible focus states, and reduced-motion behavior are part of the specification.

Change the creator name, niche, audience, location, and hero tagline through five variables, then replace the channel data, case studies, and rates in one content file. React and Tailwind CSS support reusable cards, chart components, accessible disclosures, and client-side form state. The finished site builds to static files with local fonts and images, no external APIs, and no analytics.

| | |
|---|---|
| Category | [Portfolios, Studios & Blogs](../../README.md#portfolios-studios--blogs) |
| Site type | [Personal Site](../../types/personal.md), [Landing Page](../../types/landing-page.md) |
| Style | [Editorial](../../styles/editorial.md), [Minimal](../../styles/minimal.md), [Bento Grid](../../styles/bento.md) |
| Effects | Scroll Animation, Micro-interactions |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + Tailwind + lucide-react |
| Pages | 1 |
| Built with | <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/kimi.svg"><img src="https://vibefather.ai/icons/tools/kimi.svg" width="13" height="13" alt=""></picture> [Kimi K3.1 Pro](../../models/kimi-k3-1-pro.md) in Kimi Code, <img src="https://vibefather.ai/icons/tools/deepseek.svg" width="13" height="13" alt=""> [DeepSeek V4.1 Flash](../../models/deepseek-v4-1-flash.md) in DeepSeek Harness |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/creator-media-kit-page?case=aaa9b8da-656b-4c93-8be5-c29365011cc1&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/creator-media-kit-page/aaa9b8da-656b-4c93-8be5-c29365011cc1/shot_desktop.f7e4b4d5d9.webp" width="100%" alt="Creator Media Kit Page — Small-space gardening, built by Kimi K3.1 Pro in Kimi Code"></a><br>
<b>Small-space gardening</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/kimi.svg"><img src="https://vibefather.ai/icons/tools/kimi.svg" width="12" height="12" alt=""></picture>&nbsp;Kimi K3.1 Pro in Kimi Code · <a href="https://vibefather.ai/templates/creator-media-kit-page?case=aaa9b8da-656b-4c93-8be5-c29365011cc1&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/creator-media-kit-page?case=050d6e7e-b2e0-436c-9a52-d077fd310060&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/creator-media-kit-page/050d6e7e-b2e0-436c-9a52-d077fd310060/shot_desktop.7f2c523ac8.webp" width="100%" alt="Creator Media Kit Page — Seasonal home cooking, built by DeepSeek V4.1 Flash in DeepSeek Harness"></a><br>
<b>Seasonal home cooking</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/deepseek.svg" width="12" height="12" alt="">&nbsp;DeepSeek V4.1 Flash in DeepSeek Harness · <a href="https://vibefather.ai/templates/creator-media-kit-page?case=050d6e7e-b2e0-436c-9a52-d077fd310060&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Creator name or public identity | Nora Vale |
| `[CREATOR_NICHE]` | Creator subject and content niche | small-space gardening and mindful city living |
| `[AUDIENCE]` | Primary content audience | urban renters, first-time gardeners, and slow-living enthusiasts |
| `[LOCATION]` | Creator home base | Portland, Oregon |
| `[MEDIA_KIT_TAGLINE]` | Media kit hero tagline | Make room for a greener everyday. |

## How to use it

1. Copy [prompt.md](prompt.md), or run `npx vibefather add creator-media-kit-page` in your project.
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A newsletter writer: set BRAND to your publication name, swap channel formats for newsletter placements, and rewrite the rate packages around sponsored issues and classified slots.
- A freelance educator: use CREATOR_NICHE for your teaching subject, replace campaign cases with workshop and course partnerships, and label audience charts with student and subscriber figures.
- A video essayist: keep the audience charts, change channel formats to long-form and short-form video, and rewrite partnership cases around brand integrations and series sponsorships.
- A podcast host: set MEDIA_KIT_TAGLINE to your show promise, replace channel formats with episode and segment placements, and adjust rates for host-read ads and bonus content.

## FAQ

### What sections does the Creator Media Kit Page template include?
The Creator Media Kit Page template is a one-page site with a header and footer, a creator introduction hero, a compact reach snapshot, animated audience charts, channel formats, fictional partnership cases, three rate packages, and a sponsor inquiry form. The page also includes a collaboration section with a second studio photograph. All sample people, partners, prices, and performance figures are fictional, and sample-data labels stay visible wherever numbers appear.

### How do I change the creator name, niche, and audience in the Creator Media Kit Page template?
Set the creator name, niche, audience, location, and hero tagline through the five variables BRAND, CREATOR_NICHE, AUDIENCE, LOCATION, and MEDIA_KIT_TAGLINE. Then replace the channel data, case studies, and rates in the single content file. When variables change, rewrite every dependent headline, paragraph, label, image alt text, and default-only reference so the copy stays coherent with the new creator identity.

### How does the sponsor inquiry form work on the Creator Media Kit Page template?
The sponsor inquiry form on the Creator Media Kit Page template is a client-only draft. Choosing one of the three rate packages updates the form selection, and valid entries produce a copyable project brief with an explicit notice that nothing has been sent. The template has no backend and no external APIs, so it never shows a false submission state. You can connect the copied brief to your own email or form service later.

### Are the audience charts and stats on the Creator Media Kit Page template real or animated?
The audience charts and stats on the Creator Media Kit Page template are illustrative sample data, not real analytics. Numeric values count from zero to their final displayed figures when the audience section first enters, horizontal bars scale from the left, and the line chart draws with a stroke animation. Under reduced-motion settings, final numbers and complete charts appear immediately. Screen readers receive the final values right away.

### Can I use the Creator Media Kit Page template for a newsletter writer or educator instead of a video creator?
Yes. The Creator Media Kit Page template is built for independent video makers, newsletter writers, educators, and creative personalities. Set CREATOR_NICHE to your subject and AUDIENCE to your readers or students, then rewrite the channel formats, partnership cases, and rate packages to match your formats. The two live demos show the same layout applied to small-space gardening and seasonal home cooking.

### How do I build a creator media kit page website template with AI?
Copy the prompt from this page or run npx vibefather add creator-media-kit-page, replace [BRAND], [CREATOR_NICHE], [AUDIENCE] and [LOCATION] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the Creator Media Kit Page website template demo?
The Small-space gardening case was built by Kimi K3.1 Pro in Kimi Code; the Seasonal home cooking case was built by DeepSeek V4.1 Flash in DeepSeek Harness. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the Creator Media Kit Page website template use?
Creator Media Kit Page is a single-page website template tailored for personal branding and lead generation, built with React and Tailwind CSS and scroll animation and micro-interactions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the Creator Media Kit Page website template for a client or a business?
The Creator Media Kit Page website template prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the Creator Media Kit Page website template work on mobile?
Yes. Every Creator Media Kit Page build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More Portfolios, Studios & Blogs](../../README.md#portfolios-studios--blogs) · [Creator Media Kit Page on VibeFather](https://vibefather.ai/templates/creator-media-kit-page?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
