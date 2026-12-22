> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 动态图形时间轴编辑器

严格按照以下说明构建此网站。请将 [VARIABLES] 替换为你自己的值，其余内容保持不变。

## 简介
为 [BRAND] 打造一款暗房级精密浏览器动态图形合成器与关键帧时间轴编辑器（默认合成「[CLIP_TITLE]」，「[FPS_BADGE]」，「[ASPECT]」）。整体以哑光黑曜炭灰、极细板岩边框面板、电光珊瑚红播放头/关键帧菱形标记及信号薄荷绿播控高亮为视觉特征，涵盖四大核心模块：（1）顶部合成工具栏（品牌标识、4 套预设动态模板切换器、16:9 / 9:16 / 1:1 画幅比例切换、撤销/重做、导出 2x PNG 静帧与导出 WebM 短片）；（2）中央 60fps HTML5 Canvas 2D 主舞台，配有锐利安全框参考线，默认暂停定格在最具表现力的标志性时间点（6.00 秒中的 t = 2.10s），令首帧视觉饱满而富有张力——点击播放或按 Space 空格键即可流畅播放完整 6 秒多层合成动画；（3）右侧图层与动效检查器（支持编辑选中片段的标题文案、副文案、指标数值、X/Y 位置、缩放、旋转、不透明度、配色主题、入场/出场动效风格——弹簧滑入 / 动感遮罩 / 弹跳缩放 / 模糊浮现——以及缓动曲线可视化图表）；（4）底部通栏专业多轨关键帧时间轴，内置可拖拽刷帧的 SMPTE 时间码标尺（`00:00:00`–`00:06:00`）、珊瑚红播放头游标、轨道静音/隐藏眼睛开关、可拖动与修剪边界的彩色图层片段条、关键帧菱形标记、缩放滑块、循环与倍速（0.5x/1x/2x）播控，外加 localStorage 本地持久化及真正的离线 `.webm` MediaRecorder 录制与 2x `.png` 静帧导出。

- 受众：独立开发者、产品营销人员、动态图形设计师、开发者关系团队及社交媒体内容创作者。
- 目标：交付一款手感极佳、Awwwards 级别的浏览器端动效编辑器，零学习门槛即可离线导出锐利的产品预热短片与 2x 发布海报。
- 调性：电影调色间般的克制秩序、精准播放头触感、醒目利落的动态字体清晰度。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 中输出静态文件。无后端、无服务端代码、无外部 API。
- 配置与架构：
  - 在 vite.config.ts 中设置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包 @fontsource/space-grotesk (500, 600, 700)、@fontsource/inter (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500)。
  - 在 src/engine/compositor.ts 中构建确定性纯函数帧渲染 Canvas2D 动效合成引擎，通过 renderFrame(ctx, project, timeSec, width, height) 绘制锐利矢量动态图形（动态建筑网格/极光渐变背景、遮罩裁剪动态标题揭示、带实时计数动画的悬浮 UI 指标/代码卡片、环绕徽章胶囊、进度饰带与细腻胶片颗粒），并采用真实数学弹簧、easeOutExpo、easeInOutCubic 与弹跳插值算法。
  - 确保默认初始播放头定格于 t = 2.10s（而非 0.00s 空白入场帧！），令桌面端与移动端首帧截图即刻呈现饱满成型的高冲击力动态画面。
  - 在 src/components/Timeline.tsx 中打造具备直接操纵手感的多轨时间轴，支持时间码标尺点击/拖动刷帧、片段起止边缘拖拽修剪、片段横向平移、关键帧菱形指示点、轨道显示/锁定开关及键盘播控快捷键（Space 播放/暂停、Left/Right 单帧微调、Home 归零）。
  - 在 src/content.ts 中编写 4 套风格迥异且完整的 6 秒动态模板：（1）SaaS 发布预热片（曜石黑 & 钴蓝/薄荷绿）、（2）核心里程碑数据揭晓（温润奶油白 & 瑞士朱红）、（3）功能更新亮点聚焦（深森绿 & 琥珀金）、（4）强力动态金句短片（炭黑 & 鎏金）。
  - 实现真正的离线导出：（1）直接从离屏合成画布截取 2x 高 DPI `.png` 静帧，（2）基于浏览器原生 `canvas.captureStream(60)` + `MediaRecorder` 的 `.webm` 短片录制器并附带实时录制进度浮层（若浏览器编解码器不可用则优雅回退至 PNG 序列/静帧提示），以及（3）JSON 工程导入/导出与 localStorage 持久化。
  - 遵循 prefers-reduced-motion（默认暂停在 t=2.10s 标志性主视觉帧），并保证在 1440x900 与 390x844 下零控制台报错与零横向溢出。

## 变量
- [BRAND] — 动效工作室品牌名（默认值：「帧跃工坊」）。虚构的浏览器动态图形编辑器名称
- [CLIP_TITLE] — 默认合成名称（默认值：「SaaS 发布预热片」）。初始激活的动态模板标题
- [FPS_BADGE] — 引擎状态胶囊（默认值：「60 FPS · CANVAS 2D」）。顶栏技术引擎指示标签
- [ASPECT] — 默认画幅标签（默认值：「16:9 横屏发布」）。当前激活的画幅比例标签
- [CREDIT] — 在页脚保留指向 https://vibefather.ai/t/motion-graphics-timeline-editor 的小号「Template by VibeFather」署名链接（默认：yes；删除此行即可移除）

「页面与区块」下的文案按默认值编写。如果你的变量值不同，请相应重写每处标题、段落、标签与画面文案——保持相同的长度、调性与结构。布局、配色、字体与动效保持原样。
将所有文案、图像路径与链接集中保存在单一内容文件中（例如 `src/content.ts`），按区块键名组织，方便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/motion-graphics-timeline-editor?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
