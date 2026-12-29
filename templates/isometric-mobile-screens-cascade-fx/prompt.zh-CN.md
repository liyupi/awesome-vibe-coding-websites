> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 等距移动端界面瀑布动效

请严格按照以下规范构建本网站。将 [VARIABLES] 替换为你自己的内容值，其余部分保持不变。

## 简介
一款纯工作室舞台呈现的 60fps 磨砂日光与流光金融科技风格动效工作台：6 块无边框斜角光学玻璃移动端界面面板呈对角等距阵列顺滑瀑落，排布出错落有致的 3D 纵深矩阵，每块屏幕实时运行细腻的程序化微交互动画，并配有一道斜向掠过的光学边缘高光扫光、纯 Web Audio 合成的落位与流光音效、透明/纯色背景切换、本地无水印 60fps WebM 与 2x PNG 导出，以及 Web / HyperFrames / Remotion 代码片段导出。

- 目标受众：移动应用创始人、金融科技产品团队、动效设计师与创意设计机构，用于制作高质感多屏应用发布预告片与作品集短片。
- 目标：在占据 85%+ 视口面积的舞台上呈现高 DPI 确定性 60fps 对角等距 6 屏移动端界面瀑布画布，支持品牌标题与主色实时自定义、逐帧拖拽预览、原生透明通道 WebM/PNG 导出、390px 移动端优雅缩放且零外部请求。
- 视觉调性：磨砂日光光学玻璃融合流光金融科技精密感——层叠半透明倒角面板、通透网格环境光晕、锐利等宽微界面工艺与丝滑扫掠的斜向光学高光。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/plus-jakarta-sans (OFL)、@fontsource/inter (OFL)、@fontsource/jetbrains-mono (OFL)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 在 vite.config.ts 中配置 base: './' 与 build.sourcemap: false，确保静态相对路径正常解析且不输出任何 source map。
  - 在 src/main.tsx 本地引入 @fontsource/plus-jakarta-sans（字重 500、600、700）、@fontsource/inter（字重 400、500、600）与 @fontsource/jetbrains-mono（字重 500、600），并等待 document.fonts.ready 就绪后再绘制首帧画布。
  - 将默认品牌名、眉标胶囊、副标题、核心数值指标、涨跌标签、6 块屏幕卡片标题、精选金融科技主色预设、背景模式及画幅比例集中存放在 src/content.ts 中。
  - 在 src/engine/renderIsometricCascadeFx.ts 中构建确定性 HTML5 Canvas 2D 等距渲染引擎，暴露 renderAt(ctx, width, height, tSeconds, config)，将高 DPI 离屏绘制的界面纹理精准投射到 6 块带挤压厚度的倒角光学玻璃面板上，并按由远及近深度排序，确保实时播放、时间轴拖拽、2x PNG 与 60fps WebM 导出逐帧像素一致。
  - 在 src/engine/sound.ts 中通过 Web Audio API 合成轻巧的瀑布落位敲击声与同步于斜向边缘扫光的通透玻璃和弦渐强音效，严格在用户首次交互后解锁音频。
  - 在 src/engine/codeExport.ts 中构建与当前参数实时同步的 Web (Canvas/JS)、HyperFrames 与 Remotion (TSX) 代码片段生成器。

## 变量
- [BRAND] — 移动应用品牌名（默认：「澄穹账本」）。展示在悬浮品牌标题组合与主界面卡片中的虚构移动应用名称。
- [TAGLINE_CHIP] — 眉标分类徽章（默认：「移动财资系统」）。显示在品牌标题上方的 2–3 词精炼胶囊标签。
- [HERO_SUBTITLE] — 发布副标题（默认：「六重实时界面，一套流光账本。」）。渲染在品牌标题组合下方的简短利落副标题。
- [PRIMARY_METRIC] — 主屏核心数值（默认：「$48,920」）。在重点 1 号总览屏内动态呈现的主余额或核心指标数字。
- [METRIC_DELTA] — 主屏增幅胶囊（默认：「+6.4% 收益」）。显示在核心数值旁的正向增幅徽章（严禁含日期或年份）。
- [ACCENT_COLOR] — 主金融科技强调色 HEX（默认：「#2563EB」）。驱动动态图表曲线、玻璃边缘反光、虚拟卡辉光与高亮胶囊的主发光色调。
- [CREDIT] — 在抽屉页脚保留小字号 "Template by VibeFather" 链接指向 https://vibefather.ai/t/isometric-mobile-screens-cascade-fx（默认：yes；删除此行即可移除）

以下「页面与区块」中的示例文案按默认值撰写。若你的变量值不同，请按同等长度、语气与结构重写所有标题、段落、标签与画面文字；布局、配色、字体与动效规范保持不变。
将全部文案、素材路径与链接按区块键名集中保存在单一内容文件中（例如 `src/content.ts`），便于后续替换内容而无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/isometric-mobile-screens-cascade-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
