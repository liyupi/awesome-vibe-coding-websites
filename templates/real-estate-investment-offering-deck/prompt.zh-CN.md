> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 房地产投资推介演示文稿

请严格按照以下说明构建此网站。仅将 [VARIABLES] 替换为你自己的内容，其余部分保持不变。

## 简介
一份机构级的 12 页 16:9 交互式网页演示文稿（PPT），专为由 [SPONSOR] 在 [DISTRICT] 推出的虚构城市综合体建筑更新项目 [PROJECT] 打造。整体宛如博物馆级建筑专著，采用深石灰岩炭黑 (`#16181A`)、暖洞石米白 (`#F4F1EA`)、古铜拉丝金 (`#B07D4F`) 以及机构翡翠绿收益强调色 (`#1E6B52`)。打开即直达第 01 页——极具张力的暮色建筑全景首图搭配利落推介主标题、核心交易亮点（目标净 IRR 18.4%、股本倍数 2.15x、42 个月持有周期——明确标注「示例测算数据」），以及底部克制的演示控制栏（HUD）。支持完整键盘操控（`ArrowLeft`/`ArrowRight`/`Space`/`Home`/`End`）、触控滑动、点击翻页、按 `G` 呼出 12 页缩略图总览网格、按 `N` 打开带实时计时器的演讲备注抽屉、按 `F` 切换全屏，并内置专用 `@media print` 样式表，导出 PDF 时每页精准渲染一张干净的 16:9 幻灯片且自动隐藏 HUD。亮点核心为第 08 页（实时 IRR 与现金回报率敏感性计算器）：投资人可拖动退出资本化率（4.5%–6.5%）、稳态出租率（88%–98%）与年租金增长率（2.0%–5.5%）三组滑块，实时观察预期净 IRR、股本倍数、5 年现金流 SVG 柱状图以及基准/乐观/保守情景同步重算。

- 目标受众：希望用交互式网页演示取代传统枯燥 PowerPoint 推介书的房地产私募基金发起人、建筑更新开发商、家族办公室与募资团队。
- 核心目标：以机构级财务严谨度、博物馆级建筑实景摄影以及可实时推演的投资回报敏感性模型，全面呈现一座高端城市建筑更新项目。
- 语气风格：机构级、建筑感、克制沉稳、具私募推介书的精准笃定感（所有财务指标均明确标注为示例测算）。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 在 `vite.config.ts` 中设置 `base: './'` 与 `build: { sourcemap: false }`。
  - 在 `src/main.tsx` 中引入 `@fontsource/cormorant-garamond`（500、600、italic）、`@fontsource/plus-jakarta-sans`（400、500、600、700）与 `@fontsource/jetbrains-mono`（400、500）。
  - 将全部 12 页幻灯片文案、变量默认值、户型租金清单、资本结构数据、工程周期节点、发起人过往业绩与演讲备注集中存放在 `src/content.ts` 中。
  - 在 `src/index.css` 中编写专用 `@media print` 打印样式表，以 16:9 横向版式整洁输出全部 12 页（每页一张幻灯片，`break-after: page`）并自动隐藏演示控件。
  - 将全部 6 张生成的建筑摄影照片下载至 `public/images/` 并统一通过 `./images/<file>` 引用。

## 变量
- [BRAND] — 发起机构名称（默认：「子午岭资本」）。虚构房地产投资发起机构
- [PROJECT] — 项目名称（默认：「桤门坊」）。虚构城市综合体更新项目名称
- [DISTRICT] — 所在城区（默认：「北港风貌区」）。虚构城市核心片区
- [OFFERING_SIZE] — 总投资规模（默认：「$84.0M」）。项目总资本化规模示例
- [CONTACT_EMAIL] — 投资者关系邮箱（默认：「ir@meridiancrest.example」）。虚构投资者关系联系邮箱
- [CREDIT] — 在页脚保留一行小号「Template by VibeFather」链接并指向 https://vibefather.ai/t/real-estate-investment-offering-deck（默认：yes；删除此行即可移除）

下方「页面与区块」中的文案均基于默认值编写。如果你的变量值不同，请按相同的长度、语气和结构重写每一条标题、段落、标签与画面描述；布局、配色、字体与动效保持如下规范不变。
请将所有文案、图片路径与链接集中存放在单一内容文件中（例如 `src/content.ts`），按区块键值组织，便于后续替换内容而无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/real-estate-investment-offering-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
