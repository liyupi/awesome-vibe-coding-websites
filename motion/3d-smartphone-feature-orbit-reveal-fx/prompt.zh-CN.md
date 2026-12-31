> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 智能手机卖点环绕揭示动效

严格按照下方规范构建该网站。将其中的 `[VARIABLES]` 替换为你自己的内容，其余设计、交互与动效保持不变。

## 简介
面向 [BRAND] 打造的零冗余边框纯影棚舞台 60fps 确定性 3D 产品环绕揭示动效，主角为 [PRODUCT_NAME]（动态主标题「[CAPTION_TITLE]」、副标题「[TAGLINE]」、光学高亮色 [ACCENT_COLOR]），对外暴露 `renderAt(ctx, width, height, tSeconds, config)` 与 `window.__VF_RENDER_AT__(t)`。一部无品牌极简建筑风 3D 钛金属玻璃智能手机机身在富有戏剧感的影棚轮廓光与扫光弧线中顺滑旋转，同时三张按景深排序的磨砂玻璃特性卖点卡片沿着精密细线引线以视差层次柔和分离展开。默认直接定格并起播于高光峰值首帧（`t = 1.80s`），排版清晰锐利、特性指标数值在全时间轴保持一致、零黑屏或空白过渡帧。支持 16:9 横屏与 9:16 竖屏短视频比例切换、黑曜石深黑 / 石墨灰 / 透明 Alpha 背景模式、全部文案与特性参数实时编辑、本地无水印 60fps `MediaRecorder` WebM 与 2x PNG 导出，以及折叠在右下角 `data-vf-stage-chrome` 悬浮控制胶囊抽屉内的 Web / HyperFrames / Remotion 代码导出。

- 目标受众：需要制作 16:9 发布会主片或 9:16 社交媒体竖屏短片的产品营销人员、动效设计师、创业者、应用创作者与创意工程师。
- 核心目标：交付一套稳定可靠的 60fps 确定性 Canvas 2D 透视 3D 硬件环绕揭示动效工作台，打开即呈现光感饱满、构图完整的高光峰值画面（零空白帧、任意时刻 `t` 下 KPI 数值恒定一致），在 1440x900 桌面端与 390x844 移动端下无缝适配 16:9 与 9:16 且零重叠、零裁切，支持本地导出清晰 60fps WebM 与 2x PNG，且零外部网络请求。
- 整体气质：电影级工业设计发布会视觉——深邃影棚黑曜石对比度、拉丝香槟钛金属精密质感、折射感磨砂玻璃视差景深、冷冽冰川青光学高光与克制的瑞士技术排版。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource-variable/space-grotesk (OFL-1.1)、@fontsource-variable/inter (OFL-1.1)、@fontsource-variable/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build: { sourcemap: false, target: 'es2020' }`。
  - 在 `src/main.tsx` 中导入 `@fontsource-variable/space-grotesk`、`@fontsource-variable/inter` 与 `@fontsource-variable/jetbrains-mono`，并等待 `document.fonts.ready` 后再执行首帧高 DPI Canvas 绘制。
  - 将全部可编辑默认变量（[BRAND]、[PRODUCT_NAME]、[CAPTION_TITLE]、[TAGLINE]、[ACCENT_COLOR]）、三组数值恒定的特性卖点配置（`120 Hz` 流体光学屏 / 极窄微发光全面屏、`0.4 ms` 神经计算核 / 零延迟空间算力、`48 hr` 固态电池仓 / 陶瓷均热架构）、4 套电影级配色预设（冰川钛金 #38BDF8 / #E8C99B、钴蓝棱镜 #60A5FA / #A78BFA、曜金琥珀 #F59E0B / #FDE68A、翠影光学 #34D399 / #6EE7B7）、背景模式（`'dark'`、`'graphite'`、`'transparent'`）与画幅比例（`'16:9'`、`'9:16'`）集中定义在 `src/content.ts`。
  - 在 `src/engine/renderPhoneOrbitFx.ts` 中构建纯确定性 HTML5 Canvas 2D 透视 3D 动效引擎，导出 `renderAt(ctx, width, height, tSeconds, config)`，严禁调用 `Math.random()`，不依赖 WebGL，并在挂载时注册 `window.__VF_RENDER_AT__ = (t: number) => void`。
  - 使用 Canvas 2D 真 3D 透视投影数学绘制无品牌建筑风圆角矩形钛金属玻璃机身：多层挤出倒角拉丝钛金属边框配动态方向轮廓扫光、内嵌哑光黑曜石玻璃屏幕与居单微点光学传感器（严禁任何可辨识的商用多摄模组或宽胶囊挖孔）、屏幕内展示动态发光谐波波形与空间轨道环 UI 及 [PRODUCT_NAME] 徽标、斜向扫过屏幕的镜面玻璃高光光带、柔和地面影棚反光光晕，以及三张按深度排序的磨砂玻璃卖点卡片配精密细线引线与发光锚点。
  - 在 `renderAt()` 中同时为 16:9 横屏与 9:16 竖屏计算响应式布局坐标，并通过 `ctx.measureText` 动态缩放排版，确保动态主标题组、旋转 3D 机身与三张悬浮玻璃卖点卡片在 1440x900 桌面端与 390x844 移动端均清晰锐利、间距充裕、零重叠零裁切（底部预留 `>= 76px` 避让右下角悬浮控制胶囊）。
  - 在 `src/engine/codeExport.ts` 中实现参数实时同步的代码生成器，输出 `Web`（独立 Canvas/HTML，仅用本地/系统字体，零 CDN 链接）、`HyperFrames`（6.0s 确定性循环）与 `Remotion`（60fps TSX 合成组件）代码。

## 变量
- [BRAND] — 虚构硬件工作室名称（默认：「以太实验室」）。显示在动态主标题上方的大写宽字距眉标品牌名。
- [PRODUCT_NAME] — 虚构智能手机型号名（默认：「曜环 ONE」）。柔和呈现在发光机身屏幕 UI 内的无品牌机型名称。
- [CAPTION_TITLE] — 动态主标题文案（默认：「钛金精雕之境」）。居中呈现于影棚舞台上方的 2-4 词高张力展示标题。
- [TAGLINE] — 发布会辅助副标题（默认：「精密光学玻璃架构」）。位于动态主标题下方的克制副标题（严禁出现公历年份）。
- [ACCENT_COLOR] — 主光学高光色 HEX（默认：「#38BDF8」）。驱动屏幕极光波纹、引线锚点微光与玻璃卡片边框高光的发光主色。
- [CREDIT] — 在抽屉页脚保留小号 "Template by VibeFather" 署名链接，指向 https://vibefather.ai/t/3d-smartphone-feature-orbit-reveal-fx（默认开启；删除此行即可移除）。

下方「页面与区块」中的示例文案按默认值编写。若你替换了变量值，请同步重写所有标题、说明、标签与界面文字——保持相同的篇幅、语气与信息结构，而布局、配色、字体与动效规范保持不变。
将全部文案、素材路径与链接集中放在单一内容文件（例如 `src/content.ts`）中并按区块索引，方便后续直接替换内容而无需修改组件逻辑。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/motion/3d-smartphone-feature-orbit-reveal-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
