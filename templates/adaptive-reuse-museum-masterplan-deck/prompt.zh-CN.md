> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 适应性再利用博物馆总体规划演示文稿

严格按照以下说明构建此网站。将其中的 [VARIABLES] 替换为你自己的内容，其余部分保持不变。

## 简介
面向 [BRAND]（`[BUILDING_SPEC]`、`[CARBON_EDGE]`、`[BRIEF_TAG]`）打造的 10 页 16:9 整体洞石与清水混凝土质感建筑竞赛演示文稿。核心内置交互式锯齿天窗遮阳百叶与照度保护模拟器 SVG、建筑纵剖面立面图纸以及实时隐含碳再利用与基金运营建模器。

- 受众：美术馆理事会、国际建筑竞赛评审团、城市文化基金会与历史遗产保护委员会。
- 目标：清晰论证如何在保留的钢结构汽轮机大厅内以微创方式置入悬浮木构与玻璃展厅，从而以新建工程零头的碳排放与造价，实现博物馆级自然采光文物保护。
- 调性：瑞士美术馆建筑般的静谧凝练——素面洞石的沉静质感、锐利的黑色剖面制图线稿、温润做旧青铜点缀与超越时间的策展严谨度。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 务必在 vite.config.ts 中设置 base: './' 与 build.sourcemap: false，确保 dist/index.html 通过相对路径 ./assets/... 加载脚本与样式表（绝不使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中引入 @fontsource/cormorant-garamond（500、600、700）、@fontsource/plus-jakarta-sans（400、500、600、700）与 @fontsource/jetbrains-mono（400、500、600）。
  - 将 1440x900 桌面视口精准锁定为严格零溢出的 16:9 展示舞台，支持方向键/空格键/Home/End 翻页、幻灯片总览网格（'G'）、演讲者备注（'N'），并在 390x844 移动端切换为优雅的垂直幻灯片堆叠。

## 变量
- [BRAND] — 博物馆总规项目名称（默认：「工坊美术馆」）。虚构的适应性再利用博物馆名称
- [BRAND_SLUG] — 小写域名标识（默认：「gongfangart」）。用于建筑事务所联络邮箱
- [BUILDING_SPEC] — 保留建筑体量信息（默认：「16,400 m² 遗产汽轮机大厅 · 24m 无柱净跨」）。封面场地核心参数
- [CARBON_EDGE] — 核心隐含碳节约指标（默认：「节省 71% 隐含 CO₂ · 保留 9,400 吨砖石结构」）。关键可持续发展实证
- [BRIEF_TAG] — 竞赛阶段徽章（默认：「建筑总体规划 · 终审评审简报」）。不含日历年份的版本徽章
- [CREDIT] — 在页脚保留指向 https://vibefather.ai/t/adaptive-reuse-museum-masterplan-deck 的小型「Template by VibeFather」链接（默认：yes；删除此行可移除）

「页面与区块」中的文案基于默认值编写。如果你的变量值不同，请按相同的长度、调性与结构重写所有标题、段落、标签与配图。布局、配色、字体与动效保持不变。
请将所有文案、图片路径与链接集中保存在单一内容文件中（例如 `src/content.ts`），并按区块作为键值组织，方便日后在不改动组件的情况下替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/adaptive-reuse-museum-masterplan-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
