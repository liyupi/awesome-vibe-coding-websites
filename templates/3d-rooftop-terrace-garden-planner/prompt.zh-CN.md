> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 屋顶露台花园规划器

请严格按照以下规范构建该网站。将所有 [VARIABLES] 替换为你自己的内容；其余布局、视觉与交互保持原样。

## 简介
为位于 [BRAND_CITY] 的户外人居建筑设计事务所 [BRAND] 打造旗舰级 Three.js 3D 屋顶露台与庭院景观配置网站。页面首屏即直接呈现全幅实时 3D 露台视口，默认预置精装顶层花园方案（[TERRACE_NAME]），访客可自由摆放、旋转并定制百叶木质凉亭、雪松木甲板、带动态水波纹的戏水泡池、红陶橄榄树花箱、玄武岩火盆、休闲沙发与悬垂串灯，实时拖动清晨、黄金时刻到暮光夜景的太阳阴影变化，并在线导出实时分项物料报价单与屋顶结构荷载清单。

- 目标受众：住宅建筑师、城市顶层公寓业主、精品酒店开发商及定制屋顶甲板与庭院的设计施工客户。
- 核心目标：让访客在 3D 空间中交互式编排屋顶花园，验证日照光影与屋顶结构承重预算，探索建筑级户外材质，并一键导出完整分项项目估价单或预约工作室勘察。
- 视觉与文案语气：温润人文建筑工作室气质——兼具触感、阳光感、工艺底蕴与结构清晰度，言简意赅且沉稳克制，杜绝浮夸营销腔。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- 构建命令：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 在 `vite.config.ts` 中设置 `base: './'` 与 `build.sourcemap: false`，确保静态资源在任意子路径下稳定解析。
  - 在 Tailwind CSS 3.4 中配置自定义色板（travertine `#F6EFE4`、limestone `#EAE0CF`、olive-ink `#1C261E`、sage `#3F6249`、terracotta `#C45735`、amber-hearth `#D98E32`、muted-cedar `#665B4E`）与字体族（display: Fraunces，sans: Plus Jakarta Sans，mono: JetBrains Mono）。
  - 在 `src/main.tsx` 中引入自托管字体 `@fontsource/fraunces`（500、600、700）、`@fontsource/plus-jakarta-sans`（400、500、600、700）和 `@fontsource/jetbrains-mono`（400、500、600）——严禁引用远程字体样式表。
  - 使用 `{ antialias: true, alpha: false, powerPreference: 'default', preserveDrawingBuffer: true }` 初始化 Three.js WebGLRenderer（严禁传入 `failIfMajorPerformanceCaveat: true`），启用 `PCFSoftShadowMap` 与 `ACESFilmicToneMapping`，并将 `devicePixelRatio` 上限设为 `Math.min(window.devicePixelRatio, 2)`。
  - 将所有品牌文案、模块目录参数、单价、恒载重量（lbs/unit）、预设布局、材质色板、工程构造层及常见问题集中维护在 `src/content.ts`。
  - 在 `src/index.css` 中编写整洁的 `@media print` 打印样式，隐藏 3D 画布悬浮控件并将分项 BOM 物料规格表规范排版至 US Letter / A4 页面。

## 变量
- [BRAND] — 景观建筑工作室名称（默认：「至日露台建筑事务所」）。虚构的建筑景观或户外人居设计品牌名。
- [BRAND_CITY] — 工作室所在城市与地区（默认：「杭州，浙江」）。用于气候标注、太阳纬度参考及页脚地址。
- [TERRACE_NAME] — 默认屋顶方案标题（默认：「赤杨顶层空中庭院」）。显示在实时 3D 工作室清单与导出规格单页眉中。
- [STUDIO_EMAIL] — 工作室联系邮箱（默认：`studio@solsticeterrace.example`）。用于预约抽屉与打印估价单的虚构联系邮箱。
- [PRIMARY_CTA] — 核心报价导出按钮文案（默认：「导出规格报价单」）。用于顶部导航栏与实时 BOM 面板的主行动按钮。
- [CREDIT] — 在页脚保留一行小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/3d-rooftop-terrace-garden-planner（默认：保留；删除此行即可移除）

以下「页面与区块」中的示例文案均基于默认值撰写。若你修改了变量值，请同步重写每一处标题、段落、标签与素材说明，保持相近篇幅、语气与信息结构；版式、色彩、排版与动效保持规范不变。
请将全部文案、路径与链接按区块键名集中存放在单个内容文件（如 `src/content.ts`）中，便于后续无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-rooftop-terrace-garden-planner?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
