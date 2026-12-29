> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 移动应用发布展示动效工作台

请严格按照下方规范构建该页面。用你自己的业务内容替换所有 [VARIABLES] 变量，其余视觉、布局与动效细节保持不变。

## 简介
这是一个面向 [BRAND] 的纯净舞台 60fps 3D 多设备移动应用发布宣传动效工作台，在深邃曜石黑（#06080E）画布上占据 85%+ 视口并配以冰青与电紫边缘辉光。三块无边框几何曜石玻璃板（严格不含任何真实商业手机硬件轮廓）在确定性 3D 透视空间中丝滑公转与倾转，实时映射三块动态程序化应用界面屏幕，伴随斜向玻璃镜面扫光、悬浮特性标注胶囊（[CALLOUT_ONE]、[CALLOUT_TWO]、[CALLOUT_THREE]）以及简洁的 [BRAND] 与 [TAGLINE] 顶栏锁定排布。工作台内置播放/暂停与时间轴逐帧拖拽、可选程序化 Web Audio 合成器爬升音效、实心曜石与透明 Alpha 双背景模式、实时参数定制、浏览器本地 60fps WebM 与 2x PNG 真实导出，以及同步生成的 Web Canvas / HyperFrames / Remotion 代码抽屉，所有控件全部收纳于右下角带有 `data-vf-stage-chrome` 属性的紧凑悬浮胶囊内。

- 目标受众：需要在浏览器中直接制作锐利 3D 应用发布展示短片的移动产品创始人、发布视频创作者、SaaS 营销团队与动效工程师。
- 目标：交付一款零遮挡、博物馆级的 60fps 3D 多屏移动应用宣传动效工作台，具备确定性逐帧渲染、真实镜面边缘光、透明通道 WebM/PNG 导出以及同步 Web / HyperFrames / Remotion 代码。
- 语气与气质：曜石工作室精度、冰青紫光学轮廓辉光、从容优雅的 3D 空间姿态与锐利清晰的可读性。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource-variable/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API 请求。
- 项目配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build: { sourcemap: false }`，确保静态构建产物在任意相对路径下稳定运行且不生成 Source Map。
  - 在 `src/main.tsx` 中直接引入 `@fontsource-variable/plus-jakarta-sans` 与 `@fontsource/jetbrains-mono`；在 Tailwind 中映射 `sans` 与 `mono` 字体栈，并确保 Canvas 文本在 `document.fonts.ready` 后使用 `Plus Jakarta Sans` 与 `JetBrains Mono` 渲染。
  - 将 [BRAND]、[TAGLINE]、[CALLOUT_ONE]、[CALLOUT_TWO]、[CALLOUT_THREE]、[ACCENT_HEX]、三套行业预设（微光金融科技、空间健康监测、AI 协同工作台）、轮廓光色板及同步 Web Canvas / HyperFrames / Remotion 代码生成器集中存放在 `src/content.ts` 中。
  - 在 `src/engine/showcase3d.ts` 中构建确定性 3D 透视 HTML5 Canvas 2D 渲染引擎，配合 `src/engine/appScreens.ts` 的高分屏离屏程序化应用界面渲染器，暴露纯函数 `renderShowcaseFrame(ctx, width, height, dpr, timeSec, config)`，确保 60fps 实时播放、时间轴拖拽、2x PNG 导出与 60fps WebM 录制输出逐帧完全一致，且完整支持实心曜石与透明 Alpha 背景。
  - 在 `src/lib/audio.ts` 中实现程序化 Web Audio 合成引擎（默认静音，仅在用户点击音效开关时解锁 `AudioContext`），随公转高潮合成柔和温暖的低通和声爬升音与标注浮现时的轻盈玻璃微光音，零外部音频文件。
  - 挂载 `window.__vfRenderAt = (t: number) => void` 支持确定性帧检视；遵循 `prefers-reduced-motion`，在减弱动态偏好下自动暂停于 4.20s 黄金定格帧，同时保持时间轴拖拽、参数编辑与导出完全可用。
  - 将文档 `<title>` 设为 `[BRAND] — 3D 移动应用发布展示动效工作台`，并在 `index.html` 中内置几何曜石冰青棱镜内联 SVG 图标。

## 变量
- [BRAND] — 展示的移动应用品牌名（默认：「瞬流」）。呈现在画布顶部标题锁定区、中央设备界面顶栏及导出代码片段中的虚构移动应用名称。
- [TAGLINE] — 应用发布标语（默认：「掌中零延迟多币种资产引擎」）。清晰展示于 [BRAND] 下方的精炼发布定位短句。
- [CALLOUT_ONE] — 第一枚悬浮特性胶囊文案（默认：「实时账本同步」）。悬浮于左侧 3D 公转玻璃板旁的简短特性标注。
- [CALLOUT_TWO] — 第二枚悬浮特性胶囊文案（默认：「生物识别金库锁」）。悬浮于中央主 3D 玻璃板附近的简短特性标注。
- [CALLOUT_THREE] — 第三枚悬浮特性胶囊文案（默认：「动态收益遥测」）。悬浮于右侧 3D 公转玻璃板旁的简短特性标注。
- [ACCENT_HEX] — 主轮廓光强调色 HEX 值（默认：`#38BDF8`）。与电光紫搭配，驱动 3D 玻璃板边缘辉光、屏幕曲线图表与悬浮标注点缀的光学主色。
- [CREDIT] — 在页脚/控件抽屉底部保留一行小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/3d-mobile-app-promo-showcase-fx（默认：保留；删除本行即可移除）

下方「页面与区块」中的示例文案均基于默认值编写。当你替换变量值时，请按相同长度、语气与结构同步重写每一条标题、段落、标签与图示说明，同时保持布局、配色、字体与动效不变。
请将全部文案、素材路径与链接集中存放在单一内容文件（如 `src/content.ts`）中并按区块索引，方便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-mobile-app-promo-showcase-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
