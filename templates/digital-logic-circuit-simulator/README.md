# Digital Logic Circuit Simulator <sup>PRO</sup>

> Real-time digital logic circuit simulator with drag-and-drop gates, live wire propagation, timing oscilloscope and auto truth table.

<a href="https://vibefather.ai/templates/digital-logic-circuit-simulator?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/digital-logic-circuit-simulator/26eba149-e965-43a5-8444-8d59b99f13ac/webp.3117f8c4ef.webp" width="100%" alt="Digital Logic Circuit Simulator — Interactive Logic Gate &amp; Timing Analyzer built by GPT-6.3 Astra and GLM-5.4"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/digital-logic-circuit-simulator?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

An interactive dark-slate electrical engineering workbench for building, probing, and simulating digital logic circuits directly in the browser. Opens live with an animated 4-Bit Binary Counter feeding a glowing 7-Segment Hex Display and real-time multi-channel Logic Analyzer timing waveforms. Features a zoomable snap-grid schematic canvas with drag-and-drop ICs and components (Input Toggle, Adjustable Clock Oscillator, AND/OR/NOT/NAND/NOR/XOR/XNOR gates, D-Flip-Flop, SR-Latch, 2:1 MUX, 4-Bit Adder, LED Indicator, 7-Segment Hex Display, and Signal Probe), click-to-wire orthogonal signal traces that illuminate live as HIGH/LOW logic levels propagate through a genuine discrete-event simulation engine, an automatic Truth Table Generator for combinational circuits, six pre-built educational-to-CPU circuits (Full Adder, 4-Bit Ripple Counter, 7-Segment BCD Decoder, SR/D-Latch Memory Cell, 4-Bit ALU Slice, and Traffic Light FSM), 50-step Undo/Redo, and offline Schematic SVG/PNG and Netlist JSON export.

