> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 动态图形时间轴编辑器

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简要说明
一款为 [BRAND] 打造的精密暗房风格浏览器动态图形合成器与关键帧时间轴编辑器（默认合成 '[CLIP_TITLE]'、'[FPS_BADGE]'、'[ASPECT]'）。采用哑光黑曜石炭灰色、细线石板灰面板、电光珊瑚色播放头/关键帧菱形标记，以及信号薄荷色播放控制高亮，其功能包括：(1) 顶部合成栏（品牌、4 个预置动态模板切换器、宽高比 16:9 / 9:16 / 1:1、撤销/重做、导出 2x PNG 帧与导出 WebM 片段），(2) 中央 60fps HTML5 Canvas 2D 舞台，配有清晰的安全区域参考线，并在标志性主时间戳（6.00s 中的 t = 2.10s）处以暂停/定格状态打开，使第 1 帧在视觉上丰富且富有动感——点击播放或按空格键即可流畅播放完整的 6 秒多层合成，(3) 右侧图层与动态检查器（编辑所选片段的文本、副文案、指标值、位置 X/Y、缩放、旋转、不透明度、颜色主题、入场/出场动态样式——Slide Spring / Kinetic Mask / Pop Scale / Blur Rise——以及缓动曲线可视化器），以及 (4) 全宽底部专业多轨关键帧时间轴，带有可拖拽擦洗的 SMPTE 时间码标尺（`00:00:00`–`00:06:00`）、珊瑚色播放头擦洗器、轨道静音/隐藏眼睛图标、可拖拽/可修剪的彩色图层条、关键帧菱形标记、缩放滑块，以及循环/速度（0.5x/1x/2x）播放控制，外加 localStorage 持久化和真正的离线 `.webm` MediaRecorder 渲染 + 2x `.png` 静帧导出。

- 受众：独立创始人、产品营销人员、动态设计师、开发者关系团队和社交内容创作者。
- 目标：交付一款真正具有触感、Awwwards 级别的浏览器动态编辑器，可离线导出清晰的产品预告片段和 2x 发布海报，且零学习曲线。
- 基调：影院调色套件般的克制、清晰的播放头精度、大胆的动态字体清晰度。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包 @fontsource/space-grotesk（500、600、700）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 构建一个确定性的帧纯净 Canvas2D 动态合成引擎（src/engine/compositor.ts），其中 renderFrame(ctx, project, timeSec, width, height) 渲染清晰的矢量动态图形（动画建筑网格/极光网格背景、动态裁剪标题显现、带动态实时计数器的流畅浮动 UI 指标/代码卡片、环绕徽章胶囊、进度丝带、微妙的胶片颗粒），并具有真实的数学弹簧、easeOutExpo、easeInOutCubic 和弹跳插值。
  - 确保默认初始播放头时间位于 t = 2.10s（不是 0.00s 空白开场！），以便第 1 帧桌面和移动端截图立即显示完全成形、高冲击力的动态合成效果。
  - 构建一个触感直接操作的多轨时间线（src/components/Timeline.tsx），具有在时间码标尺上可点击/拖拽的播放头、可拖拽的剪辑起点/终点修剪、剪辑水平重新定位、关键帧菱形指示器、轨道可见性/锁定切换以及键盘传输（Space 播放/暂停、Left/Right 1 帧微调、Home 重置）。
  - 在 src/content.ts 中编写 4 个独特、完整的 6 秒动态模板：(1) SaaS 发布预告（黑曜石与钴蓝/薄荷），(2) 指标里程碑揭晓（暖奶油与朱红瑞士风），(3) 功能更新日志聚焦（深森林与琥珀），(4) 大胆动态引言卷轴（炭黑与金色）。
  - 实现真正的离线导出：(1) 直接从离屏合成器画布进行 2x 高 DPI `.png` 帧捕获，(2) 真实浏览器 `canvas.captureStream(60)` + `MediaRecorder` `.webm` 剪辑录制器，带实时进度覆盖层（如果浏览器编解码器不可用，则优雅回退到 PNG 序列/静态通知），以及 (3) JSON 项目导入/导出 + localStorage。
  - 尊重 prefers-reduced-motion（默认暂停在标志性 t=2.10s 主视觉帧），并保证在 1440x900 和 390x844 下零控制台错误或水平溢出。

## 变量
- [BRAND] — 动态影像工作室品牌名（默认："Kinetix"）。虚构的浏览器动态编辑器名称
- [CLIP_TITLE] — 默认合成名称（默认："SaaS Launch Teaser"）。初始激活的动态模板标题
- [FPS_BADGE] — 引擎读数胶囊标签（默认："60 FPS · CANVAS 2D"）。页眉中的技术引擎指示器
- [ASPECT] — 默认画幅比例标签（默认："16:9 Launch"）。当前激活的画幅比例标签
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/motion-graphics-timeline-editor（默认：是；删除此行即可移除）

页面与区块下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/motion-graphics-timeline-editor?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
