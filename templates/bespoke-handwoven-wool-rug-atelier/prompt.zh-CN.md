> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 定制手工编织羊毛地毯工坊

请严格按照以下说明构建此网站。仅替换其中的 [VARIABLES] 为你自己的内容，其余部分保持不变。

## 简介
打造一座融合地中海日光与北欧建筑美学的手工植物染羊毛地毯工坊网站，由四幅画廊级实景摄影锚定视觉，内置交互式 SVG 房间尺度与家具间距地毯配置器、植物染料色样探索器、免费纱线色样盒抽屉，以及基于 localStorage 的织机委托清单袋。

- 受众：室内建筑师、住宅设计师、精品酒店软装选品师，以及定制手工打结天然羊毛地毯的收藏家。
- 目标：让专业选品者在真实空间比例、可触碰的纱线色系与透明的手工织机工期上建立十足信心，从而放心定制地毯或申领免费纱线样盒。
- 调性：温润、雕塑感、沉静且富有触感——以建筑纺织专业素养娓娓道来，拒绝喧嚣浮夸的促销口吻。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/ibm-plex-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - npm install

## 变量
- [BRAND] — 地毯工坊名称（默认：「织杼与白垩」）。虚构定制手工编织羊毛地毯工作室
- [CITY] — 展厅与织造工坊城市（默认：「安特卫普 & 阿特拉斯山麓」）。画廊展厅与手工织造工坊所在地
- [MASTER_WEAVER] — 创意或织造主理人（默认：「纳迪亚·贝纳利，织造大师」）。虚构工坊总监或首席织匠
- [SIGNATURE_COLLECTION] — 旗舰编织系列（默认：「巨石高低浮雕系列」）。标志性建筑感手工编织系列
- [SQM_BASE_PRICE] — 每平方米起订价（默认：「$420 / m²」）。定制手工编织每平方米基准价
- [CREDIT] — 在页脚保留指向 https://vibefather.ai/t/bespoke-handwoven-wool-rug-atelier 的小号「Template by VibeFather」链接（默认：是；删除本行即可移除）

下方「页面与区块」中的文案均针对默认值编写。如果你的变量值不同，请按相同字数、调性与结构改写每一处标题、段落、标签与图像。布局、配色、字体与动效保持不变。
请将所有文案、图片路径与链接集中保存在单个内容文件（例如 `src/content.ts`）中并按区块索引，以便日后无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/bespoke-handwoven-wool-rug-atelier?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
