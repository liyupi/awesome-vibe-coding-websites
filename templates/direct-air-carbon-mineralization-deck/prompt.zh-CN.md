> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 直接空气碳矿化路演 Deck

请严格按照下方说明构建此网站。将所有 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
面向 [BRAND]（“[ROUND_BADGE]”、“[CDR_THESIS]”、“[HERO_METRIC]”）的 10 页 16:9 气候深科技 B 轮融资路演 Deck。将清晰的地质碳矿化原理图与交互式 $/tCO2 规模成本曲线浏览器 SVG 以及实时企业级 CDR 承购与 45Q IRR 财务模拟器融为一体。

- 受众：气候基础设施基金、企业净零 CDR 买家、主权转型贷款机构及深科技 B 轮投资人。
- 目标：以可融资的 FOAK 至 NOAK 每吨成本压缩路径与多年期企业碳移除承购协议，论证可验证的万年地质封存永久性。
- 调性：地质工程专著风格——清透的方解石雪花白画布、沉稳的深火山玄武岩气场、窑炉铜热再生点缀以及可融资级项目财务严谨度。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/instrument-serif (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 务必在 vite.config.ts 中设置 base: './' 与 build.sourcemap: false，确保 dist/index.html 通过相对路径 ./assets/... 加载脚本与样式表（绝不使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中引入 @fontsource/instrument-serif (400)、@fontsource/plus-jakarta-sans (400, 500, 600, 700) 与 @fontsource/jetbrains-mono (400, 500, 600)。
  - 使用清晰且确定性的内联 SVG 构建所有玄武岩地下注入剖面图、直接空气接触器气流循环图、FOAK-to-NOAK $/tCO2 降本曲线及 CDR IRR 瀑布图。
  - 在 src/index.css 中包含专用 @media print 样式表，隐藏交互式 HUD、弹窗与演讲者备注，并以精确的 16:9 横向比例与 break-after: page 逐页打印全部 10 页幻灯片。

## 变量
- [BRAND] — 碳矿化企业名称（默认：“磐碳矿化”）。虚构的永久碳移除（CDR）公司名称
- [BRAND_SLUG] — 小写域名标识（默认：“litholock”）。用于投资人联系邮箱
- [ROUND_BADGE] — 融资轮次眉标（默认：“B 轮 · 7400 万美元商业化模块”）。保密路演 Deck 标签
- [CDR_THESIS] — 核心捕集与封存化学路线（默认：“电驱动吸附捕集 + 深层玄武岩矿化”）。封面技术副标题
- [HERO_METRIC] — 核心 NOAK 成本与预售吨数（默认：“目标 NOAK $138/t · 已签约 140 kt CDR 承购”）。封面商业佐证
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/direct-air-carbon-mineralization-deck 的小型 “Template by VibeFather” 链接（默认：yes；删除此行可移除）

下方「页面与区块」中的文案均基于默认值编写。如果你的变量值不同，请相应重写所有标题、段落、标签与配图，保持相同篇幅、语气与结构。布局、配色、字体与动效保持如下规范。
请将所有文案、图片路径与链接集中存放在单个内容文件（例如 `src/content.ts`）中并按区块索引，便于后续替换内容而无需修改组件。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/direct-air-carbon-mineralization-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
