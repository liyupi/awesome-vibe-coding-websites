> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 磁吸光学玻璃悬浮坞放大器组件

请严格按照下方规范构建此独立 UI 组件页面。将其中的 [VARIABLES] 替换为你自己的内容；其余架构、视觉与动效细节保持完全一致。

## 简介
面向 [BRAND] 的纯净摄影棚舞台（Pure Studio Stage）独立 UI 组件，居中呈现于通体一致的清透瓷白纯色画布（#F6F8FB）之上，不带任何常驻顶栏、导航栏、壁纸图片、伪造系统菜单栏、营销宣传文案、侧边栏或页脚。组件打造了一枚居中悬浮的半透明光学磨砂玻璃程序坞，内置 8 枚 100% 原创手工精绘的多层 SVG 矢量工作室图标（[APP_ONE]、[APP_TWO]、[APP_THREE]、[APP_FOUR]、Synth、Metrics、Vault 与 Command——严禁任何第三方品牌商标或商业应用图标），首屏默认开启三项运行态应用（Canvas、Shader、Console）并在图标下方亮起柔和发光的活跃状态圆点。指针掠过程序坞时，60fps 连续高斯近场物理引擎平滑放大悬停及相邻图标（最高 [MAX_SCALE]x）、同步向上轻盈抬升并弹性推开邻位间距，同时在悬停图标正上方流畅滑出一枚磨砂光学玻璃提示胶囊；点击任意图标触发轻快的弹性起跳回弹动画，切换其底部活跃圆点状态并伴随手势触发的清脆光学 Web Audio 点击音效。右下角带有 data-vf-stage-chrome 属性的极简悬浮胶囊条收纳了明暗舞台切换器（#F6F8FB 瓷白 / #0B0E14 深曜石）、静音开关、Controls 物理参数浮层以及可一键复制的 shadcn/Tailwind + React TypeScript 代码抽屉。

