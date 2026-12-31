> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 间隔重复语言闪卡学习应用

请严格按照下方规范构建本网站。将 `[VARIABLES]` 替换为你的自定义值，其余视觉与交互规范保持不变。

## 简介
面向语言学习者的暖纸编辑风间隔重复（SRS）闪卡学习 Web 应用，为 `[BRAND]` 打造。它将日语、西班牙语、法语与德语词库中的 3D 翻转纸质词汇卡片、真正的 SM-2「重来 / 困难 / 良好 / 简单」间隔调度算法、支持音标与音节拆解开关的 Web Speech 发音朗读、交互式 SVG 遗忘与保持曲线以及 10 周滚动复习热力图融为一体，并内置完整的词库编辑器与 JSON 导入导出及 `localStorage` 本地持久化。作为真正的三断点响应式移动优先 Web 应用交付，移动端采用底部标签栏，平板与桌面端自适应切换为暖纸编辑左侧栏与宽敞学习工作区——绝不套用任何假手机边框外壳。

- 目标受众：追求安静、无干扰、可离线使用的间隔重复学习工作台的自学语言者、多语种学习者、高校学生与教育工作者。
- 产品目标：让每一次复习都像在安静的书桌前翻阅典雅的档案索引卡片，同时让学习者清晰透明地掌握 SM-2 调度间隔、语音发音、记忆保持曲线与可迁移的 JSON 词库。
- 语气风格：沉静、书卷气、专注且典藏感——清晰的凸版印刷质感与纸张层次，零卡通吉祥物，零游戏化噪音。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/newsreader (OFL-1.1)、@fontsource/dm-sans (OFL-1.1)、@fontsource/ibm-plex-mono (OFL-1.1)
- 构建：`npm run build` → 静态文件输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build: { sourcemap: false, outDir: 'dist' }`，确保静态子路径托管资源加载无误且不输出 source map。
  - 在 `src/main.tsx` 中引入 `@fontsource/newsreader` (400, 500, 600, 700)、`@fontsource/dm-sans` (400, 500, 600, 700) 与 `@fontsource/ibm-plex-mono` (400, 500, 600)，并在 `tailwind.config.js` 中分别映射到 `font-serif`、`font-sans` 与 `font-mono`，为日文汉字与假名配备清爽的 CJK 衬线回退字体。
  - 将全部品牌文案、学习者默认配置、4 套预置语言词库（日语、西班牙语、法语、德语——每套 8 张精选真实词卡，共 32 张，包含目标词条、读音/假名或词素拆解、IPA 音标、音节切分、词性、释义、语境注释、例句、例句译文及初始 SM-2 状态）以及 10 周滚动复习热力图种子数据集中在单一 `src/content.ts` 文件中。
  - 在 `src/lib/srs.ts` 中实现真实的 SM-2 调度引擎，为「重来」「困难」「良好」「简单」四个等级计算实时预览间隔与更新后的 `repetitions`、`easeFactor`（下限 1.30）、`intervalDays` 以及卡片状态（`'new' | 'learning' | 'review' | 'mature'`）。
  - 在 `src/lib/speech.ts` 中基于浏览器 Web Speech API（`window.speechSynthesis`，对应语言标签 `ja-JP`、`es-ES`、`fr-FR`、`de-DE`，支持实时 1.0x / 0.7x 语速切换）实现发音朗读，并在 `src/lib/audio.ts` 中配套柔和的程序化 Web Audio API 声学回退音效与轻柔翻纸/评分提示音。首次用户手势前严禁初始化 `AudioContext`，音量克制（`<= 0.08`），并提供常驻静音开关。
  - 在 `src/lib/storage.ts` 中实现与 `window.location.hash` 同步的 Hash 路由（`#/`、`#/decks`、`#/retention`、`#/editor`）及带版本号的 `localStorage` 持久化，完整保存全部词库、SM-2 卡片进度、当日复习计数、滚动热力图增量、当前词库、音标开关、朗读语速与静音状态，并支持 JSON 词库导入导出与「重置演示词库」。
  - 对所有 SM-2 间隔、简易度因子、复习次数与保持曲线坐标刻度启用 `font-variant-numeric: tabular-nums`，并全面遵循 `prefers-reduced-motion: reduce`（将 3D 翻卡旋转优雅退化为 150ms 清爽淡入淡出）。

## 变量
- `[BRAND]` — 应用品牌名称（默认值：「词脉书桌」）。展示在编辑侧栏、顶部徽标与页面标题中的虚构语言学习品牌。
- `[LEARNER_NAME]` — 学习者名字（默认值：「林栖」）。显示在沉静学习会话顶部与记忆保持摘要中的虚构学习者称呼。
- `[DEFAULT_DECK]` — 初始激活语言词库（默认值：「Japanese」）。首屏默认加载的四套预置语言词库之一：Japanese、Spanish、French 或 German。
- `[DAILY_GOAL]` — 每日复习卡片目标（默认值："25"）。用于计算每日学习目标进度环与完成条的数字目标。
- `[TTS_ACCENT_SPEED]` — 默认发音朗读语速（默认值："1.0"）。初始语音合成播放速率（`'1.0'` 自然语速或 `'0.7'` 慢速清晰发音），学习者可在应用内实时切换。
- `[CREDIT]` — 在页脚保留小号 "Template by VibeFather" 署名链接，指向 https://vibefather.ai/t/spaced-repetition-language-study-app（默认保留；删除本行即可移除）

下方「页面与区块」中的示例文案均基于默认值撰写。若你修改了变量值，请保持相同长度、语气与信息结构，同步改写所有标题、段落、标签与图示内容；布局、色彩、排版与动效规范保持不变。
请将全部文案、资源路径与链接集中放在单一内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/language-flashcard-srs-study-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
