> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 复古机械 OKLCH 调色器组件

请严格按照下方规范构建此独立 UI 组件页面。将其中的 [VARIABLES] 替换为你自己的内容；其余架构、视觉与动效细节保持完全一致。

## 简介
面向 [BRAND] 的纯净摄影棚舞台（Pure Studio Stage）独立 UI 组件，居中呈现于通体一致的暖调档案亚麻纯色画布（#F4EFE6）之上，不带任何常驻导航栏、顶栏、营销宣传文案、侧边栏或页脚。组件呈现一台触感温润的复古印坊风格 OKLCH 调色仪器卡片，首屏即激活于 [DEFAULT_SWATCH_NAME]（L=[DEFAULT_L]、C=[DEFAULT_C]、H=[DEFAULT_H]deg）。卡片集成了实时 2D OKLCH 明度×彩度色度画布（附蚀刻虚线 sRGB 色域边界轮廓与精密十字准星）、三根带刻度机械卡槽的模拟明度/彩度/色相滑块与实时色彩轨道、带实时 WCAG 2.1 AA/AAA 对比度读数胶囊的油墨色样顶栏、支持在邻近色（Analogous）/ 三分色（Triad）/ 互补色（Complementary）间丝滑切换的感知 OKLCH 配色色带，以及一键复制 HEX / OKLCH / Tailwind 令牌条与基于用户手势触发的复古机械棘轮轻响。静音开关、Controls 控制浮层与可一键复制的 shadcn/Tailwind + React TypeScript 代码抽屉统一收纳于右下角带有 data-vf-stage-chrome 属性的悬浮胶囊条中。

