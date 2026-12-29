> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 高级定制男装裁缝工坊官网

请严格按照下方规范构建本网站。用你自己的内容替换方括号中的 [VARIABLES] 变量，其余视觉系统、布局、字体与动效规范保持不变。

## 简介
采用锐利秀场画册（Runway Lookbook）美学的高级定制男装裁缝工坊旗舰官网。融合定制全出血高定西装与面料摄影、交互式羊毛与羊绒面料放大镜检视台、实时驳领与内袋刺绣姓名定制器、编号画册工艺档案，以及私享试衣预约抽屉流程。

- 目标受众：高定男装客户、定制商务与礼服衣橱的高管群体、新郎客群、造型师及顶级毛料鉴赏家。
- 核心目标：传递权威制衣工艺与秀场画报级克制美学，同时让潜在客户细察面料织法结构、个性化配置西装细节并预约工坊私享量体。
- 品牌语气：锋利、权威、从容且具建筑秩序——在冷峻黑白单色与真丝内衬暖意间重现欧洲与米兰制版剪裁室氛围。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/bodoni-moda (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中设置 base: './' 与 build: { sourcemap: false }，确保相对路径静态资源正常解析。
  - 在 src/main.tsx 中引入 @fontsource/bodoni-moda (400, 500, 600, 700)、@fontsource/inter (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500)，并在 tailwind.config.ts 中配置字体族映射。
  - 将全部面料样布参数、驳领/内衬定制项、画册图注、工坊营业时间、FAQ 及本地图片路径集中存放在 src/content.ts 中。
  - 将客户保存的高定西装配置单与最新私享试衣档案持久化保存至基于 [BRAND] 派生的 localStorage 键中。

## 变量
- [BRAND] — 裁缝工坊品牌名（默认值：「瓦雷克制衣工坊」）。虚构的高级定制男装裁缝屋名称
- [CITY] — 工坊城市与地址（默认值：「米兰丝绒大道 18 号」）。印制于顶栏元信息与试衣档案单
- [TAGLINE] — 编辑宣言副标题（默认值：「全麻衬廓形由独立纸版纯手工剪裁，历经三次工坊私享试身精雕成型。」）。1–2 句克制权威的陈述
- [MASTER_CUTTER] — 首席主裁师（默认值：「马泰奥·瓦伦蒂」）。制衣工艺参数中署名的虚构主裁师姓名
- [PRIMARY_CTA] — 首屏主行动按钮（默认值：「预约私享量体试衣」）。打开私享试衣预约抽屉或平滑滚动至预约区
- [CREDIT] — 在页脚保留一处小号 "Template by VibeFather" 链接指向 https://vibefather.ai/t/bespoke-tailored-menswear-atelier-site（默认保留；如不需要可删除此行）

下方「页面与区块」中的示例文案均按默认变量编写。若你替换了变量值，请同步改写每一处标题、段落、标签与配图说明，保持相近字数、语气与结构；布局、配色、字体与动效严格沿用本规范。
请将全部文案、图片路径与链接按区块键名集中存放在单个内容文件（如 `src/content.ts`）中，以便后续无需改动组件代码即可快速替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/bespoke-tailored-menswear-atelier-site?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
