> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 爆款聊天气泡输入故事动效

严格按照下方规范构建该网站。将其中的 `[VARIABLES]` 替换为你自己的内容，其余设计、交互与动效保持不变。

## 简介
面向 [BRAND] 打造的零冗余边框纯影棚舞台 60fps 确定性聊天气泡输入故事动效，对话双方为 [SPEAKER_A] 与 [SPEAKER_B]（开场钩子台词「[HOOK_LINE]」、发件玻璃气泡主色 [ACCENT_COLOR]），对外暴露 `renderAt(ctx, width, height, tSeconds, config)` 与 `window.__VF_RENDER_AT__(t)`。画面呈现极简克制的多人对话故事，逼真的三点跳动输入中指示胶囊沿弹簧物理顺滑变形为磨砂瓷白收件气泡与透亮玻璃发件气泡，同时配合弹出式定制矢量表情回应徽章、动态双勾已读回执以及默认静音的可选 Web Audio 细腻气泡音效。默认直接开画于高光峰值帧（`t = 5.30s`），完整同屏呈现四条对话消息、矢量回应胶囊、双勾已读回执与正在跳动的三点输入指示器，零空白引帧。支持 16:9 横屏与 9:16 竖屏社交媒体比例、浅色玻璃 / 深色玻璃 / 透明 Alpha 背景模式、实时剧本编辑、本地无水印 60fps `MediaRecorder` WebM 与 2x PNG 导出，以及折叠在右下角 `data-vf-stage-chrome` 克制悬浮控制胶囊抽屉内的 Web / HyperFrames / Remotion 代码导出。

