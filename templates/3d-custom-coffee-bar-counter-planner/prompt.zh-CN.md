> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 定制精品咖啡吧台空间规划器

请严格按照下方规范构建本站点。将 [VARIABLES] 替换为你自己的内容，其余视觉、布局、动效与工程细节保持一致。

## 简介
面向虚构商业木作与吧台建筑工作室（[BRAND]）打造的交互式 Three.js 3D 精品咖啡馆吧台与商用浓缩咖啡吧布局规划器。访客可环绕观察日光映照的建筑级 3D 咖啡吧台，通过程序化 PBR 材质实时定制吧台尺幅与石材/木作/不锈钢饰面、双头商用浓缩咖啡机外观、磨豆机/渣桶与弧面甜品冷藏柜位置以及吊灯光色温，同时联动查看同步 2D 建筑平面图、咖啡师动线工效指标与分项商业报价清单。

- 目标受众：筹备商业落地的精品咖啡主理人、餐饮室内建筑师、商业定制木作加工厂与咖啡设备动线顾问。
- 核心目标：提供专业可信、打开即可交互的 3D 咖啡吧台规划工作室，结合真实的咖啡师动线指标与分项商业报价单生成器，在桌面端与移动端流畅运行且零外部资源依赖。
- 语气与气质：暖纸建筑工作室编辑感融合工业精密手感——日光洞石暖纸、铸铁石墨排版、古铜制图强调色与沉稳的机械工艺克制美学。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/fraunces (OFL)、@fontsource/plus-jakarta-sans (OFL)、@fontsource/jetbrains-mono (OFL)
- 构建命令：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 初始化与架构要求：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build.sourcemap: false`，确保静态部署相对路径正常解析且不输出 Source Map。
  - 在 `src/main.tsx` 本地引入 `@fontsource/fraunces`（字重 500、600、700）、`@fontsource/plus-jakarta-sans`（字重 400、500、600、700）与 `@fontsource/jetbrains-mono`（字重 400、500、600）。
  - 将全部工作室文案、虚构设备型号、材质参数、价格表、机位预设与展厅信息集中维护在单一 `src/content.ts` 文件中。
  - 在 `src/scene/CoffeeBarScene.ts` 中实现模块化 Three.js WebGL 场景控制器，使用 `OrbitControls`、`RoomEnvironment`（配合 `PMREMGenerator` 实现细腻金属与玻璃反射，零外部 HDRI）、`PCFSoftShadowMap` 柔和阴影，以及机位切换与设备移位的平滑插值过渡。
  - 在 `src/scene/proceduralTextures.ts` 中通过离屏 HTML5 Canvas 生成可无缝平铺的程序化 PBR 漫反射、凹凸与粗糙度贴图（哑光洞石纹理、竖纹烟熏胡桃木格栅、拉丝 304 不锈钢质感、暖调矿物水磨石骨料与抛光建筑混凝土地面），零外部图片或模型文件请求。
  - 提供干净的 `@media print` 规格表打印样式，点击「Print Spec Sheet」即可输出隐藏导航控件的建筑级商业报价文档。

## 变量
- [BRAND] — 建筑木作工作室名称（默认：「醇构空间工作室」）。虚构的餐饮木作与咖啡吧台建筑品牌名称。
- [STUDIO_TAGLINE] — 编辑定位副标（默认：「商用浓缩咖啡吧台建筑定制」）。显示在页眉副标与规格书封面的精炼建筑定位语。
- [SHOWROOM_CITY] — 制造展厅所在城市（默认：「俄勒冈州波特兰」）。展示于工坊与展厅页脚的城市及地区名称。
- [BASE_CURRENCY] — 报价货币代码（默认：「USD」）。贯穿全部商业分项报价数字的三位字母货币代码（USD、EUR、GBP）。
- [LEAD_TIME] — 标准加工交付周期（默认：「6–8 周定制交付」）。展示在报价生成器与材质档案上的简短生产周期徽章。
- [CREDIT] — 在页脚保留小号「Template by VibeFather」链接，指向 https://vibefather.ai/t/3d-custom-coffee-bar-counter-planner（默认保留；删除本行即可移除）

下方「页面与区块」中的示例文案按默认值编写。当你的变量值不同时，请按相同长度、语气和结构重写全部标题、段落、标签与说明文案，同时保持布局、色彩、排版与动效规范不变。
将全部文案、资源路径与链接集中维护在单一内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-custom-coffee-bar-counter-planner?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
