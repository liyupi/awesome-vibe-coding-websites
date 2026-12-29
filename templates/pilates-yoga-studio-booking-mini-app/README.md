# Pilates Yoga Studio Booking Mini-App <sup>PRO</sup>

> Boutique pilates and yoga booking mini-app with reformer bed picker, credit wallet, waitlist, and check-in QR.

<a href="https://vibefather.ai/templates/pilates-yoga-studio-booking-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/pilates-yoga-studio-booking-mini-app/0b0e1b2f-26e4-4aab-9597-6bcc89cd7b64/webp.8b9088f0d1.webp" width="100%" alt="Pilates Yoga Studio Booking Mini-App — Reformer Pilates &amp; Yoga Booking Mini-App built by Claude Opus 5.6"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/pilates-yoga-studio-booking-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

A serene, editorial mobile-first booking mini-app crafted for boutique reformer pilates studios, yoga sanctuaries, and movement spaces. Dressed in soft alabaster cream, warm linen paper, deep eucalyptus sage, and sandstone clay accents with delicate high-contrast serif display headings, it turns class scheduling into a calm daily ritual. Members browse a weekly horizontal day strip filtered by movement discipline, inspect live spot counts, and tap into an interactive architectural studio floorplan rendered in inline SVG to pick their exact numbered reformer carriage—complete with sunlight window-row indicators, mirror orientation, and instant seat selection. Sold-out sessions offer a tactile priority waitlist card with an auto-enroll toggle when a carriage opens. Dedicated tabs showcase studio instructors with specialty cueing tags, a class-pack credit wallet supporting instant credit top-ups and live balance tracking, and an embossed digital studio check-in pass featuring a deterministic SVG QR code with a soft animated scanning shimmer and one-tap check-in confirmation. Every booking, waitlist toggle, bed switch, and credit top-up persists cleanly in localStorage with zero external APIs or fonts. On mobile screens up to 640px wide, the mini-app fills the screen edge-to-edge with a fixed bottom navigation bar and zero horizontal overflow; on desktop screens, it presents a centered interactive mobile viewport on an alabaster-linen stage beside scenario and studio quick-switchers.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../categories/saas-ai-apps.md) |
| Site type | [Mobile App](../../types/mobile-app.md) |
| Style | [Alabaster Sculptural DTC](../../styles/alabaster-beauty.md), [Warm Paper](../../styles/warm-paper.md), [Minimal](../../styles/minimal.md) |
| Effects | Micro-interactions, Page Transitions |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 4 |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Claude Code |
| Access | Pro — brief, stack and variables are public; [full prompt & source with VibeFather Pro](https://vibefather.ai/templates/pilates-yoga-studio-booking-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/pilates-yoga-studio-booking-mini-app?case=0b0e1b2f-26e4-4aab-9597-6bcc89cd7b64&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/pilates-yoga-studio-booking-mini-app/0b0e1b2f-26e4-4aab-9597-6bcc89cd7b64/shot_desktop.c3bf56ad4b.webp" width="100%" alt="Pilates Yoga Studio Booking Mini-App — Boutique reformer pilates studio, built by Claude Opus 5.6 in Claude Code"></a><br>
<b>Boutique reformer pilates studio</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Claude Code · <a href="https://vibefather.ai/templates/pilates-yoga-studio-booking-mini-app?case=0b0e1b2f-26e4-4aab-9597-6bcc89cd7b64&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Studio name | Solstice Movement |
| `[STUDIO_LOCATION]` | Studio address | 248 Mercer Loft, SoHo |
| `[STUDIO_ROOM]` | Primary studio room | Sunlit Room A · Reformer |
| `[MEMBER_NAME]` | Member name | Camille Laurent |
| `[CURRENCY]` | Currency symbol | $ |

## How to use it

1. Get the full prompt on the [template page](https://vibefather.ai/templates/pilates-yoga-studio-booking-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) (VibeFather Pro), or read the public part in [prompt.md](prompt.md).
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A reformer pilates studio with two rooms: set the brand and address, then add a second floorplan set of numbered carriages for the extra room.
- A yoga sanctuary running drop-in classes: replace the reformer floorplan with mat positions and rename the credit packs to class passes.
- A wellness studio selling grip socks and props: use the add-on list for retail items and set the currency symbol for your market.
- A studio founder pitching a booking product: use the desktop scenario switchers to demo waitlist, wallet and check-in states to clients.

## FAQ

### How do members pick a specific reformer bed when booking a class?
The Pilates Yoga Studio Booking Mini-App shows an interactive architectural studio floorplan drawn in inline SVG. Members tap a numbered carriage to select it, with window-row sunlight indicators and mirror orientation shown on the plan. The chosen bed is stored with the booking, and a bed switch updates the selection. The floorplan is defined as a set of carriage entries in the content file, so a studio with a different layout can replace them.

### What happens when a class is full — does the waitlist work without a backend?
Sold-out sessions in the Pilates Yoga Studio Booking Mini-App show a priority waitlist card with an auto-enroll toggle. Joining the waitlist and the auto-enroll preference are saved in the browser's localStorage, the same place bookings and credit top-ups persist. There is no server, so waitlist state lives on the device that joined it and resets from the Reset Studio option.

### How does the class-pack credit wallet and QR check-in pass work?
The Pilates Yoga Studio Booking Mini-App includes a wallet tab where members see their live credit balance, top up a class pack, and review a credit activity log. A separate pass tab shows an embossed digital studio check-in pass with a deterministic SVG QR code, an animated scanning shimmer, and a one-tap check-in confirmation. Both the balance and the checked-in state persist in localStorage with no external APIs.

### Can I use the Pilates Yoga Studio Booking Mini-App for a client studio or my own business?
Client and commercial use of the Pilates Yoga Studio Booking Mini-App needs a VibeFather Pro membership, which also provides the full prompt and the demo source code. The template's brief, stack and variables are visible publicly. For your own studio, set the brand name, studio address, primary room and member name, and rewrite the copy for your schedule, instructors and pack tiers.

### What should I change first to make this booking mini-app match my studio?
Start with the studio name, address, primary room and member name, which appear in the header, floorplan and check-in pass. Then replace the weekly schedule, the carriage layout of your room, the instructor profiles and the credit pack tiers, and set the currency symbol used on pack prices and add-ons. All of that copy sits in one content file so it can be swapped without touching the layout.

### How do I build a pilates yoga studio booking Mini-App template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add pilates-yoga-studio-booking-mini-app, replace [BRAND], [STUDIO_LOCATION], [STUDIO_ROOM] and [MEMBER_NAME] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the Pilates Yoga Studio Booking Mini-App template demo?
The Boutique reformer pilates studio case was built by Claude Opus 5.6 in Claude Code. Each build used the published prompt with nothing added.

### What tech stack and pages does the Pilates Yoga Studio Booking Mini-App template use?
Pilates Yoga Studio Booking Mini-App is a 4-page website template tailored for bookings & reservations and selling online, built with React and Tailwind CSS and micro-interactions and page transitions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the Pilates Yoga Studio Booking Mini-App template free to use?
Pilates Yoga Studio Booking Mini-App is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the Pilates Yoga Studio Booking Mini-App template work on mobile?
Yes. Every Pilates Yoga Studio Booking Mini-App build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All assets](../../README.md) · [More SaaS, AI & App Sites](../../categories/saas-ai-apps.md) · [Pilates Yoga Studio Booking Mini-App on VibeFather](https://vibefather.ai/templates/pilates-yoga-studio-booking-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