- 目标受众：需要温润手感与精准感知色彩数学的 OKLCH 调色器组件的设计工程师、UI/UX 设计师、前端开发者与设计系统维护者。
- 核心目标：在温润档案亚麻摄影棚舞台上以真实可复用的 UI 比例聚焦展示一款博物馆级复古模拟 OKLCH 调色工作室卡片，融合复古印坊工艺与严谨的 OKLCH 色域映射、实时 WCAG 对比度读数、感知和谐色带与一键令牌复制。
- 视觉调性：复古印坊暖意、档案亚麻纸感、精密机械刻度与清晰克制的字体排版。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：react (MIT), react-dom (MIT), lucide-react (ISC), tailwindcss (MIT), @tailwindcss/vite (MIT), @fontsource/fraunces (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。零后端、零服务端代码、零外部 API 请求。
- 配置要点：
  - 在 vite.config.ts 中配置 base: './'、plugins: [react(), tailwindcss()] 以及 build: { sourcemap: false, minify: 'esbuild' }。
  - 在 src/main.tsx 中本地自托管引入 @fontsource/fraunces (500, 600, 700)、@fontsource/inter (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500, 600)，严禁任何外部 CDN 链接。
  - 按清晰模块化结构组织源码：src/content.ts、src/lib/oklchMath.ts、src/lib/wcag.ts、src/lib/tactileAudio.ts、src/lib/codeExport.ts、src/hooks/useReducedMotion.ts、src/components/ChromaticCanvas2D.tsx、src/components/AnalogGraduatedSlider.tsx、src/components/HarmonyStrip.tsx、src/components/TokenCopyBar.tsx、src/components/RetroOklchPicker.tsx、src/components/StageCornerChrome.tsx、src/components/ControlsPopover.tsx、src/components/CodeDrawer.tsx、src/App.tsx、src/main.tsx 与 src/index.css。
  - 将右下角外层悬浮舞台控件容器（包含声音静音切换、Controls 触发器与浮层、Code 抽屉触发器与滑出抽屉）严格固定在 fixed bottom-4 right-4（距边缘 16px），并务必在该外层固定包装元素上添加精确的 HTML 属性 data-vf-stage-chrome，确保卡片缩略图与悬停预览视频自动隐藏角落控件，同时实时演示页保持 100% 可交互。
  - 在 src/lib/oklchMath.ts 中零外部色彩依赖实现精准的 Björn Ottosson OKLCH -> Oklab -> linear sRGB -> gamma sRGB 数学转换：包含 sRGB 色域内判定（isInSrgb）、超出 sRGB 色域时的平滑二分法彩度裁剪以供安全显示与 HEX 换算（同时原样保留用户精确 OKLCH 坐标）、HEX 格式化、CSS oklch(L C H) 格式化、Tailwind 任意值类格式化（bg-[oklch(0.62_0.19_32)]）以及感知配色生成器（邻近色 Analogous：-30/-15/0/+15/+30 deg；三分色 Triad：0/+120/+240 deg + 中性调和色；互补色 Complementary：0/+180 deg + 明暗配对）。
  - 在 src/lib/wcag.ts 中实现严谨的 WCAG 2.1 相对亮度与对比度公式，将当前 sRGB 色值分别与档案纸面（#FAF6EE）及浓缩墨黑（#1F1A17）实时计算对比度（如 '4.62:1'）与等级徽章（AAA >= 7.0、AA >= 4.5、AA Lg >= 3.0、Fail < 3.0）。
  - 在 HiDPI HTML5 Canvas 上渲染 ChromaticCanvas2D.tsx，横轴绘制彩度 Chroma（0..0.37 从左至右）、纵轴绘制明度 Lightness（1.0..0.0 自上而下）对应当前色相 Hue，叠加精致蚀刻虚线 sRGB 色域边界曲线（可在 Controls 中开关）以及支持指针捕获拖拽、点击跳转与方向键微调的精密十字准星。
  - 在 src/lib/tactileAudio.ts 中实现严格受用户手势门控的纯 Web Audio API 声学合成（零外部音频文件）：拖动滑块跨过刻度线时合成轻柔清脆的 10ms 复古机械标尺棘轮轻响（1.4 kHz 阻尼木质瞬态），点选和谐色卡或切换配色模式时发出温润 16ms 定位轻响，复制 HEX/OKLCH/Tailwind 令牌时触发利落双响机械快门轻拍声，所有音效统一服从 data-vf-stage-chrome 内的静音开关。
  - 保持 src/components/RetroOklchPicker.tsx、ChromaticCanvas2D.tsx、AnalogGraduatedSlider.tsx、HarmonyStrip.tsx、TokenCopyBar.tsx、oklchMath.ts、wcag.ts 与 tactileAudio.ts 与 StageCornerChrome 完全解耦，使 Code 抽屉可输出干净、独立、零 CDN 的 shadcn/Tailwind + React TypeScript 代码片段（RetroOklchColorPicker.tsx）并支持一键复制。

## 变量
- [BRAND] — 蚀刻于仪器顶栏左上角的虚构档案印坊名（默认值：「赤杨印社」）。简短虚构活版印坊或色彩工坊名称。
- [DEFAULT_SWATCH_NAME] — 初始 OKLCH 颜色的诗意油墨色样名（默认值：「朱砂活版」）。匹配初始 L/C/H 坐标的简短 2-4 字油墨色名。
- [DEFAULT_L] — 初始 OKLCH 明度（0.00 至 1.00，默认值：「0.62」）。中调明度，使色样首屏鲜明且 WCAG 对比度读数清晰直观。
- [DEFAULT_C] — 初始 OKLCH 彩度（0.000 至 0.370，默认值：「0.190」）。饱满沉稳且贴近 sRGB 边界的印坊油墨彩度。
- [DEFAULT_H] — 初始 OKLCH 色相角（0 至 360 度，默认值：「32」）。色相角度（如 32 对应暖陶朱砂红，248 对应普鲁士蓝）。
- [CREDIT] — 在页脚保留指向 https://vibefather.ai/t/retro-analog-oklch-color-picker 的小号「Template by VibeFather」署名链接（默认：yes；删除此行可移除）

下方「页面与区块」中的示例文案均基于默认值撰写。若你替换了变量值，请同步改写所有名称与标签文案，保持同等篇幅、语气与结构；布局、配色、字体与动效严格遵循设计规范。
将全部文案、油墨预设与色样配置集中在单一内容文件（例如 `src/content.ts`）中按区块组织，方便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/components/retro-analog-oklch-color-picker?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
