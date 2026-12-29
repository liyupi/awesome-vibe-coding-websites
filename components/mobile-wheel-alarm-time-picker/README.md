# Mobile Wheel Alarm Time Picker <sup>PRO</sup>

> Zero-chrome dark industrial 3D cylindrical alarm time picker with magnetic Web Audio detents and repeat chips.

<a href="https://vibefather.ai/components/mobile-wheel-alarm-time-picker?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/mobile-wheel-alarm-time-picker/c3dd3b25-10e3-4c95-8f8b-0bb15d91929d/webp.d51428ec66.webp" width="100%" alt="Mobile Wheel Alarm Time Picker — Dark Industrial 3D Cylindrical Alarm Picker built by Claude Opus 5.6"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/components/mobile-wheel-alarm-time-picker?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Mobile Wheel Alarm Time Picker is a standalone, zero-chrome tactile UI component crafted for dark-mode mobile utilities, precision instrument dashboards, and industrial SaaS interfaces. Centered cleanly on a matte obsidian studio canvas (#090B10) with zero outer navigation bars, hero copy, page footers, or commercial phone frames, the component opens directly in its signature armed 06:45 AM state so visitors immediately feel the depth and weight of its three rotating cylindrical drums. Hour, Minute, and AM/PM columns render along a curved 3D perspective drum with radial rotateX falloff, soft upper and lower housing vignettes, and a central machined selection lens flanked by luminous hairline reticle ticks. Users can flick or drag any column with pointer inertia, scroll with a wheel or trackpad, click neighboring slots, or step via keyboard arrow keys, triggering magnetic snap alignment and optional Web Audio mechanical rotary detent ticks synthesized purely in the browser. Directly below the drum housing, an interactive row of weekday repeat chips dynamically summarizes the schedule alongside a live relative countdown readout showing exact hours and minutes until the alarm rings, an audible tone preview pill, a snooze toggle, and a tactile Save Alarm action with subtle confirmation feedback. A single compact floating Controls and Code pill anchored strictly at bottom-right with data-vf-stage-chrome lets developers switch 12-hour and 24-hour clocks, toggle 1-minute or 5-minute snapping, test accent palettes, mute detent audio, or copy clean self-contained React and TypeScript source code.

| | |
|---|---|
| Asset kind | [Standalone UI Component](../README.md) |
| Style | Dark, Precision Dark SaaS, Industrial |
| Effects | Drag & Physics, Micro-interactions, Tactile Sound |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| shadcn CLI | `npx shadcn@latest add https://vibefather.ai/r/mobile-wheel-alarm-time-picker.json` |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Claude Code |
| Access | Pro — brief, stack and variables are public; [full prompt & source with VibeFather Pro](https://vibefather.ai/components/mobile-wheel-alarm-time-picker?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/components/mobile-wheel-alarm-time-picker?case=c3dd3b25-10e3-4c95-8f8b-0bb15d91929d&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/mobile-wheel-alarm-time-picker/c3dd3b25-10e3-4c95-8f8b-0bb15d91929d/shot_desktop.066cc2ffb7.webp" width="100%" alt="Mobile Wheel Alarm Time Picker — KronoDial morning run alarm, built by Claude Opus 5.6 in Claude Code"></a><br>
<b>KronoDial morning run alarm</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Claude Code · <a href="https://vibefather.ai/components/mobile-wheel-alarm-time-picker?case=c3dd3b25-10e3-4c95-8f8b-0bb15d91929d&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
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

1. Install via your Pro `@vibefather` shadcn Registry or get the full prompt on the [component page](https://vibefather.ai/components/mobile-wheel-alarm-time-picker?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto).
2. Replace the `[VARIABLES]` with your own brand, labels and palette.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent to adapt to React, Vue, Svelte or plain HTML. [DESIGN.md](DESIGN.md) holds the standalone tokens.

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

### How do I install or reuse the Mobile Wheel Alarm Time Picker UI component in my project?
Run npx shadcn@latest add https://vibefather.ai/r/mobile-wheel-alarm-time-picker.json for direct React + Tailwind integration, or copy the full Pro prompt (npx vibefather add mobile-wheel-alarm-time-picker) and replace [BRAND], [ALARM_LABEL], [DEFAULT_TIME] and [DEFAULT_CHIME] inside Claude Code, Cursor, or Codex.

### Does Mobile Wheel Alarm Time Picker work with Vue, Svelte, Ant Design, or non-shadcn apps?
Yes. Alongside React/Tailwind source and shadcn Registry JSON, Mobile Wheel Alarm Time Picker includes a framework-agnostic prompt and Google Labs DESIGN.md tokens so any AI coding agent can adapt the exact physics, surfaces, and states to your stack.

### Is the Mobile Wheel Alarm Time Picker component free or Pro?
You can play with the live Mobile Wheel Alarm Time Picker demo and copy its DESIGN.md for free. The complete prompt, downloadable source code, private shadcn Registry access, and commercial client-delivery license come with VibeFather Pro.

---

[← All assets](../../README.md) · [All UI components](../README.md) · [Mobile Wheel Alarm Time Picker on VibeFather](https://vibefather.ai/components/mobile-wheel-alarm-time-picker?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
