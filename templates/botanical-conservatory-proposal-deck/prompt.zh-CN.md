> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 植物温室提案演示文稿

严格按照以下说明构建此网站。请将 [VARIABLES] 替换为你自己的值，其余内容保持不变。

## 简介
一套 10 页 16:9 交互式建筑与植物玻璃温室提案演示文稿，以 4 幅照片级建筑摄影图版为视觉锚点，配备键盘/触控/总览网格导航、可折叠演讲者备注抽屉、交互式生物群落微气候分区探索页、交互式 SVG 季节日照与结构桁架剖面页，以及整套演示文稿的 PDF 打印模式。

- 受众：市政文化理事会、公益基金会受托人、博物馆馆长，以及评审可持续植物温室提案的建筑竞赛评委会。
- 目标：在浏览器中直接呈现极具掌控力、触感精致的交互式 16:9 演示体验，融汇博物馆级实景摄影，摒弃传统静态幻灯片的杂乱感。
- 调性：建筑感、克制沉稳、富于诗意而结构严谨——植根于木构工程、被动式自然采光与活态生态学。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/ibm-plex-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 中输出静态文件。无后端、无服务端代码、无外部 API。
- 配置与架构：
  - npm install

## 变量
- [BRAND] — 建筑事务所名称（默认值：「至日木构事务所」）。虚构的建筑与景观设计事务所
- [PROJECT_TITLE] — 温室项目名称（默认值：「苍穹绿殿市政植物温室」）。拟建植物玻璃温室项目名称
- [CITY] — 市政选址城市（默认值：「不列颠哥伦比亚 · 温哥华」）。植物温室所在城市与地区
- [LEAD_ARCHITECT] — 主持建筑师（默认值：「林栖墨，主持建筑师」）。虚构的主持建筑师姓名与头衔
- [TOTAL_BUDGET] — 总造价预算标题（默认值：「$38.4M」）。拟定分期建设总资本预算
- [CREDIT] — 在页脚保留指向 https://vibefather.ai/t/botanical-conservatory-proposal-deck 的小号「Template by VibeFather」署名链接（默认：yes；删除此行即可移除）

「页面与区块」下的文案按默认值编写。如果你的变量值不同，请相应重写每处标题、段落、标签与画面文案——保持相同的长度、调性与结构。布局、配色、字体与动效保持原样。
将所有文案、图像路径与链接集中保存在单一内容文件中（例如 `src/content.ts`），按区块键名组织，方便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/botanical-conservatory-proposal-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