- 目标受众：打造精致空间感程序坞、悬浮工具栏与创意工作室 Web 界面的设计工程师、前端开发者与创意技术专家。
- 核心目标：在均一清透瓷白摄影棚舞台上以真实可复用的 UI 尺寸聚焦展示一款博物馆级光学磨砂玻璃磁吸程序坞，呈现丝滑连续的高斯放大物理、原创矢量图标工艺、点击弹性跳动与可直接复制的 TSX 代码。
- 视觉调性：清透光学玻璃精密质感——轻盈、通透、触感细腻，内蕴克制的极光折射光泽而毫无视觉杂讯。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：react (MIT), react-dom (MIT), lucide-react (ISC), tailwindcss (MIT), @tailwindcss/vite (MIT), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。零后端、零服务端代码、零外部 API 请求。
- 配置要点：
  - 在 vite.config.ts 中配置 base: './'、plugins: [react(), tailwindcss()] 以及 build: { sourcemap: false, minify: 'esbuild' }。
  - 在 src/main.tsx 中本地自托管引入 @fontsource/plus-jakarta-sans (500, 600, 700)、@fontsource/inter (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500, 600)，严禁任何外部 CDN 链接。
  - 按清晰模块化结构组织源码：src/content.ts、src/types/dock.ts、src/lib/dockAudio.ts、src/lib/codeExport.ts、src/hooks/useReducedMotion.ts、src/components/DockIcons.tsx、src/components/MagneticOpticalDock.tsx、src/components/StageCornerChrome.tsx、src/components/ControlsPopover.tsx、src/components/CodeDrawer.tsx、src/App.tsx、src/main.tsx 与 src/index.css。
  - 将右下角外层悬浮舞台控件容器（包含明暗舞台切换、声音静音开关、Controls 按钮与浮层、Code 代码抽屉触发器与滑出抽屉）严格固定于 fixed bottom-4 right-4（距边 16px），并务必在该外层固定包装元素上添加精确的 HTML 属性 data-vf-stage-chrome，确保卡片缩略图与悬停预览视频自动隐藏角落控件，同时实时演示页保持 100% 可交互。
  - 在 src/components/DockIcons.tsx 中手工绘制全部 8 枚 100% 原创多层内联 SVG 椭圆方砖工作室图标（Canvas、Shader、Console、Notes、Synth、Metrics、Vault、Command），赋予通透极光渐变、精细顶部光学玻璃高光倒角与纯粹几何图形徽标——严禁描绘或模仿 Apple、macOS、Finder、Safari、Chrome、VS Code、Figma、GitHub 或任何真实品牌商标。
  - 在 src/components/MagneticOpticalDock.tsx 中通过 requestAnimationFrame 弹簧循环实现真正的 60fps 连续高斯指针近场物理：追踪指针横向坐标 X 与各图标静止中心的水平偏移，按目标倍率公式 target scale = 1 + (maxScale - 1) * exp(-(dx * dx) / (2 * sigma * sigma))（默认 maxScale = [MAX_SCALE]，sigma = 86px）结合临界阻尼速度平滑插值实时更新每个图标的宽度、缩放倍率与垂直上浮位移（峰值可达 -15px），使相邻图标自然散开不重叠，并在指针移出后丝滑回落至 1.0x；同时支持键盘左右方向键聚焦放大，并在 prefers-reduced-motion 下优雅降级。
  - 在当前悬停或键盘聚焦的图标正上方渲染一枚无裁切的光学磨砂玻璃悬浮提示胶囊，展示图标名称，并在该应用处于激活状态时点亮一枚精致状态微圆点。
  - 点击任意程序坞图标时触发轻快的弹性启动跳动动画（两段上扬回落弧线 0 -> -16px -> 0 -> -6px -> 0，总长约 460ms），同时切换该图标底部的发光活跃状态圆点；首屏预激活 Canvas、Shader 与 Console 三项应用，令静止画面即呈现生动真实的活跃状态。
  - 在 src/lib/dockAudio.ts 中以纯 Web Audio API 合成克制清脆的光学触觉音效（零外部音频文件，严格仅在用户直接指针/键盘手势内初始化）：激活图标时发出清透微扬的玻璃滴答声，关闭活跃态时发出柔和微降轻叩，解锁音频后滑过相邻图标触发轻如羽翼的音阶微滴答，全面服从 data-vf-stage-chrome 内的静音开关。
  - 保持 src/components/MagneticOpticalDock.tsx、DockIcons.tsx 与 dockAudio.ts 与 StageCornerChrome 完全解耦，使 Code 抽屉可输出干净、独立、零 CDN 的 shadcn/Tailwind + React TypeScript 组件代码（MagneticOpticalDock.tsx）并支持一键复制 TSX。

## 变量
- [BRAND] — 页面标题与导出 TSX 注释中的虚构创意套件名（默认值：「棱镜工坊」）。简短虚构创意工具套件名（不渲染为顶部导航栏）。
- [APP_ONE] — 第一枚原创工作室图标的名称（默认值：「画布」）。矢量画板工具的精炼单名词。
- [APP_TWO] — 第二枚原创工作室图标的名称（默认值：「着色器」）。极光与着色器工作室工具的精炼单名词。
- [APP_THREE] — 第三枚原创工作室图标的名称（默认值：「控制台」）。开发者终端控制台工具的精炼单名词。
- [APP_FOUR] — 第四枚原创工作室图标的名称（默认值：「手记」）。编辑排版笔记工具的精炼单名词。
- [MAX_SCALE] — 悬停时的峰值高斯放大倍率（默认值：「1.52」）。介于 1.35 与 1.70 之间的十进制缩放倍率。
- [CREDIT] — 在页脚保留指向 https://vibefather.ai/t/magnetic-optical-dock-magnifier 的小号「Template by VibeFather」署名链接（默认：yes；删除此行可移除）

下方「页面与区块」中的示例文案均基于默认值撰写。若你替换了变量值，请同步改写所有标题、段落与标签文案，保持同等篇幅、语气与结构；布局、配色、字体与动效严格遵循设计规范。
将全部文案、图标清单与链接集中在单一内容文件（例如 `src/content.ts`）中按区块组织，方便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/components/magnetic-optical-dock-magnifier?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
