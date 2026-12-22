# Flashcard Language Learning App

> Spaced-repetition flashcard PWA with 3D flip cards, pronunciation, quiz mode, and streak stats.

<a href="https://vibefather.ai/templates/flashcard-language-learning-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/flashcard-language-learning-app/e50ad1d4-89e7-4a35-8244-aa4cfbd5f746/webp.fc9a1f0a59.webp" width="100%" alt="Flashcard Language Learning App — Spaced-Repetition Flashcard Study PWA built by GLM-5.4 and Gemini 4 Neon"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/flashcard-language-learning-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Flashcard Language Learning App is a warm, tactile spaced-repetition study PWA designed for language learners, travelers, and students reviewing vocabulary across phone and laptop. Built with true three-breakpoint responsiveness and zero fake phone borders, mobile viewports under 768px present a native four-tab bottom navigation bar (Study, Decks, Quiz, Stats), while tablets and desktops open into a left sidebar and wide focused study desk. Four practical starter decks ship pre-loaded out of the box—Travel Spanish, Japanese Kana & Phrases, French Café, and Design Terms—with 32 curated cards ready to study immediately. Each study session features a crisp CSS 3D flip animation triggered by tap or Spacebar, browser Web Speech synthesis pronunciation with graceful visual feedback, and four spaced-repetition rating buttons (Again, Hard, Good, Easy) that calculate real next-review intervals stored in localStorage. Learners can test recall in a 4-option multiple-choice Quiz mode with instant streak tracking, author custom flashcards in a dedicated modal, and monitor daily review progress through an SVG goal ring and 28-day consistency heatmap. Customize the brand, learner name, daily card goal, and featured deck inside src/content.ts.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) |
| Site type | [Mobile App](../../types/mobile-app.md) |
| Style | [Minimal](../../styles/minimal.md), [Playful](../../styles/playful.md), [Editorial](../../styles/editorial.md) |
| Effects | 3D / WebGL, Micro-interactions, Page Transitions |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 1 |
| Built with | <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/zcode.svg"><img src="https://vibefather.ai/icons/tools/zcode.svg" width="13" height="13" alt=""></picture> [GLM-5.4](../../models/glm-5-4.md) in ZCode, <img src="https://vibefather.ai/icons/tools/gemini.svg" width="13" height="13" alt=""> [Gemini 4 Neon](../../models/gemini-4-neon.md) in Antigravity |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/flashcard-language-learning-app?case=e50ad1d4-89e7-4a35-8244-aa4cfbd5f746&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/flashcard-language-learning-app/e50ad1d4-89e7-4a35-8244-aa4cfbd5f746/shot_desktop.4ca19a9700.webp" width="100%" alt="Flashcard Language Learning App — Medical &amp; biology exam flashcards, built by GLM-5.4 in ZCode"></a><br>
<b>Medical &amp; biology exam flashcards</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/zcode.svg"><img src="https://vibefather.ai/icons/tools/zcode.svg" width="12" height="12" alt=""></picture>&nbsp;GLM-5.4 in ZCode · <a href="https://vibefather.ai/templates/flashcard-language-learning-app?case=e50ad1d4-89e7-4a35-8244-aa4cfbd5f746&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/flashcard-language-learning-app?case=798ac9db-8445-49c1-b5fc-d56c91a1d46b&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/flashcard-language-learning-app/798ac9db-8445-49c1-b5fc-d56c91a1d46b/shot_desktop.e8b1470087.webp" width="100%" alt="Flashcard Language Learning App — Multilingual travel &amp; design flashcards, built by Gemini 4 Neon in Antigravity"></a><br>
<b>Multilingual travel &amp; design flashcards</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/gemini.svg" width="12" height="12" alt="">&nbsp;Gemini 4 Neon in Antigravity · <a href="https://vibefather.ai/templates/flashcard-language-learning-app?case=798ac9db-8445-49c1-b5fc-d56c91a1d46b&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Study app name | KanaLeaf |
| `[LEARNER_NAME]` | Learner display name | Elena Brooks |
| `[DAILY_GOAL]` | Daily review goal | 20 cards |
| `[PRIMARY_DECK]` | Default active deck | Travel Spanish |
| `[STREAK_LABEL]` | Active streak badge | 9-Day Study Streak |

