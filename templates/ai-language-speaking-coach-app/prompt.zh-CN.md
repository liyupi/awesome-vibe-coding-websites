> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# AI 语言口语教练应用

请完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一款温暖、响应式、移动优先的 AI 语言口语与对话角色扮演 PWA，面向 [BRAND]，用于练习 [TARGET_LANGUAGE]（[LEARNER_LEVEL]）。关键要求：绝不要在应用周围绘制假的手机边框或设备样机——浏览器视口本身就是应用（在 <768px 移动端：粘性 4 标签底部导航栏，Practice、Scenarios、Review、Progress 的触控目标 >=44px，且零水平溢出；在 >=768px 平板/桌面端：清晰的 240px 左侧导航栏 + 宽敞的分栏工作区）。温暖的触感式 edtech 调色板：燕麦亚麻纸色（#FBF9F5）、纯卡片白（#FFFFFF）、深墨石板色（#151922）、活力珊瑚橘色（#EA580C）、流利祖母绿色（#0D9488）和语法提示靛蓝色（#4F46E5）。直接打开进入一个丰富、预填充的实时对话会话（加载时绝不为空）：(1) Practice 标签页：活跃角色扮演聊天舞台（默认 'Ordering Espresso & Pastry in Lisbon' 或 [DEFAULT_SCENARIO]），显示教练气泡，包含母语短语 + 音译/翻译切换 + Web Speech API 'Listen' 播放按钮（如果浏览器语音不可用，则优雅回退为动画说话脉冲），内联 Grammar & Natural Phrasing Upgrade Card 突出如何听起来更自然，快捷回复建议响应芯片 + 模拟的 'Hold to Speak / Send Turn' 输入，在代码中干净地推进真实的多轮角色扮演适配器（零后端），以及任意轮次上的 'Save to Phrasebook' 星标按钮；(2) Scenarios 标签页：6 个精选真实世界角色扮演包（Cafe Order、Technical Interview、Airport Check-in、Doctor Visit、Apartment Viewing、Dinner Reservation），可按难度（A2 / B1 / B2）筛选——点击任意场景会立即在 Practice 中启动它；(3) Review 标签页：交互式间隔重复短语手册与发音卡片，预置 8 个短语 + 每个用户星标短语持久化在 localStorage 中，支持翻转显示翻译、Web Speech 音频播放和 'Got It / Practice Again' 掌握度切换；(4) Progress 标签页：实时 SVG 每日连续打卡环（例如 '12-Day Streak · 18 / 20 min goal'）、7 天工作日活动条、Speaking Fluency / Vocabulary / Pronunciation SVG 技能仪表，以及目标语言切换器（Spanish / Japanese / French / German），干净地更新起始对话。

- 受众：自学语言学习者、外籍人士、旅行者，以及构建对话式 AI 口语教练的 edtech 产品团队。
- 目标：交付一款愉悦、触感式、零边框响应式语言练习 PWA，在 390px 手机和 1440px 桌面上无缝运行，具备真实 Web Speech 播放和 localStorage 持久化。
- 语气：鼓励、清晰、专注、温暖——现代平静教练风格，没有卡通式杂乱。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/plus-jakarta-sans（500、600、700）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 实现 src/lib/mockCoachAdapter.ts，提供逼真的多轮角色扮演分支、内联语法/措辞升级，以及带视觉回退的安全 window.speechSynthesis 播放封装。
  - 将场景、多语言入门短语手册和学习者进度指标集中到 src/content.ts 中；在 localStorage 中持久化活动对话、星标短语和连续学习统计。

## 变量
- [BRAND] — 语言教练应用名称（默认：“Parla”）。虚构的 AI 口语教练品牌名称
- [TARGET_LANGUAGE] — 默认练习语言（默认：“Spanish”）。默认学习语言
- [LEARNER_LEVEL] — 学习者熟练度等级（默认：“B1 Intermediate”）。CEFR 等级徽章
- [DEFAULT_SCENARIO] — 开场角色扮演标题（默认：“Morning Cafe Order”）。初始加载时的活跃对话场景
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/ai-language-speaking-coach-app（默认：是；删除此行即可移除）

页面与区块下的文案是按默认值编写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/ai-language-speaking-coach-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
