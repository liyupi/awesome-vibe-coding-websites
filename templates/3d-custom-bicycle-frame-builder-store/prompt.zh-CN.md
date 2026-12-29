> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 定制自行车车架工坊商店

严格按照以下规范构建该网站。将所有 [VARIABLES] 替换为你自己的值；其余设计、布局与交互保持不变。

## 简介
为位于 [WORKSHOP_CITY] 的手工钛合金与碳纤维砾石公路车定制工坊 [BRAND] 打造的高转化桌面端旗舰电商网站。页面以旗舰车型 [MODEL_NAME] 的实时交互式 Three.js 3D 整车配置器为核心，辅以冷峻的 1px 建筑网格线、精密工程遥测数据、交互式骑手尺码与车架几何指南，以及实时联动配置单的工位预约抽屉。

- 目标受众：注重车架毫米级几何、零件克重、金属冶炼工艺与工业触感的进阶砾石骑行者、耐力车手及定制车架买家。
- 核心目标：让访客全方位旋转检视雕塑感 3D 整车，实时定制车架表面工艺与轮组配置并同步查看整车重量与报价变化，对照毫米级几何表确认尺码，并预约手工焊制排期。
- 视觉与文案语气：精密机加工感、技术导向、克制而权威——如同工业设计专著与精密 Bike Fitting 测量台的结合体。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/ibm-plex-sans (OFL-1.1)、@fontsource/ibm-plex-mono (OFL-1.1)
- 构建：`npm run build` → 输出纯静态文件至 `dist/`。无后端、无服务端代码、无外部 API 请求。
- 环境配置：
  - 在 `vite.config.ts` 中设置 `base: './'` 与 `build.sourcemap: false`，确保静态子路径部署时全部资源路径正确且不输出 source maps。
  - 在 `src/main.tsx` 中直接引入 `@fontsource/space-grotesk` (500, 600, 700)、`@fontsource/ibm-plex-sans` (400, 500, 600) 与 `@fontsource/ibm-plex-mono` (400, 500, 600)。
  - 将全部品牌文案、零件选项、重量清单、车架几何数值、FAQ 条目与工坊信息集中存放于 `src/content.ts`，替换变量即可整站更新。
  - 使用 Three.js 的 `OrbitControls` 与 `RoomEnvironment`（来自 `three/examples/jsm/...`）配合 `PMREMGenerator` 纯代码生成细腻的金属棚拍反射，零外部 HDRI 或 GLB 模型请求。

## 变量
- [BRAND] — 定制工坊品牌名（默认：「锻轮工坊」）。显示于顶部导航、3D 展台印记与页脚的虚构手工车架工坊名称。
- [MODEL_NAME] — 旗舰砾石车架型号（默认：「隼翼 Ti-G」）。可定制钛合金与碳纤维砾石车型的简短型号代号。
- [WORKSHOP_CITY] — 工坊所在城市（默认：「杭州 · 良渚」）。展示于工程规格栏与页脚工作室信息的地点。
- [PRIMARY_CTA] — 核心预约按钮文案（默认：「预约手工焊制排期」）。配置器面板与顶部导航的主操作按钮文字。
- [CREDIT] — 在页脚保留一行小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/3d-custom-bicycle-frame-builder-store（默认：保留；删除本行即可移除）

以下「页面与区块」中的示例文案按默认值编写。当你的变量值不同时，请同步改写所有标题、段落、标签与配图描述——保持同等篇幅、语气与结构。布局、配色、字体与动效严格维持规范。
将全部文案、素材路径与链接集中保存在单一内容文件（例如 `src/content.ts`）中并按区块索引，方便后续只改内容而不必触碰组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-custom-bicycle-frame-builder-store?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
