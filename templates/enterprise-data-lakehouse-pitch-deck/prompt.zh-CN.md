> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 企业数据湖仓融资路演 PPT

请严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容全部保留。

## 简介
为 [BRAND] 打造的 10 页 16:9 交互式 B 轮投资者路演演示文稿，核心呈现 [ENGINE_NAME] 所实现的“[HERO_METRIC]”。融合高对比度的数据工程架构清晰度与三大实时交互模块（查询延迟与扫描成本模拟器、可点击存算分离湖仓架构图、数据仓库迁移 TCO 计算器），并配备完整的键盘与 PDF 演示人体工学体验。

- 受众：企业级基础设施风险投资机构、首席数据官（CDO）以及评估开放表格式湖仓经济性的平台工程高管。
- 目标：有力证明零拷贝存算分离开放表计算引擎如何打破云数仓厂商锁定，并将企业分析支出削减 60% 以上。
- 调性：系统工程权威质感——锐利整齐的基准数据表、克制凌厉的深碳黑与计算橙撞色，零多余废话。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 中输出静态文件。无后端、无服务端代码、无外部 API。
- 配置要求：
  - 在 vite.config.ts 中设置 base: './' 与 build.sourcemap: false，确保 dist/index.html 始终输出相对路径 ./assets/...
  - 在 src/main.tsx 中导入 @fontsource/space-grotesk (500, 600, 700)、@fontsource/inter (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500, 600)
  - 将全部 10 页幻灯片内容、10TB/100TB/500TB 查询基准、4 层架构详情、TCO 计算器默认值及演讲者备注集中存放于 src/content.ts，并以 [BRAND]、[BRAND_SLUG]、[ENGINE_NAME]、[ROUND_LABEL] 和 [HERO_METRIC] 为核心键值
  - 在 src/index.css 中编写专用 @media print 样式表，打印时隐藏交互界面栏/弹窗/备注，并以精确 16:9 横向尺寸按 break-after: page 逐页渲染全部 10 页幻灯片

## 变量
- [BRAND] — 数据平台公司名称（默认值：「层澜数湖」）。虚构的数据湖仓品牌名
- [BRAND_SLUG] — 小写域名标识（默认值：「stratalake」）。用于联系邮箱与 SQL CLI 代码片段
- [ENGINE_NAME] — 查询引擎核心名称（默认值：「StrataVec Rust 向量化执行引擎」）。旗舰执行引擎名称
- [ROUND_LABEL] — 融资阶段眉标（默认值：「B 轮融资 · 开放表格式数据基础设施」）。机密演示文稿徽章
- [HERO_METRIC] — 核心基准实证（默认值：「BI 查询提速 5.8 倍 · 总体拥有成本降低 64%」）。封面核心指标
- [CREDIT] — 在页脚保留指向 https://vibefather.ai/t/enterprise-data-lakehouse-pitch-deck 的小号「Template by VibeFather」署名链接（默认：是；删除此行即可移除）

「页面与区块」中的文案均按上述默认值编写。如果你替换了变量值，请同步改写每一处标题、段落、标签与画面文案，并保持相近的字数、语气与结构；布局、配色、字体与动效规范保持不变。
请将全部文案、图片路径与链接集中存放在单个内容文件（例如 `src/content.ts`）中并按区块分键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/enterprise-data-lakehouse-pitch-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
