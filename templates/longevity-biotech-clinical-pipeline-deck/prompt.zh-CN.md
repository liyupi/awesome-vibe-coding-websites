> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 长寿生物科技临床管线路演 Deck

请严格按照以下说明构建本网站。请将 [VARIABLES] 替换为你自己的内容，其余部分保持不变。

## 简介
为 [BRAND] 打造的 10 页 16:9 瑞士临床编辑风 B 轮生物科技路演文稿，聚焦核心候选药物 [LEAD_ASSET]（融资轮次标识「[ROUND_BADGE]」，核心临床终点「[KEY_ENDPOINT]」）。将转化医学临床读出数据、分子作用机制通路以及 B 轮资金跑道测算，转化为利落严谨的交互式幻灯片。

- 目标受众：生物医药风险投资基金、跨国药企商务拓展（BD）团队、临床科学顾问委员会以及机构二级/交叉轮投资人。
- 核心目标：以克制严谨的瑞士排版体系、交互式生物标志物数据曲线与透明的资本-价值拐点模型，瞬间建立科研公信力与临床试验可信度。
- 语气风格：转化医学专著格调——清晰克制、经得起同行评审的科学严谨度与权威沉稳感。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/instrument-serif (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 输出静态文件。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 务必在 vite.config.ts 中设置 base: './' 与 build.sourcemap: false，确保 dist/index.html 通过相对路径 ./assets/... 加载脚本与样式（切勿使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中引入 @fontsource/instrument-serif (400)、@fontsource/inter (400, 500, 600, 700) 与 @fontsource/jetbrains-mono (400, 500, 600)。
  - 在 src/index.css 中编写专用 @media print 打印样式表，自动隐藏交互 HUD、弹窗与演讲备注，并以精确 16:9 横向比例逐页（break-after: page）输出全部 10 页幻灯片。

## 变量
- [BRAND] — 生物科技公司名称（默认：「维瑞克斯生物」）。虚构长寿疗法生物科技公司
- [BRAND_SLUG] — 小写域名标识（默认：「virexbio」）。用于投资人联络邮箱域名
- [LEAD_ASSET] — 核心候选药物代号（默认：「VTX-402 选择性衰老细胞清除剂」）。虚构小分子候选药物代号
- [ROUND_BADGE] — 融资轮次眉题（默认：「B 轮 · 7200 万美元临床融资」）。保密路演文稿徽章
- [KEY_ENDPOINT] — 核心临床读出终点（默认：「炎症生物标志物下降 41% · p = 0.0014」）。首屏转化医学核心证据
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/longevity-biotech-clinical-pipeline-deck 的小号「Template by VibeFather」链接（默认：是；删除本行即可移除）

「页面与区块」下的文案均基于默认值编写。如果你的变量值不同，请按相同长度、语气与结构重写每一条标题、段落、标签与画面说明；布局、配色、字体与动效保持不变。
请将全部文案、图片路径与链接集中存放在同一内容文件（例如 `src/content.ts`）中并按区块分键管理，以便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/longevity-biotech-clinical-pipeline-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
