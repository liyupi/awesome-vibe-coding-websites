> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 新年公益影响力透明捐赠中心网站

请严格按照下方规范构建本网站。用你的实际信息替换其中的 [VARIABLES]，其余所有结构、配色、排版与交互细节保持不变。

## 简介
面向 [BRAND] 的透明年度公益影响力报告与新年捐赠季旗舰网站。全站采用暖棉纸社论画布搭配深植物祖母绿、赤陶丰收红与日照赭金强调色。站点包含实时新年双倍配捐首屏报告卡、交互式三栏 SVG 善款流向桑基图（Sankey Diagram，逐笔追踪每一元善款从捐赠来源流向洁净饮水、校园营养餐、乡村光伏微电网、基层乡村诊所与独立审计运营，支持悬停与点击路径联动解析）、带自定义分配滑块的实时捐赠影响力计算器、可展开采购明细的独立审计财务台账、带顶部静音开关的 Web Audio 温和木琴音效反馈、`localStorage` 本地捐赠记录持久化、支持三种凸版纸质质感离线下载的 2x PNG 新年捐赠影响力证书，以及单文件 `src/content.ts` 极速换皮架构，全站零硬编码公历年份与具体日期。

- 目标受众：在新年捐赠季评估公益项目透明度的个人慈善家、家族基金会、企业配捐负责人与注重善款可追溯性的公众捐赠者。
- 核心目标：以彻底公开的每一元资金流向可视化建立即时机构信任，将抽象的捐赠金额转化为具体可感知的社区成果，并让捐赠者一键获得可离线保存的个性化 2x PNG 新年公益影响力证书。
- 整体调性：典藏级社论透明报告美学——温润、笃定、严谨审计且饱含静谧希望，宛如博物馆级植物志年报与开放公共账本的融合。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态文件输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 初始化与工程配置：
  - 在 `vite.config.ts` 中设置 `base: './'` 与 `build.sourcemap: false`，确保所有资源使用相对路径加载，且不向 `dist/` 输出 Source Map。
  - 在 `src/main.tsx` 中引入 `@fontsource/fraunces`（字重 400、500、600、700）、`@fontsource/plus-jakarta-sans`（字重 400、500、600、700）与 `@fontsource/jetbrains-mono`（字重 400、500、600），并在 `tailwind.config.js` 中分别映射到 `font-serif`、`font-sans` 与 `font-mono`。
  - 将全部机构信息、筹款进度基数、桑基图节点与流向边、单位成果折算公式、审计财务明细科目、四大区域实地核验档案与证书签发人集中维护于单一强类型文件 `src/content.ts`，实现五分钟快速换品牌。
  - 在 `src/lib/sound.ts` 中实现零依赖的程序化 Web Audio 合成器：仅在首次用户交互后惰性初始化，在切换桑基图/滑块时播放轻柔的木琴敲击声，在签发证书时奏响温润的大七和弦竖琴音，由顶部导航栏可见的静音开关统一控制。
  - 在 `src/lib/certificateExport.ts` 中实现零依赖的 1800x1125 高分辨率 Canvas2D 凸版印刷风格捐赠影响力证书导出器；绘制前严格等待 `document.fonts.ready`，依次绘制镌刻植物纹四角花边、所选纸张纹理、个性化公益成果数据、压印金箔腊封与手写签名笔触，全程零跨域污染。

## 变量
- [BRAND] — 公益基金会名称（默认：「灯塔公社公益基金会」）。虚构透明公益组织或社区影响力基金会名称。
- [CAMPAIGN_HEADLINE] — 首屏社论主标题（默认：「让每一分善款流向清晰可溯」）。强调开放账本透明度的精炼标题，不含公历年份。
- [PRIMARY_CTA] — 主捐赠按钮文案（默认：「献出一份新年善意」）。温暖、永不过期的节日筹款行动号召文案。
- [PROGRAM_RATIO] — 经审计的直接项目投入占比（默认：「93.2%」）。善款直达一线社区项目的比例。
- [GOAL_AMOUNT] — 新年筹款目标展示值（默认：「¥1,500,000」）。展示在首屏配捐进度卡中的格式化筹款目标。
- [CURRENCY] — 货币符号前缀（默认：「¥」）。用于桑基图、影响力计算器与捐赠证书的货币前缀。
- [CREDIT] — 在页脚保留小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/new-year-charity-impact-donation-hub（默认：保留；删除此行可移除）

「页面与区块」中的示例文案均基于默认值撰写。若你替换了上述变量，请按同等篇幅、调性与结构改写全部标题、段落、标签与文案；布局、配色、字体与动效规范保持不变。
将所有页面文案、资源路径与链接统一集中到一个内容文件（例如 `src/content.ts`）并按区块键名组织，方便后续不改组件即可快速替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/new-year-charity-impact-donation-hub?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
