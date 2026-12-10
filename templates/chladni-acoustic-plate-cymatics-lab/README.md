# Chladni Acoustic Plate Cymatics Lab <sup>PRO</sup>

> Hypnotic 60fps Canvas physics and Web Audio cymatics lab settling 4,500 quartz sand grains into mathematical Chladni nodal figures.

<a href="https://vibefather.ai/templates/chladni-acoustic-plate-cymatics-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/chladni-acoustic-plate-cymatics-lab/f8295469-fd37-497b-88c2-39ea0d682c45/webp.4cdd80ad8c.webp" width="100%" alt="Chladni Acoustic Plate Cymatics Lab — Chladni Plate Cymatics &amp; Web Audio Lab built by Gemini 4 Neon"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/chladni-acoustic-plate-cymatics-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文译文](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md)

A mesmerizing acoustic-physics gallery instrument simulating a vibrating Chladni square metal plate with 4,500 fine golden quartz sand grains at 60fps. Styled in Matte Black Steel Plate, Fine Quartz Sand Gold, Resonant Cyan Node, and Brass Oscillator Accent, it evaluates the genuine 2D square-plate Chladni standing-wave eigenfunction `z(x, y) = a·cos(nπx)·cos(mπy) + b·cos(mπx)·cos(nπy)` every animation frame so sand particles physically bounce away from vibrating antinodes and settle crisply onto zero-amplitude nodal lines as you adjust **Mode Indices `(n, m)` (`1..12`)**, **Symmetry Mix (`Symmetric +` vs `Antisymmetric -`)**, **Drive Amplitude**, and **Sand Grain Count (`1,500–6,000`)**. Paired with a live **Native Web Audio API Resonant Plate Sine/Bowed-Harmonic Tone Generator** (`f ∝ n² + m²`), **Auto-Harmonic Sweep Mode**, **Scatter / Shake Plate** trigger, **1-Click High-Res PNG Mandala Snapshot Download**, and `localStorage` Saved Resonances.

