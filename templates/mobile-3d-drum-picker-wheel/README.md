# Mobile 3D Drum Picker Wheel <sup>PRO</sup>

> Precision 3-column 3D cylindrical mobile drum picker wheel with inertial scroll physics and Web Audio detent ticks.

<a href="https://vibefather.ai/templates/mobile-3d-drum-picker-wheel?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/mobile-3d-drum-picker-wheel/54ea35fc-ff4c-4012-9a25-c9e029f8b13c/webp.182a064307.webp" width="100%" alt="Mobile 3D Drum Picker Wheel — 3D Cylindrical Mobile Drum Picker Wheel built by Claude Opus 5.6"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/mobile-3d-drum-picker-wheel?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Mobile 3D Drum Picker Wheel is a standalone, zero-chrome mobile selection primitive presented on a crisp frosted-daylight studio stage. Designed for product engineers and industrial-inspired UI builders who demand authentic hardware-grade tactility on the web, the component centers a precision-machined translucent wheel chassis without outer page headers, marketing clutter, or fake smartphone bezels. Three synchronized scroll-wheel columns render real CSS 3D cylindrical curvature via perspective, rotateX, and translateZ projections, smoothly wrapping tabular numerals around a virtual drum radius beneath a soft optical edge-fade mask. A recessed machined center lens bar with hairline metallic borders and sharp industrial indicator pips isolates the active selection across all three wheels while subtle tick-scale markings line the outer rails. Visitors can flick any column with mouse or touch pointer drag—experiencing realistic momentum coasting and damped spring detent snapping—or step with a scroll wheel, direct item clicks, and full arrow-key keyboard navigation. Each index crossing triggers an optional procedural Web Audio mechanical escapement tick subtly pitched by rotational velocity and unlocked cleanly on first user gesture. A compact floating Controls and Code pill anchored strictly in the bottom-right corner lets teams switch between Dispatch Slot and Duration Timer modes, tune flywheel inertia between Crisp Click, Heavy Flywheel, and Silk Glide, trigger a staggered Spin Demo, toggle light frosted or anodized slate finishes, mute audio, and copy clean self-contained React and Tailwind TSX code.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) |
| Site type | [Mobile App](../../types/mobile-app.md) |
| Style | [Frosted Daylight Product](../../styles/frosted-daylight.md), [Industrial](../../styles/industrial.md), [Minimal](../../styles/minimal.md) |
| Effects | 3D / WebGL, Drag & Physics, Tactile Sound |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Claude Code |
| Access | Pro — brief, stack and variables are public; [full prompt with VibeFather Pro](https://vibefather.ai/templates/mobile-3d-drum-picker-wheel?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/mobile-3d-drum-picker-wheel?case=54ea35fc-ff4c-4012-9a25-c9e029f8b13c&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/mobile-3d-drum-picker-wheel/54ea35fc-ff4c-4012-9a25-c9e029f8b13c/shot_desktop.23aec210cb.webp" width="100%" alt="Mobile 3D Drum Picker Wheel — Tacton Dispatch Slot Drum, built by Claude Opus 5.6 in Claude Code"></a><br>
<b>Tacton Dispatch Slot Drum</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Claude Code · <a href="https://vibefather.ai/templates/mobile-3d-drum-picker-wheel?case=54ea35fc-ff4c-4012-9a25-c9e029f8b13c&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | App or instrument brand name | Tacton |
| `[PICKER_TITLE]` | Header instrument label | Dispatch Slot |
| `[CONFIRM_LABEL]` | Primary confirmation button label | Set Slot |
| `[ACCENT_HEX]` | Industrial indicator accent hex color | #EA580C |

## How to use it

1. Get the full prompt on the [template page](https://vibefather.ai/templates/mobile-3d-drum-picker-wheel?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) (VibeFather Pro), or read the public part in [prompt.md](prompt.md).
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A delivery app slot chooser: set [PICKER_TITLE] to Delivery Time, keep the Day and Hour columns, and point [CONFIRM_LABEL] at your checkout step.
- A calm timer for meditation or focus apps: default to Duration Timer mode, set [ACCENT_HEX] to a muted tone and trim the Hr column to short sessions.
- A developer tool for scheduling deploys: rename [BRAND], use Dispatch Slot for release windows and keep the anodized slate finish for dark consoles.
- A booking widget for salons or clinics: replace the Day column with weekday names, set [CONFIRM_LABEL] to Book Now and link it to your calendar form.

## FAQ

### How do I make an iOS-style 3D wheel picker with momentum scrolling and tick sounds in React?
Start from the Mobile 3D Drum Picker Wheel prompt on VibeFather. It asks for three synchronized scroll-wheel columns rendered in real CSS 3D via perspective, rotateX and translateZ, a 60fps inertial physics engine with velocity throw, friction decay and damped spring snap-to-detent, plus a procedural Web Audio tick on each integer detent crossing, unlocked on first gesture. Pointer drag, mouse wheel, click-to-center and arrow keys all work, and the finished component is copyable as React and Tailwind CSS code.

### What can I change in the Mobile 3D Drum Picker Wheel to match my own app?
The prompt centralizes four values: [BRAND] sets the app name used in the title, aria labels and the copyable snippet; [PICKER_TITLE] is the short instrument label on the chassis; [CONFIRM_LABEL] is the two-word confirmation pill; and [ACCENT_HEX] drives the center lens indicator pips, active column ring and confirmation highlight. Column data sets and flywheel presets live beside them, so you can swap Day, Hour and Minute entries for your own lists.

### Does the Mobile 3D Drum Picker Wheel have a duration timer mode as well as a slot picker?
Yes. The Mobile 3D Drum Picker Wheel ships with two modes you switch from the floating pill in the bottom-right corner: Dispatch Slot, which shows Day, Hour and Minute columns, and Duration Timer, which shows Hr, Min and Sec. The same pill also tunes flywheel inertia between Crisp Click, Heavy Flywheel and Silk Glide, triggers a staggered Spin Demo, toggles light frosted or anodized slate finishes, and mutes audio.

### Is the drum picker usable for bookings in a client project?
Commercial and client use of the Mobile 3D Drum Picker Wheel needs VibeFather Pro. The prompt, the full TSX source and the demo come with Pro, so you can drop the wheel into a booking flow and rebrand it with your own [BRAND], [PICKER_TITLE], [CONFIRM_LABEL] and [ACCENT_HEX]. Free templates on VibeFather are limited to personal, non-commercial use, and every DESIGN.md is free to read.

### How do I get the drum picker into my own project after building it?
Open the Controls and Code pill in the bottom-right corner of the Mobile 3D Drum Picker Wheel stage and copy the self-contained React and Tailwind CSS code. The template builds as static files with Vite, has no backend, server code or external APIs, and the prompt asks for relative paths so the output runs from any subpath. You can also pull the template into a project with npx vibefather add mobile-3d-drum-picker-wheel.

### How do I build a mobile 3D drum picker wheel website template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add mobile-3d-drum-picker-wheel, replace [BRAND], [PICKER_TITLE], [CONFIRM_LABEL] and [ACCENT_HEX] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the Mobile 3D Drum Picker Wheel website template demo?
The Tacton Dispatch Slot Drum case was built by Claude Opus 5.6 in Claude Code. Each build used the published prompt with nothing added.

### What tech stack and pages does the Mobile 3D Drum Picker Wheel website template use?
Mobile 3D Drum Picker Wheel is a single-page website template tailored for showcasing work and bookings & reservations, built with React and Tailwind CSS and 3d / webgl, drag & physics and tactile sound. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the Mobile 3D Drum Picker Wheel website template free to use?
Mobile 3D Drum Picker Wheel is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the Mobile 3D Drum Picker Wheel website template work on mobile?
Yes. Every Mobile 3D Drum Picker Wheel build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) · [Mobile 3D Drum Picker Wheel on VibeFather](https://vibefather.ai/templates/mobile-3d-drum-picker-wheel?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
