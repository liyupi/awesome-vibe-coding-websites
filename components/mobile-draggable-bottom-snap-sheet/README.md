# Mobile Draggable Bottom Snap Sheet <sup>PRO</sup>

> Zero-chrome frosted mobile 3-detent spring bottom sheet with pointer fling physics and dynamic backdrop dim.

<a href="https://vibefather.ai/components/mobile-draggable-bottom-snap-sheet?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/mobile-draggable-bottom-snap-sheet/9b27c3b5-148e-48f1-8933-5357b82e678f/webp.f8e1b2b7fc.webp" width="100%" alt="Mobile Draggable Bottom Snap Sheet — Zero-Chrome 3-Detent Mobile Snap Bottom Sheet built by Claude Opus 5.6"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/components/mobile-draggable-bottom-snap-sheet?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Mobile Draggable Bottom Snap Sheet is a standalone, zero-chrome 3-detent spring drawer component built for mobile location guides, travel companions, delivery pickers, and frosted daylight interfaces. Centered cleanly on a bright architectural studio canvas (#F5F7FA) with zero outer navigation bars, hero copy, page footers, or fake commercial phone bezels, the component mounts inside a crisp frosted mobile viewport card displaying a custom code-drawn vector neighborhood contour map behind the interactive sheet. Opening directly in its signature Half detent so both the sunlit topographic backdrop and the translucent frosted-glass drawer are immediately visible, the sheet features a responsive tactile drag handle backed by true pointer capture, velocity-projected fling snapping across Peek, Half, and Full detents, and soft rubber-band resistance beyond both bounds. As the user drags or taps one of the compact detent jump pills inside the sheet header, the map backdrop responds in real time with dynamic frosted dim opacity and subtle spatial depth scaling, while tapping the dimmed backdrop smoothly drops the sheet down one detent. Each elevation unlocks progressive authentic venue information—from compact rating and walk-time summary in Peek, to quick actions and live acoustic ambiance bars in Half, to scrollable curated notes, quiet-hour forecast bars, and one-tap copyable street coordinates in Full. A single compact floating Controls and Code pill pinned strictly at the bottom-right corner with data-vf-stage-chrome lets developers trigger detents, swap spring stiffness presets, adjust backdrop dim strength, toggle rubber-band physics, or copy clean reusable TSX and CSS snippets.

| | |
|---|---|
| Asset kind | [Standalone UI Component](../README.md) |
| Style | Frosted Daylight Product, Glass, Minimal |
| Effects | Drag & Physics, Micro-interactions, Page Transitions |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + motion + lucide-react |
| shadcn CLI | `npx shadcn@latest add https://vibefather.ai/r/mobile-draggable-bottom-snap-sheet.json` |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Claude Code |
| Access | Pro — brief, stack and variables are public; [full prompt & source with VibeFather Pro](https://vibefather.ai/components/mobile-draggable-bottom-snap-sheet?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/components/mobile-draggable-bottom-snap-sheet?case=9b27c3b5-148e-48f1-8933-5357b82e678f&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/mobile-draggable-bottom-snap-sheet/9b27c3b5-148e-48f1-8933-5357b82e678f/shot_desktop.c79d9babe7.webp" width="100%" alt="Mobile Draggable Bottom Snap Sheet — Wayfind Atlas roastery guide, built by Claude Opus 5.6 in Claude Code"></a><br>
<b>Wayfind Atlas roastery guide</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Claude Code · <a href="https://vibefather.ai/components/mobile-draggable-bottom-snap-sheet?case=9b27c3b5-148e-48f1-8933-5357b82e678f&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Invented neighborhood map brand | Wayfind Atlas |
| `[SPOT_NAME]` | Featured neighborhood venue title | Cedar Roastery & Courtyard |
| `[DISTRICT]` | District and walking distance | Alder Creek · 420 m away |
| `[ADDRESS_LINE]` | Invented street address | 214 Alder Terrace, Suite B |
| `[STATUS_NOTE]` | Live venue ambiance summary | Open · Quiet courtyard seating |

## How to use it

1. Install via your Pro `@vibefather` shadcn Registry or get the full prompt on the [component page](https://vibefather.ai/components/mobile-draggable-bottom-snap-sheet?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto).
2. Replace the `[VARIABLES]` with your own brand, labels and palette.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent to adapt to React, Vue, Svelte or plain HTML. [DESIGN.md](DESIGN.md) holds the standalone tokens.

## Make it yours

- A coffee roastery guide: set the brand and venue name to your shop, list three nearby branches as map pins, and use the Full detent for tasting notes and opening hours.
- A city walking-tour app: replace the venue copy with a landmark name and district, swap the quiet-hour bars for a stop-by-stop itinerary, and keep the address line as the meeting point.
- A delivery picker for a local bakery: use Peek for the pickup window and distance, Half for order actions, and Full for the street address customers copy into their maps app.
- A design-system team building a shared drawer: keep the frosted daylight styling, rename the three spots to sample records, and hand the copied TSX and CSS snippets to engineers as a reference.

## FAQ

### What does the Mobile Draggable Bottom Snap Sheet actually include?
The Mobile Draggable Bottom Snap Sheet is a single standalone component, not a full website. It ships as a frosted mobile viewport card on a bright studio canvas with a code-drawn vector neighborhood contour map behind a three-detent drawer at Peek, Half, and Full heights. Each detent reveals more venue detail, from a walk-time summary to quick actions, ambiance bars, quiet-hour forecast bars, and a copyable street address. A floating Controls and Code pill lets you trigger detents, swap spring presets, and copy the TSX and CSS snippets.

### How do I change the venue name, district, and address in the bottom sheet?
All venue copy lives in one content file keyed by section. Set the brand name, the featured venue title, the district and walking distance readout, the street address line, and the short availability note to your own values, then rewrite the remaining labels to match. The three clickable map pins and their linked spot details sit in the same place, so switching the active spot updates the sheet without touching the layout, colors, type, or motion.

### Can I reuse this frosted bottom sheet inside my own React app?
Yes. The Mobile Draggable Bottom Snap Sheet is built with React, TypeScript, Tailwind CSS, and Motion, and the floating Controls and Code pill exposes clean copyable TSX and CSS snippets for the sheet itself. You can lift the drag handle, velocity fling snapping, rubber-band resistance, and dynamic backdrop dim into an existing mobile app. The full prompt and the demo source code come with VibeFather Pro, which commercial and client work also requires.

### How do the drag physics and the three snap detents work?
The Mobile Draggable Bottom Snap Sheet tracks the drag handle with pointer capture, so the drawer follows your finger even when it leaves the handle. Release velocity projects where the sheet would land and snaps it to the nearest of the Peek, Half, and Full detents, with soft rubber-band resistance past both bounds. Three spring presets, Snappy, Silky, and Elastic, change the feel, and the compact detent pills in the header jump straight to a level. Tapping the dimmed backdrop drops the sheet down one detent.

### What should I check before shipping a gesture bottom sheet like this to real users?
Check the drawer on a real phone first, not just a desktop viewport: confirm the drag handle is easy to grab, that a fast flick lands on the detent you expect, and that the Full detent scrolls its notes and quiet-hour bars without fighting the drag. Also verify the frosted dim keeps the map readable and that the one-tap address copy gives clear confirmation. The backdrop dim strength and rubber-band toggle in the Controls pill help you tune both quickly.

### How do I install or reuse the Mobile Draggable Bottom Snap Sheet UI component in my project?
Run npx shadcn@latest add https://vibefather.ai/r/mobile-draggable-bottom-snap-sheet.json for direct React + Tailwind integration, or copy the full Pro prompt (npx vibefather add mobile-draggable-bottom-snap-sheet) and replace [BRAND], [SPOT_NAME], [DISTRICT] and [ADDRESS_LINE] inside Claude Code, Cursor, or Codex.

### Does Mobile Draggable Bottom Snap Sheet work with Vue, Svelte, Ant Design, or non-shadcn apps?
Yes. Alongside React/Tailwind source and shadcn Registry JSON, Mobile Draggable Bottom Snap Sheet includes a framework-agnostic prompt and Google Labs DESIGN.md tokens so any AI coding agent can adapt the exact physics, surfaces, and states to your stack.

### Is the Mobile Draggable Bottom Snap Sheet component free or Pro?
You can play with the live Mobile Draggable Bottom Snap Sheet demo and copy its DESIGN.md for free. The complete prompt, downloadable source code, private shadcn Registry access, and commercial client-delivery license come with VibeFather Pro.

---

[← All assets](../../README.md) · [All UI components](../README.md) · [Mobile Draggable Bottom Snap Sheet on VibeFather](https://vibefather.ai/components/mobile-draggable-bottom-snap-sheet?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
