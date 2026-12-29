# Spring Fluid Onboarding Stepper

> Playful white bento 4-step onboarding card with elastic progress bar, directional springs, confetti, and pop audio.

<a href="https://vibefather.ai/templates/spring-fluid-onboarding-stepper?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/spring-fluid-onboarding-stepper/62037a1a-f3b1-4e0e-9521-188b87caf9c1/webp.50a3145fa8.webp" width="100%" alt="Spring Fluid Onboarding Stepper — Spring Fluid 4-Step Onboarding Stepper UI built by Claude Opus 5.6"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/spring-fluid-onboarding-stepper?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Spring Fluid Onboarding Stepper is a joyful standalone pure-stage setup card resting on a crisp pure white studio canvas. Designed for modern SaaS products, creative apps, and indie launches, the compact four-step card pairs an elastic morphing step-progress bar with clickable step pills so visitors can advance sequentially or jump straight to any step at any moment. Each transition glides horizontally with direction-aware spring physics across four real interactive views: Workspace Identity with a live pre-filled name input, derived monospace URL preview, and geometric emblem selector; Accent Palette Picker featuring six curated swatches that live-theme the card progress bar, rings, and primary button on the spot; Primary Role Tiles arranged in a tactile bento grid with bouncy selection badges; and Ready Launch Celebration summarizing every personalized choice beneath a crisp local canvas confetti burst with one-click replay. Built in React, TypeScript, and Tailwind CSS with self-hosted typography and gesture-gated Web Audio marimba pop feedback, the component folds audio mute, step-jump and spring controls, and a clean copyable shadcn and Tailwind React TypeScript snippet into a collapsed bottom-right corner capsule tagged with data-vf-stage-chrome.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) |
| Site type | [SaaS](../../types/saas.md), [App Landing](../../types/app-landing.md) |
| Style | [Playful](../../styles/playful.md), [Minimal](../../styles/minimal.md), [Bento Grid](../../styles/bento.md) |
| Effects | Micro-interactions, Page Transitions, Tactile Sound |
| Stack | Vite 6 + React 19 + TypeScript + Tailwind CSS 4 + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Claude Code |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/spring-fluid-onboarding-stepper?case=62037a1a-f3b1-4e0e-9521-188b87caf9c1&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/spring-fluid-onboarding-stepper/62037a1a-f3b1-4e0e-9521-188b87caf9c1/shot_desktop.36344d5d11.webp" width="100%" alt="Spring Fluid Onboarding Stepper — Creative workspace setup, built by Claude Opus 5.6 in Claude Code"></a><br>
<b>Creative workspace setup</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Claude Code · <a href="https://vibefather.ai/templates/spring-fluid-onboarding-stepper?case=62037a1a-f3b1-4e0e-9521-188b87caf9c1&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Fictional Workspace Product Name | Kitework |
| `[DEFAULT_WORKSPACE]` | Pre-Filled Sample Workspace Name | Sunbeam Studio |
| `[WORKSPACE_DOMAIN]` | Workspace URL Prefix | kitework.app/ |
| `[PRIMARY_CTA]` | Forward Step Button Label | Continue |
| `[LAUNCH_CTA]` | Final Launch Button Label | Launch Workspace |

## How to use it

1. Copy [prompt.md](prompt.md), or run `npx vibefather add spring-fluid-onboarding-stepper` in your project.
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A creative app launch: set [BRAND] to your product, [DEFAULT_WORKSPACE] to a sample project, and link [LAUNCH_CTA] to your real signup form.
- A design studio intake flow: keep the emblem and palette steps, swap the role tiles for project types, and send the summary to your inbox.
- An indie maker waitlist: replace the launch button with a waitlist signup, keep the confetti on Step 4, and collect the chosen palette as a preference.
- A client-facing demo for agencies: rebrand [BRAND] per client, pre-fill [DEFAULT_WORKSPACE] with their name, and adjust [WORKSPACE_DOMAIN] to match their URL.

## FAQ

### Is the Spring Fluid Onboarding Stepper template free to use?
The Spring Fluid Onboarding Stepper template is free. Its prompt and every DESIGN.md on VibeFather are free for personal, non-commercial use under CC BY-NC 4.0, and the Pro version is what you need for commercial or client work. The demo was built by Claude Opus 5.6 in Claude Code, and the full prompt, stack and variables are published on the page.

### What does the Spring Fluid Onboarding Stepper actually include in its four steps?
The Spring Fluid Onboarding Stepper card walks through four interactive views: Workspace Identity with a pre-filled name input, live URL slug preview and six geometric emblems; an Accent Palette Picker with six swatches that re-theme the card as you click; six Primary Role Tiles in a bento grid; and a Ready Launch Celebration that summarizes your choices under a canvas confetti burst.

### How do I change the default workspace name, domain and button labels?
Edit the variables in the prompt before you hand it to your coding agent: set [BRAND] to your product name, [DEFAULT_WORKSPACE] to the sample workspace shown in Step 1, [WORKSPACE_DOMAIN] to your URL prefix, [PRIMARY_CTA] to the forward button label and [LAUNCH_CTA] to the final launch button. Keep all copy in one content file so you can swap it later without touching the components.

### Can I drop the onboarding card into an existing React app instead of using it as a standalone page?
Yes. The Spring Fluid Onboarding Stepper keeps the card separate from the floating corner controls, and the code drawer offers a one-click copy of a standalone shadcn and Tailwind CSS React TypeScript snippet. Paste that snippet into your existing React app and wire the launch button to your own signup or workspace creation flow.

### Does the confetti and pop audio respect reduced-motion settings, and how do I mute the sound?
The Spring Fluid Onboarding Stepper disables the confetti particle burst when prefers-reduced-motion is set, and the Web Audio marimba pop tones only start after a user gesture. A mute toggle sits in the floating corner capsule next to the controls popover and code drawer, so visitors can silence the sound at any point.

### How do I build a spring fluid onboarding stepper website template with AI?
Copy the prompt from this page or run npx vibefather add spring-fluid-onboarding-stepper, replace [BRAND], [DEFAULT_WORKSPACE], [WORKSPACE_DOMAIN] and [PRIMARY_CTA] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the Spring Fluid Onboarding Stepper website template demo?
The Creative workspace setup case was built by Claude Opus 5.6 in Claude Code. Each build used the published prompt with nothing added.

### What tech stack and pages does the Spring Fluid Onboarding Stepper website template use?
Spring Fluid Onboarding Stepper is a single-page website template tailored for waitlists & signups and product launches, built with React and Tailwind CSS and micro-interactions, page transitions and tactile sound. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the Spring Fluid Onboarding Stepper website template for a client or a business?
The Spring Fluid Onboarding Stepper website template prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the Spring Fluid Onboarding Stepper website template work on mobile?
Yes. Every Spring Fluid Onboarding Stepper build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) · [Spring Fluid Onboarding Stepper on VibeFather](https://vibefather.ai/templates/spring-fluid-onboarding-stepper?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
