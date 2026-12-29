> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 互动投票进度条飙升动效

请严格按照下方规范构建本网站。将其中的 [VARIABLES] 替换为你自己的内容，其余视觉、交互与架构细节保持不变。

## 简介
一个纯工作室舞台式的 60fps 磨砂日光与高表现力色调短视频投票浮层动效工作室，主画布占据视口 85% 以上空间。画面包含带镜面高光描边的半透明磨砂玻璃投票卡片、清晰粗体提问、三枚圆角触感选项条、编排精准的点击波纹选中动效、弹性飙升的百分比进度填充、等宽滚动总票数计数器、胜出对勾微粒绽放特效、纯代码合成的 Web Audio 气泡点击与飙升音效、透明/实色背景预设、浏览器本地无水印 60fps WebM 与 2x PNG 导出，以及实时参数同步的 Web / HyperFrames / Remotion 代码片段。

- 目标受众：短视频剪辑师、内容创作者、播客制作人、产品营销团队以及需要在视频画面上叠加高质感透明投票卡的课程讲师。
- 核心目标：交付一个触感清脆、极易辨识、即导即用的透明 60fps 磨砂投票飙升工作室，确保在 t=0.8s–1.5s 区间内卡片、点击波纹、飙升进度条与胜出对勾爆发即清晰锐利，在 1440x900 桌面端与 390x844 移动端均平滑适配 16:9、9:16 与 1:1 比例，支持本地导出带真实 Alpha 通道的 60fps WebM 与 2x PNG，并输出实时同步的 Web / HyperFrames / Remotion 代码。
- 视觉调性：通透日光磨砂玻璃与活力高表现力色调的融合——柔和半透明光层、鲜明电光鸢尾紫与珊瑚红点缀、明快弹簧动效节奏与毫不费力的阅读清晰度。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/plus-jakarta-sans (OFL)、@fontsource/inter (OFL)、@fontsource/jetbrains-mono (OFL)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build.sourcemap: false`，确保相对静态路径稳定解析且不输出任何 source map。
  - 在 `src/main.tsx` 中本地引入 `@fontsource/plus-jakarta-sans`（字重 600、700、800）、`@fontsource/inter`（字重 400、500、600）与 `@fontsource/jetbrains-mono`（字重 600、700），并在首帧画布渲染前等待 `document.fonts.ready`。
  - 将默认频道徽章、投票提问、三个可编辑投票选项（动态字体排印 62%、3D 玻璃产品循环 24%、胶片编辑质感 14%）、胜出项索引、总票数、高表现力强调色板与背景预设集中存放在单一的 `src/content.ts` 文件中。
  - 在 `src/engine/renderPollSurgeFx.ts` 中构建确定性 HTML5 Canvas 2D 渲染器，暴露 `renderAt(ctx, width, height, tSeconds, config)` 接口，确保实时 60fps 播放、时间轴拖动、2x PNG 导出与 60fps WebM 录制 100% 逐帧一致，严禁调用 `Math.random()`（按粒子索引确定性计算爆裂角度与距离）。
  - 在 `src/engine/sound.ts` 中纯粹通过 Web Audio API 合成俏皮触觉拟音（选中时的清脆气泡点击声、进度条飙升时的平滑上扬音高光泽，以及胜出对勾锁定时的明快双音马林巴铃音），严格在用户交互后解锁。
  - 在 `src/engine/codeExport.ts` 中实现参数实时同步的 Web (Canvas/JS)、HyperFrames 与 Remotion (TSX) 代码生成器。

## 变量
- [BRAND] — 创作者或频道徽章（默认值："脉动工坊"）。显示在顶部实时投票胶囊内的虚构创作工作室、播客或频道名称（严禁使用任何真实社交平台名称）。
- [POLL_QUESTION] — 投票提问标题（默认值："哪一种视觉风格最适合你的下一支发布片？"）。醒目展示在磨砂投票卡顶部的 1–2 行简洁投票问题。
- [TOTAL_VOTES] — 总票数数值（默认值："12840"）。在卡片底部从 0 平滑滚动递增至格式化票数的整数值（严禁包含公历日期或时间戳）。
- [ACCENT_COLOR] — 胜出进度条强调色十六进制值（默认值："#5B4CFF"）。用于胜出选项进度条渐变、实时脉动胶囊与点击波纹的鲜明色调主色。
- [CREDIT] — 在折叠工作室抽屉页脚保留小号 "Template by VibeFather" 链接指向 https://vibefather.ai/t/social-poll-vote-bar-surge-fx（默认保留；删除此行可移除）。

下方「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按相同的篇幅、语气与结构重写所有标题、标签与说明文字；布局、配色、字体与动效保持原规范。
将全部文案、素材路径与链接集中保存在单一内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/social-poll-vote-bar-surge-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
