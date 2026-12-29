# Self-Service Laundry Dryer Mini App <sup>PRO</sup>

> Frosted daylight smart laundromat mini-app with animated spinning-drum bay map, cycle builder, and timer ring.

<a href="https://vibefather.ai/templates/self-service-laundry-dryer-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/self-service-laundry-dryer-mini-app/15a3ddac-3b93-4a27-84ff-13e1ca2ca8b4/webp.5a83d9729f.webp" width="100%" alt="Self-Service Laundry Dryer Mini App — Frosted Daylight Smart Laundromat Mini App built by Claude Opus 5.6"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/self-service-laundry-dryer-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Self-Service Laundry Dryer Mini App is a luminous, mobile-first smart laundromat washer and dryer booking and cycle-monitoring mini-program crafted for modern self-service wash hubs, residential laundry rooms, and campus stations. On mobile viewports up to 640px it runs edge-to-edge as a native-feeling touch app with a translucent frosted header, bottom navigation tabs, and slide-up cycle configurator sheets with zero horizontal overflow. On desktop screens it centers inside a sleek neutral architectural frosted-glass mobile showcase frame on a calm daylight stage, paired with interactive scenario controls so visitors can immediately explore the bay map, cycle builder, live countdown monitor, and finish-alert states. Styled in soapy white and translucent sky-aqua frosted glass accented by fresh mint availability cues and warm dryer apricot, every machine is visualized through bespoke code-drawn animated SVG front-loading drums showing spinning baffles, sloshing soapy water, floating bubbles, or swirling dryer heat alongside live remaining minutes. Users tap any free washer or dryer to customize cycle programs, water temperature, spin speed, auto-dosed detergent pods, and extra rinse with real-time pricing, start a cycle directly from their prepaid wash wallet, watch a ticking SVG countdown timer ring progress through Fill, Wash, Rinse, Spin, and Ready phases, toggle finish alerts, and seamlessly hand off finished loads to an open dryer—all persisted cleanly in localStorage with zero external network requests.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../categories/saas-ai-apps.md) |
| Site type | [Mobile App](../../types/mobile-app.md) |
| Style | [Frosted Daylight Product](../../styles/frosted-daylight.md), [Calm Modular Workspace](../../styles/calm-workspace.md), [Minimal](../../styles/minimal.md) |
| Effects | Micro-interactions, Page Transitions, Tactile Sound |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Claude Code |
| Access | Pro — brief, stack and variables are public; [full prompt & source with VibeFather Pro](https://vibefather.ai/templates/self-service-laundry-dryer-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/self-service-laundry-dryer-mini-app?case=15a3ddac-3b93-4a27-84ff-13e1ca2ca8b4&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/self-service-laundry-dryer-mini-app/15a3ddac-3b93-4a27-84ff-13e1ca2ca8b4/shot_desktop.7b878f6152.webp" width="100%" alt="Self-Service Laundry Dryer Mini App — Smart laundromat washer &amp; dryer mini-app, built by Claude Opus 5.6 in Claude Code"></a><br>
<b>Smart laundromat washer &amp; dryer mini-app</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Claude Code · <a href="https://vibefather.ai/templates/self-service-laundry-dryer-mini-app?case=15a3ddac-3b93-4a27-84ff-13e1ca2ca8b4&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Laundromat name | SpinClean Hub |
| `[BRAND_SLUG]` | Storage & app slug | spinclean-hub |
| `[STATION_NAME]` | Branch or bay station | Canal Street Bay 04 |
| `[MEMBER_NAME]` | Member name | Hannah Lin |
| `[WALLET_CREDIT]` | Starting wallet balance | $28.50 |

## How to use it

1. Get the full prompt on the [template page](https://vibefather.ai/templates/self-service-laundry-dryer-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) (VibeFather Pro), or read the public part in [prompt.md](prompt.md).
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A neighborhood laundromat: set [BRAND] and [STATION_NAME] to your shop, adjust the eight bay labels to your real washer and dryer numbers, and set [WALLET_CREDIT] to your typical prepaid top-up.
- An apartment building laundry room: rename the station to your building, cut the bay count to the machines residents actually share, and set [MEMBER_NAME] to the resident profile shown on the wallet card.
- A campus wash hub: point [STATION_NAME] at the residence hall, keep the finish-alert toggle as the main feature, and rewrite the receipts so students see their load history clearly.
- An appliance or IoT team demo: keep the drum animations and timer ring, replace the wallet with your device pairing step, and use the scenario controls on desktop to walk through free, running and done states.

## FAQ

### How do I change the laundromat name, station and wallet balance in the mini-app?
The Self-Service Laundry Dryer Mini App keeps every brand value in one content file: [BRAND] for the laundromat name, [BRAND_SLUG] for the storage key, [STATION_NAME] for the branch label, [MEMBER_NAME] on the prepaid wallet card and [WALLET_CREDIT] for the starting balance. Swap those defaults for your own values, then rewrite the headlines and receipts that mention them so the copy matches your business.

### Can I use the Self-Service Laundry Dryer Mini App for client work or a real laundromat?
Commercial and client use of the Self-Service Laundry Dryer Mini App needs VibeFather Pro. Pro membership shows the full prompt, the brief, stack and variables, and includes the demo source code. The published prompt and the DESIGN.md are free for personal, non-commercial use under CC BY-NC 4.0, so you can study the layout and build a private version first.

### Does the laundry mini-app need a backend or a payment provider to run?
The Self-Service Laundry Dryer Mini App runs with no backend, no server code and no external APIs. Bay states, the active cycle timer, finish-alert switches, dryer holds, the prepaid wallet balance and load receipts are saved in the browser under a key built from [BRAND_SLUG]. Payments are simulated through the wallet, so connecting a real payment provider is work you would add yourself.

### How does the bay map show which washers and dryers are free?
The Self-Service Laundry Dryer Mini App draws eight smart bays, five washers and three dryers, each as an animated front-loading drum. Free machines show a mint availability cue, running machines show live remaining minutes with sloshing water or swirling dryer heat, and finished loads show a done state. Tapping a free washer opens the cycle configurator; a finished load can be handed to an open dryer.

### What can customers configure before starting a wash cycle?
Customers pick a wash or dry program, then set water temperature (Cold Ice Blue, Warm Sky Aqua or Sanitize Amber), spin speed, auto-dosed detergent pods and an extra rinse, with the price updating as they change options. The cycle starts from the prepaid wash wallet, runs a ticking countdown ring through Fill, Wash, Rinse, Spin and Ready, and finish alerts can be toggled for the load.

### How do I build a Self-Service laundry dryer mini app template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add self-service-laundry-dryer-mini-app, replace [BRAND], [BRAND_SLUG], [STATION_NAME] and [MEMBER_NAME] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the Self-Service Laundry Dryer Mini App template demo?
The Smart laundromat washer & dryer mini-app case was built by Claude Opus 5.6 in Claude Code. Each build used the published prompt with nothing added.

### What tech stack and pages does the Self-Service Laundry Dryer Mini App template use?
Self-Service Laundry Dryer Mini App is a single-page website template tailored for bookings & reservations and selling online, built with React and Tailwind CSS and micro-interactions, page transitions and tactile sound. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the Self-Service Laundry Dryer Mini App template free to use?
Self-Service Laundry Dryer Mini App is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the Self-Service Laundry Dryer Mini App template work on mobile?
Yes. Every Self-Service Laundry Dryer Mini App build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All assets](../../README.md) · [More SaaS, AI & App Sites](../../categories/saas-ai-apps.md) · [Self-Service Laundry Dryer Mini App on VibeFather](https://vibefather.ai/templates/self-service-laundry-dryer-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
