> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 触感音频硬件产品发布页

请严格按照以下说明构建本网站。请将 [VARIABLES] 替换为你自己的内容，其余部分保持不变。

## 简介
为虚构工业音频品牌 [BRAND] 打造的工业极简风格触感产品发布页，聚焦便携式外景录音机与口袋合成器「[PRODUCT_MODEL]」（定价 [PRICE_USD]，批次标识「[BATCH_LABEL]」，标语「[HERO_TAGLINE]」）。首屏核心是一台完全可弹奏的精密硬件机身，采用 SVG/CSS/Canvas 绘制，配备 3 枚可拖拽旋转编码器（旋转时通过 Web Audio 合成清脆的机械刻度卡答声）、物理自锁拨动开关、带真实程序化 Web Audio 合成器/鼓组发声的触感打击垫/琴键（严格仅在用户点击后触发，配常显音频静音开关），以及实时点阵单色 LCD 示波器 Canvas。页面还包含可实时切换机身表面处理的阳极氧化配色选择器、带爆炸图 SVG 蓝图的声学工程规格、模块化磁吸配件卡片、声音引擎拆解以及吸底预购配置栏。

- 目标受众：工业设计工作室、消费电子初创团队、音频硬件制造商以及发布旗舰实体产品的创意技术团队。
- 核心目标：打造令人难忘的触感产品发布展示体验，让每一枚旋钮、开关与打击垫在光标与指尖下都具备真实的物理反馈。
- 语气风格：瑞士—德国工业精密感、细腻触感工艺、克制笃定的硬件自信。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 输出静态文件。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 在 Vite 中配置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地引入 @fontsource/space-grotesk (500, 600, 700)、@fontsource/inter (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500)。
  - 编写零依赖的 Web Audio 合成器模块 (src/audioEngine.ts)，在首次用户点击时延迟创建 AudioContext，提供机械旋钮刻度卡答声、拨动开关清脆声、复音和弦/合成器音色（由 Cutoff、Grit 与 Reverb 旋钮实时调制）、打击乐触发音，以及为点阵 LCD Canvas 供数的 AnalyserNode——并始终遵循全局静音开关状态。
  - 将全部文案、声学参数规格、4 款模块化配件、3 种阳极氧化配色与交互式合成器预设统一集中在 src/content.ts 中管理。

## 变量
- [BRAND] — 硬件制造品牌（默认：「单形声学」）。虚构工业音频品牌名称
- [PRODUCT_MODEL] — 硬件型号代号（默认：「PF-01 外景版」）。简短字母数字硬件型号
- [PRICE_USD] — 首发定价（默认：「$389」）。单台零售价格
- [HERO_TAGLINE] — 一句话产品主张（默认：「触感口袋合成器与 32 位浮点外景录音机。」）。精炼的工业发布标语
- [BATCH_LABEL] — 发货批次标签（默认：「第 01 批 · 限量发售」）。批次供应状态标识
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/tactile-audio-hardware-launch-page 的小号「Template by VibeFather」链接（默认：是；删除本行即可移除）

「页面与区块」下的文案均基于默认值编写。如果你的变量值不同，请按相同长度、语气与结构重写每一条标题、段落、标签与画面说明；布局、配色、字体与动效保持不变。
请将全部文案、图片路径与链接集中存放在同一内容文件（例如 `src/content.ts`）中并按区块分键管理，以便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/tactile-audio-hardware-launch-page?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
