> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 迷你地图落针缩放标注动效

请严格按照以下规范构建本网站。将 `[VARIABLES]` 替换为你自己的内容，其余设计、交互与技术细节保持不变。

## 简介
为 [BRAND] 打造的纯全视口 60fps 杂志编辑风矢量城市地图推进与弹性绯红落针标注动效工作室。镜头在程序化几何街区、公园绿地与滨水运河上顺滑推进锁定目标广场，弹性绯红定位针重落弹跳并激起同心扩散雷达涟漪，紧接着磨砂玻璃场所卡片凌空绽放，展示程序化建筑矢量缩略图、[BRAND] 主标题、[PLACE_SUBTITLE]、[DISTRICT_TAG] 与星级 [RATING]。内置明亮日光与午夜图集双地图主题、透明画中画迷你地图叠层模式、Web Audio 合成落针音效、本地无水印 60fps WebM 与 2x PNG 导出，以及实时参数化的 Web / HyperFrames / Remotion 代码生成。

- 受众：需要零商标 60fps 地图落针标注与透明视频叠层导出的旅行 Vlog 创作者、房产视觉剪辑师、酒店文旅营销团队、建筑影像导演与动效开发者。
- 目标：首屏即呈现占据 85%+ 视口、通透雅致的杂志级 60fps 矢量城市地图推进与落针序列，带来清脆弹性触感与一键 WebM、2x PNG 及代码导出，全程零外部请求。
- 语气：编辑风日光制图学、磨砂日光静谧感、建筑极简、温润触感且利落清晰。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/instrument-serif (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 初始化配置：
  - 在 Vite 中配置 `base: './'` 与 `build.sourcemap: false`，确保静态产物在任意子路径下干净运行且不输出 sourcemap。
  - 在 `src/main.tsx` 中引入 `@fontsource/instrument-serif`（400、400-italic）、`@fontsource/plus-jakarta-sans`（400、500、600、700）与 `@fontsource/jetbrains-mono`（400、500），并在绘制 Canvas 2D 地图街名与标注卡片字体前等待 `document.fonts.ready` 就绪。
  - 将所有默认可编辑文案、变量绑定（[BRAND]、[PLACE_SUBTITLE]、[DISTRICT_TAG]、[RATING]、[COORDINATES]）、程序化城区几何数据（建筑街块、运河水系、公园多边形、主干道路与虚构街道名）、配色预设、场所微缩插画类型与参数化代码导出模板集中在 `src/content.ts` 中。
  - 在 `src/engine/mapPinRenderer.ts` 中实现确定性 60fps Canvas 2D 制图渲染器，导出 `renderAt(ctx, width, height, elapsedSec, state)`：绘制带微弱建筑偏移阴影的多层几何街区、平滑镜头缩放/平移/旋转插值、渐进虚线抵达路径、带挤压拉伸物理的弹性水滴落针与同心扩散雷达波纹，以及内嵌 100% 程序化建筑缩略插画（Sunlit Cafe Arch、Harbour Gallery、Botanical Pavilion、Alpine Loft）的磨砂玻璃场所卡片——零外部地图瓦片、零外部实拍图、渲染循环内严禁调用 `Math.random()`。
  - 在 `src/engine/exporter.ts` 中实现浏览器端 60fps WebM 视频录制（通过画布 `captureStream(60)` + `MediaRecorder`，优先 vp9 并回退 vp8 编码）与 2x PNG 高清帧快照下载（透明背景模式下完整保留悬浮圆角迷你地图叠层卡周围的真实 Alpha 通道）。
  - 在 `src/engine/mapAudio.ts` 中实现程序化 Web Audio 拟音合成器：镜头推近时合成轻柔滤波气流扫掠声，绯红定位针触地瞬间触发清脆阻尼弹落噗响，雷达涟漪扩散时伴随柔和共鸣回波音，磨砂场所卡片绽放时奏响清透玻璃微铃——严格在用户主动点击音频开关时初始化。
  - 在全局暴露 `window.__MOTION_STUDIO__`，提供 `renderAt(tNorm)`、`setPlaying(bool)` 与 `getState()`，用于确定性时间轴拖拽与逐帧自动校验。

## 变量
- [BRAND] — 精选场所或地标名称（默认：「晴光烘焙咖啡馆」）。展示于磨砂标注卡片主标题的虚构场所、咖啡馆、酒店或建筑地标名称
- [PLACE_SUBTITLE] — 单行场所副标题（默认：「庭院手冲咖啡与手工可颂屋」）。紧跟场所名称下方的精炼建筑或街区描述
- [DISTRICT_TAG] — 街区与步行距离眉题（默认：「运河艺文区 · 步行 0.4 公里」）。简短精炼的区域与距离微标（严禁包含公历日期或年份）
- [RATING] — 场所编辑评分数值（默认：「4.9」）。呈现于暖琥珀星标胶囊内的清晰评分数字
- [COORDINATES] — 风格化地图经纬度读数（默认：「43.296° N · 5.369° E」）。以细腻等宽字体展示的虚构或通用坐标遥测信息
- [CREDIT] — 在抽屉底栏保留精巧的 "Template by VibeFather" 署名链接，指向 https://vibefather.ai/t/mini-map-pin-drop-zoom-fx（默认：保留；删除本行即可移除）

以下「页面与区块」中的文案按默认值撰写。若你修改了变量值，请按相同字数、语气和结构重写所有标题、标签与画布文字；布局、配色、字体与动效保持不变。
所有文案、资源路径与链接统一存放在单个内容文件（如 `src/content.ts`）中并按区块索引，方便后续只改数据不碰组件。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/mini-map-pin-drop-zoom-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