| | |
|---|---|
| Category | [More Landing Pages](../../README.md#more-landing-pages) |
| Site type | [Tactile UI](../../types/tactile-ui.md) |
| Style | [Minimal](../../styles/minimal.md), [Dark](../../styles/dark.md), [Tactile](../../styles/tactile.md) |
| Effects | Tactile Sound, Canvas Export, Canvas Animation |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/gemini.svg" width="13" height="13" alt=""> [Gemini 4 Neon](../../models/gemini-4-neon.md) in Antigravity |
| Access | Pro — brief, stack and variables are public; [full prompt with VibeFather Pro](https://vibefather.ai/templates/chladni-acoustic-plate-cymatics-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/chladni-acoustic-plate-cymatics-lab?case=f8295469-fd37-497b-88c2-39ea0d682c45&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/chladni-acoustic-plate-cymatics-lab/f8295469-fd37-497b-88c2-39ea0d682c45/shot_desktop.993643b698.webp" width="100%" alt="Chladni Acoustic Plate Cymatics Lab — NodalPlate — Chladni Acoustic Cymatics Lab, built by Gemini 4 Neon in Antigravity"></a><br>
<b>NodalPlate — Chladni Acoustic Cymatics Lab</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/gemini.svg" width="12" height="12" alt="">&nbsp;Gemini 4 Neon in Antigravity · <a href="https://vibefather.ai/templates/chladni-acoustic-plate-cymatics-lab?case=f8295469-fd37-497b-88c2-39ea0d682c45&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Chladni cymatics lab name | NodalPlate |
| `[BRAND_SLUG]` | Lowercase domain handle | nodalplate |
| `[DEFAULT_MODE]` | Initial resonant mode label | Mode (3, 5) · Symmetric · 640 Hz |
| `[ENGINE_BADGE]` | Simulation capability pill | 2D Wave Eigenfunction · 4,500 Grains @ 60fps |
| `[EXPORT_HINT]` | Snapshot download CTA hint | Export 2x PNG Nodal Mandala |

## How to use it

1. Get the full prompt on the [template page](https://vibefather.ai/templates/chladni-acoustic-plate-cymatics-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) (VibeFather Pro), or read the public part in [prompt.md](prompt.md).
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A physics teacher: set [BRAND] to your department, keep Mode (3, 5) as the opening figure, and use the PNG export for worksheet diagrams of nodal lines.
- A sound artist: rename [BRAND] to your studio, keep Auto-Harmonic Sweep running during installations, and save favourite resonances for each performance piece.
- A science museum kiosk: set [ENGINE_BADGE] to your exhibit label, raise Sand Grain Count for large screens, and add a short instruction card beside the plate.
- A generative design portfolio: use [BRAND_SLUG] in exported PNG filenames, set [EXPORT_HINT] to your download wording, and show saved resonances as a gallery of mandalas.

## FAQ

### How does the Chladni Acoustic Plate Cymatics Lab make sand form patterns?
The Chladni Acoustic Plate Cymatics Lab evaluates the genuine 2D square-plate standing-wave eigenfunction z(x, y) = a·cos(nπx)·cos(mπy) + b·cos(mπx)·cos(nπy) every animation frame. Sand grains are pushed by stochastic agitation proportional to the wave amplitude and drift toward the zero-amplitude nodal lines, so 4,500 quartz particles settle into crisp golden figures within 1.5 to 3 seconds of changing the mode.

### Can I download the sand mandala as an image from the cymatics lab?
Yes. The Chladni Acoustic Plate Cymatics Lab includes a one-click high-resolution PNG snapshot download that exports the current nodal mandala directly from the canvas. The button is labelled with the EXPORT_HINT variable, defaulting to "Export 2x PNG Nodal Mandala", and the filename uses your BRAND_SLUG handle, so you can save the figure for slides, prints or teaching material.

### Does the cymatics lab play sound, and how do I turn it on?
The Chladni Acoustic Plate Cymatics Lab synthesizes a resonant metal-plate tone with the native Web Audio API, combining a fundamental sine and a subtle second harmonic scaled to n² + m² and mapped to 160–1,400 Hz. Audio is off by default; click the Audio On control to start it. The tone changes as you adjust Mode Indices (n, m), Symmetry Mix and Drive Amplitude, and Auto-Harmonic Sweep Mode steps through modes automatically.

### Which controls can I change in the Chladni cymatics simulation?
The Chladni Acoustic Plate Cymatics Lab exposes Mode Indices (n, m) from 1 to 12, a Symmetry Mix toggle between Symmetric + and Antisymmetric -, Drive Amplitude, and Sand Grain Count from 1,500 to 6,000. A Scatter / Shake Plate trigger re-agitates the grains, Auto-Harmonic Sweep Mode moves through resonances, and saved resonances are stored in localStorage so you can return to a figure later.

### Can I use the Chladni Acoustic Plate Cymatics Lab for teaching or client work?
The Chladni Acoustic Plate Cymatics Lab is a Pro template, so commercial and client use requires Pro membership, which also gives you the full prompt and the demo source code. For personal, non-commercial use, the published brief and every DESIGN.md are free under CC BY-NC 4.0. The single-page lab runs as static files, so it can be shared in a classroom or embedded in a science presentation once you hold Pro.

### How do I build a chladni acoustic plate cymatics lab website template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add chladni-acoustic-plate-cymatics-lab, replace [BRAND], [BRAND_SLUG], [DEFAULT_MODE] and [ENGINE_BADGE] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the Chladni Acoustic Plate Cymatics Lab website template demo?
The NodalPlate — Chladni Acoustic Cymatics Lab case was built by Gemini 4 Neon in Antigravity. Each build used the published prompt with nothing added.

### What tech stack and pages does the Chladni Acoustic Plate Cymatics Lab website template use?
Chladni Acoustic Plate Cymatics Lab is a single-page website template tailored for interactive demo and education, built with Tailwind CSS, React and Vite and tactile sound, canvas export and canvas animation. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the Chladni Acoustic Plate Cymatics Lab website template free to use?
Chladni Acoustic Plate Cymatics Lab is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the Chladni Acoustic Plate Cymatics Lab website template work on mobile?
Yes. Every Chladni Acoustic Plate Cymatics Lab build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More More Landing Pages](../../README.md#more-landing-pages) · [Chladni Acoustic Plate Cymatics Lab on VibeFather](https://vibefather.ai/templates/chladni-acoustic-plate-cymatics-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
