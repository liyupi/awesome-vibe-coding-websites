> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 新年品牌贺岁视频工作室

请严格按照以下规范构建本网站。将其中所有的 [VARIABLES] 替换为你自己的值；其余设计、结构与交互细节保持不变。

## 简介
为 [BRAND] 构建一款生产级新年品牌与个人动态贺岁视频工作室，底层采用确定性 60fps `renderAt(t)` HTML5 Canvas 2D 渲染引擎。访客打开页面即可在首帧直接看到完整构图、光影充沛的贺岁动态画面，并可实时自定义品牌或工作室名称、SVG/Canvas 几何徽章首字母、主贺词标题、寄语副标题与版本落款；支持在五套电影级新年视觉主题之间一键切换（香槟金烟花、黑曜丝绸缎带、朱砂金箔印章、瑞士编排网格、星芒极光轨迹），在 16:9 横屏与 9:16 竖屏社媒画幅间实时预览并叠加安全区参考线，通过纯 Web Audio API 程序化合成的管弦钟琴配乐试听（带一键静音开关），生成 `#wish=` 哈希分享链接实现无后端还原播放，并在浏览器本地离线导出无水印 60fps WebM 视频与高清 2x PNG 海报。全站文案保持长青通用，严禁出现具体公历年份或日期。

- 目标受众：需要为社交媒体、电子期刊与客户致谢制作高质感新年视频贺卡的设计工作室、高端品牌、创意机构、创始人、独立创作者及市场团队。
- 核心目标：提供即开即用、纯静态部署的广电级动效工作室体验，在 1440px 桌面端与 390px 移动端首屏即呈现旗舰级成片质感，并真正在本地产出可下载的 WebM 视频与 2x PNG 海报文件。
- 气质基调：高级编辑感、克制沉稳、建筑秩序感与节庆仪式感兼具，宛如瑞士电影调色台般精密。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API 请求。
- 配置要点：
  - 在 `vite.config.ts` 中设置 `base: './'` 与 `build.sourcemap: false`，确保静态托管在任意子路径下均可正常运行且不输出 source map。
  - 在 `src/main.tsx` 中引入本地自托管的 `@fontsource/cormorant-garamond`（500、600、700）、`@fontsource/plus-jakarta-sans`（400、500、600、700）与 `@fontsource/jetbrains-mono`（400、500、600），并在等待 `document.fonts.ready` 后立即触发画布重绘，确保 Canvas 2D 首次绘制即呈现锐利准确的自定义字形。
  - 将所有默认变量文案、5 套视觉主题参数、5 款徽章几何定义、5 组品牌预设方案、5 段剧情章节标记及工作室界面标签统一集中在单文件 `src/content.ts` 中管理。
  - 在 `src/engine/renderer.ts` 中实现确定性动效引擎，导出 `renderAt(ctx, width, height, tSeconds, state)`，内部使用带固定种子的 `mulberry32` 伪随机数生成器，保证时间轴拖拽、实时播放、PNG 截帧与 WebM 导出完全逐帧一致。
  - 在 `src/engine/audio.ts` 中使用纯 Web Audio API 实现程序化音乐合成（温润丝绒管弦和声铺底、与章节节点同步的钢片琴与管钟五声音阶钟声、柔和低通滤波烟花绽放低频共振），零外部音频文件，并通过 `MediaStreamAudioDestinationNode` 支持 WebM 录屏同步混音。
  - 在 `src/engine/exporter.ts` 中实现客户端 `MediaRecorder` 60fps WebM 视频编码导出与 2x 高 DPI PNG 海报导出；在 `src/utils/share.ts` 中实现紧凑 UTF-8 base64url `#wish=` 状态编码与自动还原。
  - 在 `tailwind.config.js` 中配置自定义字体族（`display`: Cormorant Garamond、`sans`: Plus Jakarta Sans、`mono`: JetBrains Mono）以及对应黑曜石、香槟金与朱砂红的工作室色彩 Token。

## 变量
- [BRAND] — 品牌或工作室名称（默认值：「素岚造物工坊」）。显示于视频画框顶部品牌落款处，同时用于生成导出文件名。
- [MONOGRAM] — 徽章字母缩写（默认值：「SL」）。1 至 3 位大写字符，镶嵌在可选的几何 SVG/Canvas 徽章印记中央。
- [GREETING] — 新年主贺词标题（默认值：「岁启新章 · 新年快乐」）。画布中央长青展示主标题（严禁包含公历年份）。
- [TAGLINE] — 岁末致谢寄语（默认值：「谨祝所有客户、挚友与同行匠人，新岁流光常伴，万事顺遂。」）。位于主贺词下方的编辑感致谢短句。
- [EDITION_LABEL] — 版本落款标识（默认值：「子夜贺岁 · 工作室典藏版」）。位于画面眉标或底部的长青版本铭文（不含公历年份或具体日期）。
- [CREDIT] — 在页脚保留一行克制的 "Template by VibeFather" 署名链接，指向 https://vibefather.ai/t/new-year-brand-greeting-video-studio（默认保留；删除本行即可移除）

以下「页面与区块」中的文案均针对默认值编写。当你的变量值不同时，请按相同字数体量、语气与信息结构全面改写标题、正文、标签与画面文案，同时严格保持布局、配色、字体与动效规格不变。
将全部文案、资源路径与链接集中维护在一个内容文件（例如 `src/content.ts`）中并按区块键名组织，方便后续无需改动组件即可快速替换。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/new-year-brand-greeting-video-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
