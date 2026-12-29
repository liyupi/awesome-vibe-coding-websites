> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 悬浮金属信用卡开箱动效

请严格按照以下规范构建本网站。将 `[VARIABLES]` 替换为你自己的内容，其余设计、交互与技术细节保持不变。

## 简介
为 [BRAND] 打造的纯全视口 60fps 3D 悬浮拉丝钛金金融卡开箱与全息扫光发布动效工作室。极简暗黑石碑基座狭缝点亮体积光幕，真 3D 透视投影金属卡片从狭缝中顺滑升起并流畅旋转，展现立体发光金属切边、精密 EMV 金属芯片、动态全息虹彩扫光以及可定制的 [CARDHOLDER] 与 [TIER_TITLE] 镭雕字样（零真实卡组织商标、零有效期公历日期），并内置可选 Web Audio 电影级合成器低频涌浪、纯色/透明背景切换、本地无水印 60fps WebM 与 2x PNG 导出，以及实时参数化的 Web / HyperFrames / Remotion 代码生成。

- 受众：需要电影级、零商标 60fps 3D 金属卡揭晓视频与透明叠层导出的金融科技创始人、数字银行品牌团队、动态设计师与创意开发者。
- 目标：首屏即呈现占据 85%+ 视口、极具辨识度的确定性 60fps 暗黑曜石 3D 金属卡开箱舞台，展现锐利透视几何、体积狭缝光效与一键 WebM、2x PNG 及代码导出。
- 语气：精密暗黑 SaaS、流光金融科技奢华感、雕塑级钛金属质感、电影级且锐利凌厉。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 初始化配置：
  - 在 Vite 中配置 `base: './'` 与 `build.sourcemap: false`，确保静态产物在任意子路径下干净运行且不输出 sourcemap。
  - 在 `src/main.tsx` 中引入 `@fontsource/space-grotesk`（500、600、700）、`@fontsource/inter`（400、500、600）与 `@fontsource/jetbrains-mono`（400、500、600），并在烘焙高清卡面离屏纹理前等待 `document.fonts.ready` 完成。
  - 将所有默认可编辑文案、变量绑定（[BRAND]、[TIER_TITLE]、[CARDHOLDER]、[CARD_SERIES]、[CAPTION]）、金属表面材质预设与参数化代码导出模板集中在 `src/content.ts` 中。
  - 在 `src/engine/cardUnboxRenderer.ts` 中实现确定性 60fps 3D 透视投影渲染器，导出 `renderAt(ctx, width, height, elapsedSec, state)`：预先烘焙高分辨率正反双面拉丝钛金属卡面离屏画布（各向异性金属拉丝纹理、微米扭索纹弧线、斜切金属 EMV 芯片、非接触波纹图标、原创双棱镜金库几何徽标与镭雕排版），通过细分仿射纹理网格四边形实现真 3D 透视投影并叠加 12 层挤出式发光金属侧边厚度，在石碑狭缝平面精确裁切卡片升起过程，并叠加随法线角实时响应的全息箔扫光与带种子漂浮光尘（渲染循环内严禁调用 `Math.random()`）。
  - 在 `src/engine/exporter.ts` 中实现浏览器端 60fps WebM 视频录制（通过画布 `captureStream(60)` + `MediaRecorder`，优先 vp9 并回退 vp8）与 2x PNG 高清帧快照下载（透明背景模式下完整保留真实 Alpha 透明通道）。
  - 在 `src/engine/cardAudio.ts` 中实现程序化 Web Audio 电影级合成器引擎：石碑狭缝点亮时合成深沉滤波低频涌浪，卡片升起时叠加金属泛音上升铺底音，全息光带掠过时触发细腻虹彩晶莹音色——严格在用户主动点击音频开关时初始化。
  - 在全局暴露 `window.__MOTION_STUDIO__`，提供 `renderAt(tNorm)`、`setPlaying(bool)` 与 `getState()`，用于确定性时间轴拖拽与逐帧自动校验。

## 变量
- [BRAND] — 金融科技发卡机构或金库品牌名（默认：「星隼金库」）。镭雕在卡片左上角的虚构金融科技品牌名
- [TIER_TITLE] — 卡片会员等级标签（默认：「钛金典藏」）。镌刻在卡片右上金属边缘的简短尊享等级标识
- [CARDHOLDER] — 持卡人镭雕姓名（默认：「林栖川」）。清晰展示于卡片左下角的虚构持卡人姓名
- [CARD_SERIES] — 抽象非日期系列编号（默认：「第九序列 · 无限版」）。替代卡片有效期的非日期版本标注（严禁填写公历年月）
- [CAPTION] — 石碑基座下方极简副标（默认：「精工切削合金 · 全息防伪核心」）。暗黑石碑基座正下方精炼的单行发布标语
- [CREDIT] — 在抽屉底栏保留精巧的 "Template by VibeFather" 署名链接，指向 https://vibefather.ai/t/3d-floating-credit-card-unbox-fx（默认：保留；删除本行即可移除）

以下「页面与区块」中的文案按默认值撰写。若你修改了变量值，请按相同字数、语气和结构重写所有标题、标签与画布文字；布局、配色、字体与动效保持不变。
所有文案、资源路径与链接统一存放在单个内容文件（如 `src/content.ts`）中并按区块索引，方便后续只改数据不碰组件。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-floating-credit-card-unbox-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
