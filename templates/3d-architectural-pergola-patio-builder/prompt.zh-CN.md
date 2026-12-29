> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 建筑百叶凉亭与庭院定制工坊

请严格按照以下规范构建该网站。将所有 [VARIABLES] 替换为你自己的内容，其余设计、布局、交互与技术细节保持不变。

## 简介
面向 [BRAND]（虚构的精密挤压电动百叶铝合金凉亭与户外庭院亭阁制造商）打造的旗舰建筑电商官网与交互式 Three.js 3D 定制工坊。首屏以沐浴日光下的 3D 庭院视口为核心，右侧并置具备制图台触感的参数面板，可实时调节跨度尺寸、粉末喷涂饰面、电动屋顶百叶倾角、实时太阳高度角光影条纹，以及模块化遮阳与照明加装件，并同步生成分项即时报价。工坊下方采用暖纸建筑专著叙事，依次呈现结构剖面图解、饰面材质样板、可一键载入 3D 场景的庭院实景方案、四阶段制造安装流程与工程技术 FAQ。

- 目标受众：定制户外遮阳建筑与电动庭院凉亭的业主、景观建筑师、酒店度假空间设计师与住宅营造方。
- 核心目标：让访客直观测试定制百叶凉亭在自家露台上如何塑造日光、阴影、私密感与傍晚氛围光，并在数分钟内生成透明的分项建筑规格报价单。
- 语气风格：克制、精确、沐浴日光的建筑专著气质——以扎实的结构载荷数据、可触摸的材质肌理与坦诚价格为根基，杜绝浮夸推销腔。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 `vite.config.ts` 中设置 `base: './'` 与 `build.sourcemap: false`，确保静态产物可在任意子路径独立运行。
  - 在 `src/main.tsx` 中本地引入 `@fontsource/fraunces`（400、500、600）、`@fontsource/plus-jakarta-sans`（400、500、600、700）与 `@fontsource/jetbrains-mono`（400、500、600）。
  - 直接基于 Three.js（启用 `PCFSoftShadowMap` 与 `ACESFilmicToneMapping` 的 `WebGLRenderer`、`OrbitControls`，以及用于柚木甲板条、洞石铺地砖、拉丝粉末喷涂金属与石灰灰泥墙面的程序化 CanvasTexture）封装干净的 React 场景组件，并在卸载时完整释放 ResizeObserver 与 WebGL 资源。
  - 将全部页面文案、定价表、建筑饰面、结构剖面热点、案例预设、工艺阶段与 FAQ 集中存放在 `src/content.ts`。
  - 配备清爽的 `@media print` 打印样式表，使报价与规格书弹窗可直接打印为单页建筑规格纸。

## 变量
- [BRAND] — 建筑百叶凉亭品牌名称（默认：「晴檐造物」）。用于顶栏、首屏、规格报价单与页脚的虚构户外建筑制造商名称。
- [TAGLINE] — 简短建筑定位标语（默认：「精密电动百叶建筑凉亭」）。显示于首屏导语眉标与打印规格单抬头。
- [SHOWROOM_CITY] — 设计展厅 / 工厂所在地（默认：「杭州 & 苏州」）。显示于顶部导航栏、制造流程说明与页脚工作室信息区。
- [PRIMARY_CTA] — 主报价按钮文案（默认：「查看规格与报价」）。用于定制面板底栏与顶部导航栏的主操作按钮。
- [CONTACT_EMAIL] — 虚构工程咨询邮箱（默认：「studio@qingyanworks.example」）。展示在报价弹窗与页脚联系区。
- [CREDIT] — 在页脚保留小号 "Template by VibeFather" 链接指向 https://vibefather.ai/t/3d-architectural-pergola-patio-builder（默认：开启；删除本行即可移除）

下方「页面与区块」中的示例文案均基于默认值撰写。若你替换了变量值，请按相同篇幅、语气与信息结构重写所有标题、段落、标签与配图描述；布局、色彩、字体与动效保持不变。
请将全部文案、图片路径与链接集中保存在单一内容文件中（例如 `src/content.ts`），按区块键名组织，便于后续替换内容而无需改动组件。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-architectural-pergola-patio-builder?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
