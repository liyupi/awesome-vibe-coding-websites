> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 像素画精灵动画工作室

严格按照以下说明构建此网站。请将 [VARIABLES] 替换为你自己的值，其余内容保持不变。

## 简介
为 [BRAND] 打造一座深炭黑触感像素画与精灵图动画工作室（默认打开「[SPRITE_NAME]」，画布尺寸「[CANVAS_DIM]」，色板「[PALETTE_NAME]」）。整体呈现出备受独立游戏开发者喜爱的复古现代工作室质感（温润深浓缩咖啡板岩界面、锐利像素级最近邻渲染、琥珀金激活工具高亮、薄荷绿洋葱皮指示），整合五大工作区：（1）顶部工作室栏（品牌标识、4 套预载动画精灵切换器、16×16 / 32×32 / 48×48 画布尺寸、水平/垂直镜像对称开关、像素网格开关、洋葱皮开关、撤销/重做与导出弹窗）；（2）左侧触感工具与复古色板栏（10 款带快捷键提示的真实像素绘图工具 + 1–3px 笔刷粗细 + 前景/背景色块 + 5 套精选 16 色复古调色板 + 自定义十六进制取色器）；（3）中央主导可缩放最近邻像素画布，以利落透明棋盘格衬底呈现当前帧，支持可选像素网格、对称轴参考线及半透明着色前后帧洋葱皮叠加；（4）右侧实时动画预览与多图层堆栈（上方：支持深色/浅色/平铺背景、1x/2x/4x 缩放、1–24 FPS 帧率滑块与播放/暂停的实时精灵动画预览窗；下方：支持新增/删除/排序/合并/可见性/不透明度的多图层面板）；（5）底部停靠多帧动画时间轴（可点击帧缩略图、新增/复制/删除/重排帧及总帧数徽章），外加真正的离线导出（横向精灵表 `.png`、8x/16x 最近邻放大 `.png`、可复制的 CSS `@keyframes` 精灵动画代码与 JSON 图集）。

- 受众：独立游戏开发者、像素画师、复古游戏爱好者、网页动效创作者及 Game Jam 参赛团队。
- 目标：交付一款真正有趣、极致锐利的浏览器端像素画与精灵动画工作站，首帧即用并可离线导出生产级游戏素材。
- 调性：触感丰沛的独立游戏匠心、锐利无瑕的像素精度、温润复古现代清晰度。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 中输出静态文件。无后端、无服务端代码、无外部 API。
- 配置与架构：
  - 在 vite.config.ts 中设置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包 @fontsource/space-grotesk (500, 600, 700)、@fontsource/inter (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500)。
  - 在 src/engine/pixelEngine.ts 中构建高速纯 TypeScript 像素帧缓冲引擎，支持逐帧 Uint32/hex RGBA 图层网格、Bresenham 直线/矩形/椭圆光栅化、基于栈的油漆桶泛洪填充、2x2 Bayer 抖动笔刷、色阶提亮/压暗工具、水平/垂直镜像对称绘制、带不透明度的图层合成，以及 50 步撤销/重做与 localStorage 持久化。
  - 在 src/content.ts 中手工精制 4 套真正迷人、细节丰满、辨识度极高的多帧 32×32 动画精灵（采用紧凑调色板索引字符串网格，确保宛如真实独立游戏像素美术——绝非杂乱色块！）：（1）赛博疾行者（6 帧活力霓虹护目镜奔跑循环，含围巾与投影图层——首次加载默认！）、（2）暖意篝火（4 帧跃动火苗与火星循环，含原木与辉光图层）、（3）复古机甲行者（6 帧装甲机甲步行循环）、（4）秘法药水瓶（4 帧气泡翻涌水晶瓶）。
  - 在所有画布（编辑主画布、实时预览盒、时间轴帧缩略图及导出的 8x/16x PNG 与精灵表）上强制执行 `image-rendering: pixelated` 与 `ctx.imageSmoothingEnabled = false`，确保任何缩放倍率下像素边缘皆锐如刀锋。
  - 在简洁的「导出工作室」弹窗中实现真正的离线导出：（1）1x/4x/8x 横向精灵表 `.png` 下载（宽 = N * W，高 = H），（2）当前帧锐利 8x/16x `.png` 导出，（3）附带实时迷你 CSS 预览的可复制 CSS `@keyframes` 精灵动画代码片段，以及（4）JSON 精灵图集元数据。
  - 遵循 prefers-reduced-motion（允许清晰切换播放/暂停），并确保在 1440x900 与 390x844 下零控制台报错与零横向溢出。

## 变量
- [BRAND] — 像素工作室品牌名（默认值：「像素锻坊」）。虚构的像素画工具名称
- [SPRITE_NAME] — 默认精灵项目名（默认值：「赛博疾行者 (6帧)」）。初始动画精灵预设标题
- [CANVAS_DIM] — 默认像素网格尺寸（默认值：「32×32 px」）。当前激活画布分辨率徽章
- [PALETTE_NAME] — 默认复古色板名（默认值：「霓虹街机 16 色」）。初始激活的 16 色色板套装
- [CREDIT] — 在页脚保留指向 https://vibefather.ai/t/pixel-art-sprite-animation-studio 的小号「Template by VibeFather」署名链接（默认：yes；删除此行即可移除）

「页面与区块」下的文案按默认值编写。如果你的变量值不同，请相应重写每处标题、段落、标签与画面文案——保持相同的长度、调性与结构。布局、配色、字体与动效保持原样。
将所有文案、图像路径与链接集中保存在单一内容文件中（例如 `src/content.ts`），按区块键名组织，方便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/pixel-art-sprite-animation-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
