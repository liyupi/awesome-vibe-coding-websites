> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 双人播客分屏声波短片动效

请严格按照以下规范构建此网站。用你自己的业务内容替换 [VARIABLES] 中的变量默认值；其余视觉、布局与交互规范保持不变。

## 简介
为 [BRAND] 构建一款纯展台 60fps 确定性双人播客分屏短视频动效工作室，呈现主持人 [HOST_NAME]（「[HOST_QUOTE]」）与嘉宾 [GUEST_NAME]（「[GUEST_QUOTE]」），主通道强调色为 [ACCENT_HEX]，并暴露 renderAt(ctx, width, height, tSeconds, config) 与 window.__VF_RENDER_AT__(t)。自 t=0.4s 起双人分屏卡片即清晰明亮居中呈现，具备发言人发光边框平滑交接、同步 28 频段双声道频率波形（带峰值保持条）以及逐词高亮动态编辑字幕。内置 16:9 / 9:16 比例切换、黑曜暗黑 / 透明 Alpha / 编辑暗岩展台底色切换、节目名/嘉宾名/台词实时编辑、无水印本地 60fps WebM 与 2x PNG 导出，以及收纳于单一右下角 data-vf-stage-chrome 浮动胶囊内的 Web / HyperFrames / Remotion 代码标签页。

- 目标受众：播客制作人、科技访谈主播、视频剪辑师与独立创作者，用于将双人对话迅速制作成精致的横屏与竖屏社交媒体精彩片段。
- 核心目标：交付一款确定性 60fps 高清 HTML5 Canvas 2D 双人播客分屏动效工作室，确保 t=0.4s-0.85s 画面立刻锐利、均衡且处于活跃发言态（零空白首帧与循环黑缝），在 1440px 桌面端与 390px 移动端无缝适配 16:9 与 9:16 且零徽章裁切、零胶囊重叠，支持真透明通道本地 WebM 与 2x PNG 导出且零外部请求。
- 语气与风格：战术广播编辑风：黑曜录音棚声学景深、利落战术角标刻度、暖琥珀与冷冰青双声道区分，以及干练醒目的动态杂志字幕排版。

## 技术栈
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource-variable/space-grotesk (OFL-1.1), @fontsource-variable/inter (OFL-1.1), @fontsource-variable/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- Setup:
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false, target: 'es2020' }。
  - 在 src/main.tsx 中引入 @fontsource-variable/space-grotesk、@fontsource-variable/inter 与 @fontsource-variable/jetbrains-mono，并在首次画布绘制前等待 document.fonts.ready。
  - 将默认变量（[BRAND]、[HOST_NAME]、[GUEST_NAME]、[HOST_QUOTE]、[GUEST_QUOTE]、[ACCENT_HEX]）、发言人角色标签（'HOST · CH 01' 与 'GUEST · CH 02'）、期数徽标（'EP. 42'）、4 套双声道广播配色预设（琥珀/青 #F59E0B/#22D3EE、翠绿/紫 #34D399/#A78BFA、珊瑚/天蓝 #FB7185/#38BDF8、鎏金/绯红 #FBBF24/#F43F5E）、画幅比例（'16:9'、'9:16'）以及底色模式（'obsidian'、'transparent'、'slate'）集中维护在 src/content.ts。
  - 在 src/engine/renderPodcastReelFx.ts 中构建确定性高清 HTML5 Canvas 2D 广播短片引擎，导出 renderAt(ctx, width, height, tSeconds, config)，严禁调用 Math.random() 且零 WebGL 依赖，并在挂载时注册 window.__VF_RENDER_AT__ = (t: number) => void。
  - 在每张分屏播音间卡片内绘制精雕程序化编辑广播插画形象（带细微吸音棉纹理的建筑感演播室背景、发言时增亮的逆光轮廓光环、干净的几何编辑风半身肖像 + 演播室监听耳机 + 悬臂电容麦剪影，以及利落左下角嘉宾铭牌），呈现专业棚拍质感，零外部照片且杜绝粗糙的纯字母圆圈占位。
  - 通过与台词音节边界同步的确定性多谐波三角包络驱动两组 28 频段频率波形（当前发言声道呈 25%-95% 饱满动态柱高并带平滑下落峰值保持条与镜面微光；静听声道保持 8%-18% 舒缓棚内底噪），同时在动态字幕区逐词平滑高亮而不引发换行抖动。
  - 在 src/engine/sound.ts 中通过 Web Audio API 合成极克制的发言交接演播室微鸣提示音，默认静音且仅在用户手势后解锁。
  - 在 src/engine/codeExport.ts 中构建与当前参数实时同步的 Web（HTML5 Canvas）、HyperFrames（确定性 8.0s 时间轴）与 Remotion（60fps TSX 合成）代码生成器。

## 变量
- [BRAND] — 虚构播客节目名称（默认：「信号台 FM」）。展示于顶部编辑遥测条中的虚构广播或播客节目名。
- [HOST_NAME] — 主持人姓名（默认：「林予澄」）。显示在 CH 01 分屏卡片与当前发言徽标上的虚构主持人姓名。
- [GUEST_NAME] — 嘉宾姓名（默认：「周启明」）。显示在 CH 02 分屏卡片与当前发言徽标上的虚构嘉宾姓名。
- [HOST_QUOTE] — 主持人动态字幕台词（默认：「真正顺手的工具，会在节奏加快时依然保持冷静。」）。主持人发言时段内逐词高亮的 6-12 词简练对话句。
- [GUEST_QUOTE] — 嘉宾动态字幕台词（默认：「每一毫秒的确定性动效，都在瞬间建立产品信任感。」）。发言焦点交接至嘉宾后逐词高亮的 6-12 词回应句。
- [ACCENT_HEX] — 主持人主声道强调色（默认：「#F59E0B」）。驱动 CH 01 发光边框、声波柱与字幕高亮胶囊的核心色值。
- [CREDIT] — 在页脚保留一行小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/podcast-split-guest-waveform-reel-fx（默认保留；删除本行即可移除）

以下「页面与区块」中的示例文案按变量默认值撰写。若替换为其他业务值，请按同等篇幅、语气与结构重写所有标题、标签与数据；布局、色彩、排版与动效保持不变。
请将全部文案、资源路径与链接集中维护在单一内容文件（如 `src/content.ts`）中并按区块组织，方便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/motion/podcast-split-guest-waveform-reel-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
