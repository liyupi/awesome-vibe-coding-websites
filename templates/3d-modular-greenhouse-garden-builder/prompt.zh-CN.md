> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 模块化玻璃温室花园定制器

请严格按照以下规范构建该网站。仅将 `[VARIABLES]` 替换为你自己的内容，其余布局、色彩、字体与交互保持不变。

## 简介
面向位于 [LOCATION] 的模块化玻璃花房与庭院高架菜床建造工作室 [BRAND]，打造一套兼具建筑画册质感与实时 Three.js 3D 交互定制体验的品牌官网。访客可实时配置框架饰面、结构开间长度、自动屋顶通风窗、室内红雪松园艺工作台、高架香草种植床以及四季太阳高度角光影模拟，并一键打开分项全包工程报价抽屉。

- 目标受众：注重空间美学的屋主、庭院厨艺园丁、植物收藏者以及规划永久性私家花房的住宅景观设计师。
- 核心目标：让买家在浏览器中直观组合专属温室尺寸与内部格局，测试四季日照阴影变化，深入了解结构玻璃工艺，并提交定制化的全包工程报价意向。
- 语气与气质：克制、建筑感、触觉细腻且严谨——如同一本由资深花房工坊印制的建筑专集，而非普通五金建材目录。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 `vite.config.ts` 中设置 `base: './'` 与 `build: { sourcemap: false }`，确保所有打包后的 JS、CSS 与字体文件通过相对路径加载且不生成 source map。
  - 在 `src/main.tsx` 中直接引入自托管字重：`@fontsource/cormorant-garamond`（500、600、700）、`@fontsource/plus-jakarta-sans`（400、500、600、700）与 `@fontsource/jetbrains-mono`（400、500）。
  - 在 `tailwind.config.js` 中配置 `fontFamily` 令牌：`serif`（'Cormorant Garamond', Georgia, serif）、`sans`（'Plus Jakarta Sans', system-ui, sans-serif）与 `mono`（'JetBrains Mono', monospace）。
  - 将全部品牌文案、饰面定义、分项计价规则、四季种植指南、业主案例与常见问题集中存放在 `src/content.ts`，以便替换变量时一次性重写整站内容。
  - 在独立 React 组件中采用原生 Three.js（`THREE.WebGLRenderer`、`PCFSoftShadowMap`、`ACESFilmicToneMapping` 以及来自 `three/examples/jsm/controls/OrbitControls.js` 的 `OrbitControls`）程序化构建 3D 温室，并配合 `ResizeObserver` 实现 1440px 桌面端与 390px 移动端零裁切适配。

## 变量
- [BRAND] — 品牌名称（默认：「青岚花房」）。虚构的温室与建筑玻璃花房工作室名称
- [TAGLINE] — 首屏副标题（默认：「因地制宜的建筑级玻璃花房与高架种植花园。」）。置于首屏主标题下方的精炼编辑体一句话
- [LOCATION] — 工坊所在地（默认：「杭州莫干山麓」）。结构件预制与工艺打样的城市与地区
- [BASE_PRICE] — 2 开间基础报价（美元）（默认：「14500」）。2 开间标准温室的起始美元数字报价
- [PRIMARY_CTA] — 主行动按钮（默认：「打开全包报价单」）。用于唤出分项工程报价抽屉的主按钮
- [CREDIT] — 在页脚保留小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/3d-modular-greenhouse-garden-builder（默认：保留；删除本行即可移除）

「页面与区块」中的示例文案按默认值编写。若你的变量值不同，请按相同字数、语气与结构重写每一处标题、段落、标签与画面内容；布局、配色、字体与动效保持原规范。
将全部文案、图片路径与链接集中保存在单一内容文件（例如 `src/content.ts`）并按区块键名组织，以便后续替换内容时无需修改组件。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-modular-greenhouse-garden-builder?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