- 目标受众：需要制作高转化动画对话短片与透明视频叠加层的产品营销人员、独立创业者、SaaS 增长团队、短视频剪辑师与动效设计师。
- 核心目标：交付一套精致、零边框的 60fps 确定性 Canvas 2D 对话故事动效工作台，首帧即定格于高辨识度的完整峰值构图（同屏呈现收发玻璃气泡、矢量回应弹出、已读双勾与三点跳动输入胶囊），在 1440x900 桌面端与 390x844 移动端均清晰适配 16:9 与 9:16 且零胶囊遮挡，支持本地导出清晰 60fps WebM 与 2x PNG（透明模式完整保留 Alpha 通道），且零外部网络请求。
- 整体气质：清脆灵动的磨砂玻璃美学——透亮珍珠晨雾影棚光效、明快电光钴蓝与橘红珊瑚点缀、富有弹性的弹簧形变物理、极易辨识的现代无衬线排版以及克制的极简平衡感。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource-variable/plus-jakarta-sans (OFL-1.1)、@fontsource-variable/inter (OFL-1.1)、@fontsource-variable/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build: { sourcemap: false, target: 'es2020' }`。
  - 在 `src/main.tsx` 中导入 `@fontsource-variable/plus-jakarta-sans`、`@fontsource-variable/inter` 与 `@fontsource-variable/jetbrains-mono`，并等待 `document.fonts.ready` 后再执行首帧高 DPI Canvas 绘制。
  - 将全部可编辑默认变量（[BRAND]、[SPEAKER_A]、[SPEAKER_B]、[HOOK_LINE]、[ACCENT_COLOR]）、可编辑 4 条产品发布对话剧本（消息 1 收件 [SPEAKER_A]：[HOOK_LINE]；消息 2 发件 [SPEAKER_B]：「刚上线一小时，试用注册率涨了 34%。」配火焰回应计数 `4`；消息 3 收件 [SPEAKER_A]：「就因为砍掉了那三步新手引导就涨了 34%？」配闪电回应计数 `2`；消息 4 发件 [SPEAKER_B]：「全程零阻力，现在 14 秒就能走完结账。」配星芒回应计数 `6`）、4 套鲜活玻璃配色预设（钴蓝珊瑚 #2563EB / #F97316、翡翠琥珀 #10B981 / #F59E0B、电光紫玫 #7C3AED / #EC4899、石墨青蓝 #0F172A / #06B6D4）、3 种舞台主题（`'light'`、`'dark'`、`'transparent'`）与画幅比例（`'16:9'`、`'9:16'`）集中定义在 `src/content.ts`。
  - 在 `src/engine/renderChatStoryFx.ts` 中构建纯确定性 HTML5 Canvas 2D 聊天气泡输入故事动效引擎，导出 `renderAt(ctx, width, height, tSeconds, config)`，严禁调用 `Math.random()`，零外部图片，并使用定制 Canvas 2D 矢量图形绘制回应徽章（火焰、闪电、星芒——避免系统 Emoji 字体跨平台渲染不一致）与双勾已读回执，在挂载时注册 `window.__VF_RENDER_AT__ = (t: number) => void`。
  - 实现真实弹簧物理变形动画：三点跳动输入中胶囊以弹性宽高舒展（带轻柔 `4%` 过冲回弹）平滑过渡为完整圆角玻璃消息气泡，同步完成跳动圆点淡出与换行消息文案浮现、顶部清晰玻璃高光描边、气泡角落弹出的矢量回应胶囊以及发件气泡上的动态双勾已读回执。
  - 在 `renderAt()` 中借助 `ctx.measureText` 自动换行计算 16:9 横屏与 9:16 竖屏响应式构图，确保每条消息气泡、说话人字母头像徽章、回应胶囊、已读双勾与三点跳动输入指示器均清晰易读（390px 移动端消息正文 `>= 13.5 CSS px`），并在 1440x900 桌面端与 390x844 移动端均留出充裕影棚边距，使画布与右下角悬浮控制胶囊完全分离不触碰。
  - 在 `src/engine/sound.ts` 中纯代码通过 Web Audio API 合成轻柔触感气泡音效（消息变形落地时的轻盈上滑水滴气泡音，以及回应徽章弹出时的清脆微响），默认严格静音，仅在用户显式点击后解锁播放。
  - 在 `src/engine/codeExport.ts` 中实现参数实时同步的代码生成器，输出 `Web`（独立 Canvas/HTML，仅用本地/系统字体，零 CDN 链接）、`HyperFrames`（7.2s 确定性循环）与 `Remotion`（60fps TSX 合成组件）代码。

## 变量
- [BRAND] — 虚构团队或频道标题（默认：「北辰研发组」）。展示在极简玻璃会话顶栏中的虚构团队或工作区名称。
- [SPEAKER_A] — 收件方说话人名字（默认：「林岚」）。发送磨砂瓷白收件气泡并触发实时输入中动画的虚构成员。
- [SPEAKER_B] — 发件方说话人名字（默认：「周衍」）。发送亮色玻璃发件气泡并带双勾已读回执的虚构成员。
- [HOOK_LINE] — 开场对话钩子消息（默认：「等等——新版结账流程已经上线了吗？」）。在 `t = 0.00s` 首帧即锚定呈现的开场收件台词。
- [ACCENT_COLOR] — 发件玻璃气泡主色 HEX（默认：「#2563EB」）。驱动发件玻璃气泡、已读回执高光与活跃强调色的鲜明主色。
- [CREDIT] — 在抽屉页脚保留小号 "Template by VibeFather" 署名链接，指向 https://vibefather.ai/t/viral-chat-bubble-typing-story-fx（默认开启；删除此行即可移除）。

下方「页面与区块」中的示例文案按默认值编写。若你替换了变量值，请同步重写所有标题、说明、标签与界面文字——保持相同的篇幅、语气与信息结构，而布局、配色、字体与动效规范保持不变。
将全部文案、素材路径与链接集中放在单一内容文件（例如 `src/content.ts`）中并按区块索引，方便后续直接替换内容而无需修改组件逻辑。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/motion/viral-chat-bubble-typing-story-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
