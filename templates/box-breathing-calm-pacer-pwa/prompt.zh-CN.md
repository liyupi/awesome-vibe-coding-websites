> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 方块呼吸与平静节拍器 PWA

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一款宁静的无边框日光桉树移动端 PWA 呼吸引导器（[BRAND]，默认 '[DEFAULT_PROTOCOL]'、'[SESSION_GOAL]'、'[CHIME_LABEL]'）。通过丝滑 60fps 的有机扩张呼吸环引导 4 种经过验证的呼吸模式及自定义时序，可选合成 Web Audio 西藏颂钵音效，会话后平静状态自评，以及 14 天 localStorage 练习热力图。

- 受众：忙碌的创始人、利用神经系统重置休息的开发者、运动员、应对考试压力的学生，以及移动端健康 PWA 构建者。
- 目标：直接进入宁静、零摩擦的呼吸圆环，让任何人都能一键完成 3 分钟生理重置，无杂乱元素，无虚假手机边框。
- 基调：宁静的北欧水疗极简主义——晨雾亚麻、桉树鼠尾草般的 calm、不慌不忙的有机呼吸物理感，以及完全的视觉静止。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/fraunces（OFL-1.1）、@fontsource/plus-jakarta-sans（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 始终在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，以便 dist/index.html 加载相对路径的 ./assets/... 脚本和样式表（绝不使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/fraunces（400、500、600）、@fontsource/plus-jakarta-sans（400、500、600、700）和 @fontsource/jetbrains-mono（400、500、600）。
  - 构建为严格的零边框（ZERO-BEZEL）响应式移动端 PWA：在 390x844 下为边到边的宁静移动端外壳，具有充裕的 48px+ 触控目标和固定的 3 标签底部栏（`Breathe`、`Protocols`、`Journal`），在 1440x900 桌面端干净地扩展为居中的宁静日光圣所，且零虚假手机模型边框。
  - 通过 Web Audio API 原生合成柔和的西藏颂钵谐波钟声（分层基频 + 微妙的失谐 2.76x 泛音正弦分音，带有柔和的 2.2s 指数衰减），在启用声音时于吸气/屏息/呼气过渡时微妙触发——零外部音频 URL。

## 变量
- [BRAND] — 呼吸练习 PWA 名称（默认："StillLung"）。虚构的宁静日光移动健康应用
- [BRAND_SLUG] — 小写域名标识（默认："stilllung"）。用于 localStorage 键前缀
- [DEFAULT_PROTOCOL] — 默认激活的呼吸节奏（默认："Box 4-4-4-4 · Focused Equilibrium"）。初始激活方案标签
- [SESSION_GOAL] — 每日练习目标胶囊（默认："3–5 Min Daily Reset"）。显示在宁静页头中
- [CHIME_LABEL] — 音频提示开关描述（默认："Synthesized Singing-Bowl Cues"）。音频开关工具提示
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/box-breathing-calm-pacer-pwa（默认：是；删除此行即可移除）

页面与区块下的文案是为默认值编写的。如果你的值不同，请为它们重写每个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/box-breathing-calm-pacer-pwa?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
