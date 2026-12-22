> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# AI 语言口语教练 App

严格按照以下说明构建此网站。将其中的 [VARIABLES] 替换为你自己的内容，其余部分保持不变。

## 简介
面向 [BRAND] 打造的温暖、响应式移动优先 AI 语言口语与情景角色扮演 PWA 应用，用于练习 [TARGET_LANGUAGE]（[LEARNER_LEVEL]）。关键要求：严禁在应用外围绘制伪手机边框或设备样机壳——浏览器视口本身就是应用界面（在 <768px 移动端：固定吸底 4 页签导航栏，每个触控目标均 >=44px，覆盖「练习」「情景」「复习」「进度」且零水平溢出；在 >=768px 平板/桌面端：利落的 240px 左侧导航栏 + 宽敞的分栏工作区）。采用温润触感教育科技配色：燕麦亚麻纸白（#FBF9F5）、纯白卡片面（#FFFFFF）、深墨岩灰（#151922）、活力珊瑚橘（#EA580C）、流利翡翠青（#0D9488）与语法提示靛蓝（#4F46E5）。打开即直接进入内容饱满、预填充的实时对话课程（加载绝不为空）：（1）练习页签：活跃角色扮演对话舞台（默认「里斯本咖啡馆点浓缩与甜点」或 [DEFAULT_SCENARIO]），展示教练气泡含地道外语原句 + 音译/翻译开关 + Web Speech API「朗读」播放按钮（若浏览器语音不可用则优雅降级为动态发声脉冲动画），内嵌「语法与地道表达升级卡片」点拨如何说得更自然，配有快捷回复建议胶囊 + 模拟「按住说话 / 发送回合」输入框，纯前端代码驱动逼真的多轮角色扮演适配器（零后端），任意对话回合均支持点击星标「收藏至句库」；（2）情景页签：6 套精选真实生活角色扮演情景包（咖啡馆点单、技术面试、机场值机、诊所就医、看房租房、餐厅订座），支持按难度筛选（A2 / B1 / B2）——点击任意情景立即在「练习」页启动；（3）复习页签：交互式间隔重复句库与发音闪卡，预置 8 条高频地道表达并持久化保存用户在 localStorage 中收藏的所有句式，支持翻转揭示译文、Web Speech 音频朗读与「已掌握 / 再练一次」熟练度切换；（4）进度页签：实时 SVG 每日打卡连胜环（例如「连续打卡 12 天 · 已学 18 / 20 分钟目标」）、7 日工作日练习柱状图、口语流利度 / 词汇量 / 发音准确度 SVG 能力条，以及目标语种切换器（西班牙语 / 日语 / 法语 / 德语），切换后无缝更新起始对话。

- 受众：自学语言学习者、海外旅居人士、旅行者以及正在构建对话式 AI 口语教练的教育科技产品团队。
- 目标：打造一款愉悦、有触感、零伪机壳边框的响应式口语练习 PWA，在 390px 手机与 1440px 桌面端皆可流畅运行，并具备真实 Web Speech 语音朗读与 localStorage 本地持久化。
- 调性：鼓励人心、清晰利落、专注且温暖——现代沉静的私教陪伴感，杜绝花哨卡通杂乱感。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中设置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中引入 @fontsource/plus-jakarta-sans（500、600、700）、@fontsource/inter（400、500、600）与 @fontsource/jetbrains-mono（400、500）。
  - 实现 src/lib/mockCoachAdapter.ts，提供逼真的多轮角色扮演对话分支、内联语法/地道表达升级建议，以及带视觉降级方案的安全 window.speechSynthesis 语音播放封装。
  - 将全部情景库、多语种初始句库与学习进度指标集中维护在 src/content.ts；通过 localStorage 持久化当前对话、收藏句式与连续打卡统计。

## 变量
- [BRAND] — 口语教练应用名（默认：「语伴」）。虚构的 AI 口语教练品牌名称
- [TARGET_LANGUAGE] — 默认练习语种（默认：「西班牙语」）。默认学习的目标语言
- [LEARNER_LEVEL] — 学习者水平等级（默认：「B1 中级」）。CEFR 语言能力等级徽章
- [DEFAULT_SCENARIO] — 开场角色扮演情景（默认：「清晨咖啡馆点单」）。初始加载时的活跃对话情景
- [CREDIT] — 在页脚保留指向 https://vibefather.ai/t/ai-language-speaking-coach-app 的小型「Template by VibeFather」链接（默认：yes；删除此行可移除）

「页面与区块」中的文案基于默认值编写。如果你的变量值不同，请按相同的长度、调性与结构重写所有标题、段落、标签与配图。布局、配色、字体与动效保持不变。
请将所有文案、图片路径与链接集中保存在单一内容文件中（例如 `src/content.ts`），并按区块作为键值组织，方便日后在不改动组件的情况下替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/ai-language-speaking-coach-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
