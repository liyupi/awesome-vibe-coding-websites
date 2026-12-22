> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 自主仓库机器人融资演示文稿

严格按照以下说明构建本网站。将 `[VARIABLES]` 替换为你自己的内容；其余设计、布局与规范保持不变。

## 简介
为工业级自主移动机器人（AMR）集群企业 [BRAND]（主打机型 [BOT_MODEL]）打造的 10 页 16:9 交互式 B 轮融资路演演示文稿。将锐利的工业遥测视觉层级与三页真正可交互的演示页（实时仓储路径调度模拟器、可点击四层传感安全架构、实时 RaaS 回本周期计算器）融为一体，并完整配备键盘翻页、演讲者备注、缩略图总览网格、全屏模式与打印导出 PDF 等专业路演人机交互体验。

- 目标受众：硬科技风险投资合伙人、工业成长期股权投资人，以及评估机器人单位经济模型与集群安全性的全球供应链企业高管。
- 核心目标：呈现极具说服力的投资叙事，让投资合伙人在路演现场即可压力测试集群调度密度、核验硬件安全冗余，并实时测算仓库投资回收月数。
- 语气风格：精密工业工程——纪律严明、高信息密度却毫不杂乱、权威可信、辨识度极强。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态文件输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中设置 base: './' 与 build.sourcemap: false，确保 dist/index.html 始终输出相对路径 ./assets/...。
  - 在 src/main.tsx 中引入 @fontsource/space-grotesk (500, 600, 700)、@fontsource/inter (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500, 600)，零外部字体链接。
  - 将全部幻灯片文案、遥测数据集、RaaS 计算公式默认值与演讲者备注集中存放在 src/content.ts 中，并关联 [BRAND]、[BRAND_SLUG]、[BOT_MODEL]、[ROUND_LABEL] 与 [HERO_METRIC]。
  - 在 src/index.css 中包含专用的 @media print 样式表，打印时自动隐藏所有交互外壳（顶栏、底栏、弹窗、备注抽屉），按精确的 16:9 横向页面尺寸依次分页渲染每一页幻灯片（break-after: page）。

## 变量
- [BRAND] — 机器人公司名称（默认：「矢擎智运」）。虚构的自主机器人品牌名称
- [BRAND_SLUG] — 用于 CLI/域名的小写标识（默认：「vektorlift」）。用于邮箱与域名的小写标识符
- [BOT_MODEL] — 旗舰机器人底盘型号（默认：「VL-900 全向驱动 AMR」）。演示文稿核心展示硬件单元
- [ROUND_LABEL] — 融资阶段眉标（默认：「B 轮融资 · 自主仓配履约」）。机密演示文稿徽章
- [HERO_METRIC] — 核心性能主张（默认：「单工位拣选效率提升 3.8 倍」）。封面页核心背书指标
- [CREDIT] — 在页脚保留一处小号「Template by VibeFather」链接并指向 https://vibefather.ai/t/autonomous-warehouse-robotics-deck（默认：保留；删除本行即可移除）

「页面与区块」中的文案均基于默认值编写。若你使用了不同的变量值，请同步重写所有标题、段落、标签与配图描述，并保持同等篇幅、语气与结构；布局、配色、字体与动效须严格遵循下文规范。
将全部文案、图片路径和链接统一存放在单个内容文件（例如 `src/content.ts`）并按区块键值组织，以便后续替换内容而无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/autonomous-warehouse-robotics-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
