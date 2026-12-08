> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 触感环境声景现场混音器

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一款为 [BRAND]（[CHASSIS_SPEC]，默认场景 '[DEFAULT_SCENE]'，'[AUDIO_BADGE]'）打造的、具有触感机械质感的现场录音机风格 Web Audio 环境音景混音器。它通过 Web Audio API 实时合成 6 个各具特色的舒缓氛围声音通道，完全不依赖任何外部音频文件，并驱动实体垂直推子、一个旋转式 Master Warmth 滤波旋钮、实时双指针 VU 表，以及一个淡出睡眠定时器。

- 受众：软件工程师、作家、设计师、学生，以及热爱触感音频硬件的人。
- 目标：在浏览器中提供一台真正舒缓、零延迟的专注音景控制台，其手感与听感都像一台令人向往的日本口袋现场录音机。
- 基调：精密便携式广播录音机——拉丝银色铝材、温暖发光的琥珀色 VU 表盘、舒缓的模拟触感。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/ibm-plex-sans (OFL-1.1)、@fontsource/ibm-plex-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 始终在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，以便 dist/index.html 加载相对路径的 ./assets/... 脚本和样式表（绝不要使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/space-grotesk（500、600、700）、@fontsource/ibm-plex-sans（400、500、600）和 @fontsource/ibm-plex-mono（400、500、600）。
  - 使用 Web Audio API 100% 在客户端合成全部 6 种环境音景（粉红/布朗/白噪声循环 + 带通/低通谐振滤波器 + 缓慢有机 LFO 调制 + 细微黑胶脉冲爆裂声生成器 + 立体声 40Hz 双耳正弦振荡器），路由到 Master Low-Pass Warmth 滤波器和 Stereo AnalyserNode，驱动动画双指针模拟 VU 表。

## 变量
- [BRAND] — 现场混音器硬件名称（默认："FieldDeck F6"）。虚构的便携式声音混音器名称
- [BRAND_SLUG] — LocalStorage 预设键（默认："fielddeck"）。已保存用户混音的键前缀
- [CHASSIS_SPEC] — 顶部机壳刻印规格（默认："FD-06 STEREO FIELD SOUNDSCAPE UNIT"）。硬件边框铭牌
- [DEFAULT_SCENE] — 初始激活的场景预设（默认："Deep Code Rain"）。加载时激活的混音
- [AUDIO_BADGE] — 引擎徽标标签（默认："Procedural Web Audio · Offline"）。状态胶囊
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/tactile-ambient-soundscape-field-mixer（默认：是；删除此行即可移除）

Pages & Sections 下的文案是按默认值编写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/tactile-ambient-soundscape-field-mixer?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