| | |
|---|---|
| Category | [Interactive Explainers & Slides](../../README.md#interactive-explainers--slides) |
| Site type | [Interactive Explainer](../../types/explainer.md), [Dashboard](../../types/dashboard.md) |
| Style | [Dark](../../styles/dark.md), [Terminal](../../styles/terminal.md), [Minimal](../../styles/minimal.md) |
| Effects | Drag & Physics, Generative / Canvas, Micro-interactions |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 1 |
| Built with | <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="13" height="13" alt=""></picture> [GPT-6.3 Astra](../../models/gpt-6-3-astra.md) in Codex, <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/zcode.svg"><img src="https://vibefather.ai/icons/tools/zcode.svg" width="13" height="13" alt=""></picture> [GLM-5.4](../../models/glm-5-4.md) in ZCode |
| Access | Pro — brief, stack and variables are public; [full prompt with VibeFather Pro](https://vibefather.ai/templates/digital-logic-circuit-simulator?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/digital-logic-circuit-simulator?case=26eba149-e965-43a5-8444-8d59b99f13ac&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/digital-logic-circuit-simulator/26eba149-e965-43a5-8444-8d59b99f13ac/shot_desktop.7b52930c50.webp" width="100%" alt="Digital Logic Circuit Simulator — SiliconBench — 4-Bit ALU &amp; Timing Lab, built by GPT-6.3 Astra in Codex"></a><br>
<b>SiliconBench — 4-Bit ALU &amp; Timing Lab</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="12" height="12" alt=""></picture>&nbsp;GPT-6.3 Astra in Codex · <a href="https://vibefather.ai/templates/digital-logic-circuit-simulator?case=26eba149-e965-43a5-8444-8d59b99f13ac&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/digital-logic-circuit-simulator?case=97a360a2-68ed-4ed1-b8a3-de6ca76c7bea&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/digital-logic-circuit-simulator/97a360a2-68ed-4ed1-b8a3-de6ca76c7bea/shot_desktop.38e494897a.webp" width="100%" alt="Digital Logic Circuit Simulator — GateLab — 4-Bit Counter &amp; Hex Decoder, built by GLM-5.4 in ZCode"></a><br>
<b>GateLab — 4-Bit Counter &amp; Hex Decoder</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/zcode.svg"><img src="https://vibefather.ai/icons/tools/zcode.svg" width="12" height="12" alt=""></picture>&nbsp;GLM-5.4 in ZCode · <a href="https://vibefather.ai/templates/digital-logic-circuit-simulator?case=97a360a2-68ed-4ed1-b8a3-de6ca76c7bea&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Logic lab brand name | GateLab |
| `[CIRCUIT_NAME]` | Default circuit title | 4-Bit Counter & Hex Display |
| `[CLOCK_HZ]` | Default clock rate label | 2.0 Hz |
| `[VOLTAGE]` | Logic family badge | 3.3V CMOS |

## How to use it

1. Get the full prompt on the [template page](https://vibefather.ai/templates/digital-logic-circuit-simulator?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) (VibeFather Pro), or read the public part in [prompt.md](prompt.md).
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A university computer architecture course: set BRAND to your department, load the 4-Bit ALU Slice preset and rewrite the inspector labels to match your lecture notation.
- A hardware hobbyist's personal lab: set CIRCUIT_NAME to your own project, keep the 2.0 Hz clock and export the Netlist JSON to archive each experiment.
- A developer-tool maker demoing a logic library: set VOLTAGE to your target logic family and replace the traffic light preset with a circuit that exercises your own gates.
- An educator building a traffic-light lesson: open the 3-Phase Traffic Light State Machine preset, lower CLOCK_HZ for a slower walkthrough and probe each state output on the analyzer.

## FAQ

### What can I actually build and run inside the Digital Logic Circuit Simulator template?
The Digital Logic Circuit Simulator template runs a real discrete-event simulation in the browser. You place input toggles, an adjustable clock, seven standard gates, a D-Flip-Flop, SR-Latch, 2:1 MUX, 4-Bit Adder, LEDs, a 7-Segment Hex Display and a Signal Probe, then click pins to wire them. Six pre-built circuits load with one click, including a Full Adder, 4-Bit Ripple Counter, 7-Segment BCD Decoder, memory cell, ALU slice and traffic light state machine.

### How does the logic analyzer and truth table help someone learning digital logic?
The Digital Logic Circuit Simulator template docks a multi-channel logic analyzer beneath the schematic that plots live HIGH and LOW square waves for the signals you probe, with rising-edge markers and pause and zoom controls. The Inspector draws an automatic truth table for combinational circuits with up to five inputs and highlights the row matching the current switch state, so you can connect a Boolean expression to the waveform and the physical circuit at the same time.

### Can I export a circuit I build to use in a report or another tool?
The Digital Logic Circuit Simulator template exports offline in three formats. You can download the schematic as a crisp SVG, render a high-DPI PNG for slides or documentation, and save or load the circuit as a Netlist JSON file. The JSON export also lets you keep a copy of your work outside the browser, since the template otherwise stores circuits in localStorage.

### How do I change the brand, clock speed and default circuit in this template?
The Digital Logic Circuit Simulator template exposes four variables: BRAND sets the lab name, CIRCUIT_NAME sets the circuit that opens on load, CLOCK_HZ sets the oscillator label, and VOLTAGE sets the logic family badge in the header. Edit them in the content file, then rewrite any headline or paragraph that mentions the defaults so the copy matches your own lab or course.

### Is the Digital Logic Circuit Simulator template suitable for teaching a class or using with clients?
The Digital Logic Circuit Simulator template is a Pro template, so commercial and client use is covered by Pro, and the source code of the demos comes with Pro as well. The published brief, stack and variables are public, while the full prompt is available to Pro members. For a classroom, the six pre-built circuits and the 50-step Undo and Redo make it practical to demonstrate a concept step by step.

### How do I build a digital logic circuit simulator website template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add digital-logic-circuit-simulator, replace [BRAND], [CIRCUIT_NAME], [CLOCK_HZ] and [VOLTAGE] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the Digital Logic Circuit Simulator website template demo?
The SiliconBench — 4-Bit ALU & Timing Lab case was built by GPT-6.3 Astra in Codex; the GateLab — 4-Bit Counter & Hex Decoder case was built by GLM-5.4 in ZCode. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the Digital Logic Circuit Simulator website template use?
Digital Logic Circuit Simulator is a single-page website template tailored for teaching & explaining and fun & play, built with React and Tailwind CSS and drag & physics, generative / canvas and micro-interactions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the Digital Logic Circuit Simulator website template free to use?
Digital Logic Circuit Simulator is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the Digital Logic Circuit Simulator website template work on mobile?
Yes. Every Digital Logic Circuit Simulator build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More Interactive Explainers & Slides](../../README.md#interactive-explainers--slides) · [Digital Logic Circuit Simulator on VibeFather](https://vibefather.ai/templates/digital-logic-circuit-simulator?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