## How to use it

1. Copy [prompt.md](prompt.md), or run `npx vibefather add flashcard-language-learning-app` in your project.
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A language school: set BRAND to the school name, replace the four starter decks with your course vocabulary and point PRIMARY_DECK at the deck for the current term.
- A medical or biology student: swap the seed cards for anatomy and exam terms, keep the Quiz view for recall practice and raise DAILY_GOAL before finals.
- A corporate onboarding lead: rename the decks to company jargon and product terms, set LEARNER_NAME per new hire and use the 28-day heatmap to track their first month.
- A solo traveler: keep Travel Spanish as PRIMARY_DECK, add phrases for your next trip through the Create Card modal and set a small DAILY_GOAL you can keep up.

## FAQ

### How does the spaced repetition work in the Flashcard Language Learning App template?
The Flashcard Language Learning App template gives each card four rating buttons — Again, Hard, Good and Easy — that set the next review interval. Rating a card advances the queue, updates the deck's mastery count and increases today's reviewed total. All intervals and progress are saved in localStorage, so a learner's schedule survives a page reload without any backend or account.

### What comes pre-loaded in the Flashcard Language Learning App template?
The Flashcard Language Learning App template ships with four starter decks: Travel Spanish, Japanese Kana & Phrases, French Café and Design Terms, holding 32 curated cards in total. Every card has a term, phonetic hint, translation, example sentence and usage note, so the first screen is ready to flip and study immediately. You can add your own cards through the Create Card modal.

### Can I change the app name, learner name and daily review goal?
Yes. The Flashcard Language Learning App template keeps its copy in one content file with five variables: BRAND for the app name, LEARNER_NAME for the profile, DAILY_GOAL for the daily target shown on the goal ring, PRIMARY_DECK for the deck selected on the Study tab, and STREAK_LABEL for the streak badge in the sidebar and Stats header. Change them and rewrite the headlines to match.

### How does pronunciation audio work without an external API?
The Flashcard Language Learning App template uses the browser's built-in speech synthesis for the Listen button on each card, so there is no external text-to-speech service and no API key. When a browser does not support it, the button shows a visual pulse instead of audio. Voice quality and available languages depend on the learner's browser and operating system.

### Is the Flashcard Language Learning App template free to use?
The prompt for the Flashcard Language Learning App template and every DESIGN.md on VibeFather are free for personal, non-commercial use under CC BY-NC 4.0. Commercial or client work needs a Pro license, which also gives you the full prompt and the source code of the demos. You can add the template to a project with the vibefather add command.

### How do I build a flashcard language learning app template with AI?
Copy the prompt from this page or run npx vibefather add flashcard-language-learning-app, replace [BRAND], [LEARNER_NAME], [DAILY_GOAL] and [PRIMARY_DECK] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the Flashcard Language Learning App template demo?
The Medical & biology exam flashcards case was built by GLM-5.4 in ZCode; the Multilingual travel & design flashcards case was built by Gemini 4 Neon in Antigravity. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the Flashcard Language Learning App template use?
Flashcard Language Learning App is a single-page website template tailored for teaching & explaining and fun & play, built with React and Tailwind CSS and 3d / webgl, micro-interactions and page transitions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the Flashcard Language Learning App template for a client or a business?
The Flashcard Language Learning App template prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the Flashcard Language Learning App template work on mobile?
Yes. Every Flashcard Language Learning App build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) · [Flashcard Language Learning App on VibeFather](https://vibefather.ai/templates/flashcard-language-learning-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
