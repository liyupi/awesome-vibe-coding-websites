# Mobile Wheel Alarm Time Picker <sup>PRO</sup>

> Zero-chrome dark industrial 3D cylindrical alarm time picker with magnetic Web Audio detents and repeat chips.

<a href="https://vibefather.ai/templates/mobile-wheel-alarm-time-picker?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/mobile-wheel-alarm-time-picker/c3dd3b25-10e3-4c95-8f8b-0bb15d91929d/webp.d51428ec66.webp" width="100%" alt="Mobile Wheel Alarm Time Picker — Dark Industrial 3D Cylindrical Alarm Picker built by Claude Opus 5.6"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/mobile-wheel-alarm-time-picker?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Mobile Wheel Alarm Time Picker is a standalone, zero-chrome tactile UI component crafted for dark-mode mobile utilities, precision instrument dashboards, and industrial SaaS interfaces. Centered cleanly on a matte obsidian studio canvas (#090B10) with zero outer navigation bars, hero copy, page footers, or commercial phone frames, the component opens directly in its signature armed 06:45 AM state so visitors immediately feel the depth and weight of its three rotating cylindrical drums. Hour, Minute, and AM/PM columns render along a curved 3D perspective drum with radial rotateX falloff, soft upper and lower housing vignettes, and a central machined selection lens flanked by luminous hairline reticle ticks. Users can flick or drag any column with pointer inertia, scroll with a wheel or trackpad, click neighboring slots, or step via keyboard arrow keys, triggering magnetic snap alignment and optional Web Audio mechanical rotary detent ticks synthesized purely in the browser. Directly below the drum housing, an interactive row of weekday repeat chips dynamically summarizes the schedule alongside a live relative countdown readout showing exact hours and minutes until the alarm rings, an audible tone preview pill, a snooze toggle, and a tactile Save Alarm action with subtle confirmation feedback. A single compact floating Controls and Code pill anchored strictly at bottom-right with data-vf-stage-chrome lets developers switch 12-hour and 24-hour clocks, toggle 1-minute or 5-minute snapping, test accent palettes, mute detent audio, or copy clean self-contained React and TypeScript source code.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) |
| Site type | Component, [Mobile App](../../types/mobile-app.md) |
| Style | [Dark](../../styles/dark.md), [Precision Dark SaaS](../../styles/precision-dark-saas.md), [Industrial](../../styles/industrial.md) |
| Effects | Drag & Physics, Micro-interactions, Tactile Sound |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Claude Code |
| Access | Pro — brief, stack and variables are public; [full prompt with VibeFather Pro](https://vibefather.ai/templates/mobile-wheel-alarm-time-picker?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/mobile-wheel-alarm-time-picker?case=c3dd3b25-10e3-4c95-8f8b-0bb15d91929d&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/mobile-wheel-alarm-time-picker/c3dd3b25-10e3-4c95-8f8b-0bb15d91929d/shot_desktop.066cc2ffb7.webp" width="100%" alt="Mobile Wheel Alarm Time Picker — KronoDial morning run alarm, built by Claude Opus 5.6 in Claude Code"></a><br>
<b>KronoDial morning run alarm</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Claude Code · <a href="https://vibefather.ai/templates/mobile-wheel-alarm-time-picker?case=c3dd3b25-10e3-4c95-8f8b-0bb15d91929d&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Fictional precision tool brand | KronoDial |
| `[ALARM_LABEL]` | Editable alarm title | Morning Run |
| `[DEFAULT_TIME]` | Initial alarm time (HH:MM AM/PM) | 06:45 AM |
| `[DEFAULT_CHIME]` | Default alarm sound tone | Copper Bell |
| `[SNOOZE_INTERVAL]` | Default snooze duration | 9m |

## How to use it

1. Get the full prompt on the [template page](https://vibefather.ai/templates/mobile-wheel-alarm-time-picker?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) (VibeFather Pro), or read the public part in [prompt.md](prompt.md).
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A sleep-tracking app team: set the brand to your product, rename the alarm label to "Wind Down" and point the chime presets at your own tone names.
- A precision instrument dashboard: keep the obsidian canvas, switch the accent to Instrument Cyan and use the 24-hour clock with 5-minute snapping.
- A design engineer's portfolio piece: label the alarm after the project, keep the floating Controls and Code pill so visitors can try palettes and copy the source.
- A fitness reminder tool: set the label to "Interval Session", default to 07:30 AM and pre-select the weekday chips your users train on.

## FAQ

### How do I change the default alarm time, label and snooze duration in the Mobile Wheel Alarm Time Picker?
The Mobile Wheel Alarm Time Picker reads its defaults from a single content file. Set the brand name, the alarm label (default "Morning Run"), the opening time (default 06:45 AM), the starting chime ("Copper Bell") and the snooze chip (default 9m) there, and the drums, tone pill and countdown all pick them up. The same file holds the weekday list, the three chime presets and the three accent palettes.

### How does the wheel picker make its clicking sound, and can I turn the detent audio off?
The Mobile Wheel Alarm Time Picker synthesizes its rotary clicks in the browser with the Web Audio API, so there are no audio files to host. Sound only starts after the first user gesture, and every integer slot crossing fires a filtered click while AM/PM switches get a deeper lock detent. The floating Controls and Code pill at the bottom right includes a mute toggle for the detent audio.

### Can I switch the alarm picker between 12-hour and 24-hour time and adjust the minute snapping?
Yes. The floating Controls and Code pill on the Mobile Wheel Alarm Time Picker switches the drums between 12-hour and 24-hour clocks and toggles minute snapping between 1-minute and 5-minute steps. It also lets you test the Signal Amber, Instrument Cyan and Precision Mint accent palettes, mute the detent ticks, and copy the self-contained React and TypeScript source.

### How do the weekday repeat chips and the countdown readout work on the alarm picker?
Below the drum housing, the Mobile Wheel Alarm Time Picker shows a row of weekday repeat chips that summarize the schedule, plus a live readout that shows the exact hours and minutes until the alarm rings. The countdown is calculated from the selected hour, minute and active repeat chips against the current local time, and the screen never shows calendar dates, month names or years.

### Can I use the Mobile Wheel Alarm Time Picker in a commercial app or client project?
Commercial and client use of the Mobile Wheel Alarm Time Picker needs VibeFather Pro, because the full prompt and the demo source code come with Pro membership. The brief, stack and variables are visible to everyone, and the free prompts and DESIGN.md files on the site are licensed for personal, non-commercial use. The demo is a single standalone component rather than a full multi-page site.

### How do I build a mobile wheel alarm time picker website template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add mobile-wheel-alarm-time-picker, replace [BRAND], [ALARM_LABEL], [DEFAULT_TIME] and [DEFAULT_CHIME] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the Mobile Wheel Alarm Time Picker website template demo?
The KronoDial morning run alarm case was built by Claude Opus 5.6 in Claude Code. Each build used the published prompt with nothing added.

### What tech stack and pages does the Mobile Wheel Alarm Time Picker website template use?
Mobile Wheel Alarm Time Picker is a single-page website template tailored for showcasing work and product launches, built with React and Tailwind CSS and drag & physics, micro-interactions and tactile sound. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the Mobile Wheel Alarm Time Picker website template free to use?
Mobile Wheel Alarm Time Picker is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the Mobile Wheel Alarm Time Picker website template work on mobile?
Yes. Every Mobile Wheel Alarm Time Picker build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) · [Mobile Wheel Alarm Time Picker on VibeFather](https://vibefather.ai/templates/mobile-wheel-alarm-time-picker?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
