> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 自动驾驶电动港作拖轮演示文稿

请严格按照以下规范构建本网站。将文中的 `[VARIABLES]` 替换为你自己的内容，其余视觉、布局与交互细节保持不变。

## 简介
一套面向 [BRAND]（在 [HOME_PORT] 部署 [FLEET_CLASS] 船型的电动自动驾驶港作拖轮车队运营商）的 12 页 16:9 交互式 A 轮融资演示文稿，融合北欧海事蓝图美学、实时全回转矢量推进器遥测、交互式港口避碰雷达、岸电兆瓦快充排班模拟器、港口电动与柴油 ROI 实时测算器、带计时器的演讲者备注、缩略图总览网格以及标准 16:9 打印导出 PDF 能力。

- 目标受众：气候科技风险投资合伙人、海事基础设施基金、港务局高管以及审阅 [ROUND_LABEL] 融资材料的硬科技工业投资人。
- 核心目标：通过易扫读的 16:9 演示页与可实时操控的工程遥测模拟器，直观展现船舶工程可信度、航行安全冗余与港口级回本经济性，并可直接打印为高清晰度 PDF 路演文件。
- 整体调性：北欧工业编辑风，克制严谨、量化精准、具备船舶工程质感。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/barlow-condensed (OFL-1.1)、@fontsource/ibm-plex-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 初始化配置：
  - 在 `vite.config.ts` 中设置 `base: './'` 与 `build.sourcemap: false`，确保静态产物在任意相对子路径下正常运行且不输出 source map。
  - 在 `src/main.tsx` 中引入 `@fontsource/barlow-condensed`（600、700）、`@fontsource/ibm-plex-sans`（400、500、600）与 `@fontsource/jetbrains-mono`（400、500、600），并在 Tailwind 中映射为 `display`、`sans` 与 `mono` 字体家族。
  - 将全部幻灯片标题、正文文案、表格数据、船舶参数、演讲者备注、ROI 默认参数与变量替换集中维护在 `src/content.ts` 中，确保修改变量即可联动改写整套演示文稿。
  - 在 `src/index.css` 中编写专用 `@media print` 规则：设置 `@page { size: 16in 9in landscape; margin: 0; }`，启用色彩保真（`-webkit-print-color-adjust: exact; print-color-adjust: exact;`），隐藏顶部栏、底部控制条、备注抽屉与总览网格，强制每页精准输出一页 16:9 幻灯片。
  - 在翻页过渡、Canvas 雷达扫描与推进器尾流粒子中全面遵循 `prefers-reduced-motion`，确保减弱动态模式下画面依然清晰锐利。

## 变量
- `[BRAND]` — 公司或船队运营商名称（默认：「峡湾矢量」）。展示于顶部驾驶台状态栏、封面字标、财务模型及尾页联系卡。
- `[FLEET_CLASS]` — 旗舰船型或平台型号（默认：「FV-90 全回转电动拖轮」）。用于船体蓝图、推进器模拟器标题与充放电周期图表。
- `[HOME_PORT]` — 核心运营港口或深水航道（默认：「诺德维克深水港池」）。用于试点实绩指标、航道雷达地图与商业化推进里程碑。
- `[ROUND_LABEL]` — 融资轮次与目标募资额（默认：「A 轮 · 4,200 万美元」）。以信号橙徽章呈现于封面页及资金用途页主标题。
- `[LEAD_CONTACT]` — 投资者关系联系邮箱（默认：「hello@fjordvector-marine.example」）。用于尾页联系卡片及一键复制功能。
- `[CREDIT]` — 在页脚保留小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/autonomous-harbor-tugboat-fleet-deck（默认：开启；删除此行可移除）。

以下「页面与区块」中的示例文案均按默认变量编写。若替换为其他变量值，请同步改写全部标题、段落、标签与图表文案——保持相近字数、调性与结构；布局、配色、字体与动效严格沿用本规范。
请将全部文案、路径与链接集中保存在单一内容文件中（例如 `src/content.ts`），按区块键值索引，方便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/autonomous-harbor-tugboat-fleet-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
