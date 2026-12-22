> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 创意机构提案演示文稿

请严格按照以下说明构建此网站。将其中的 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
由独立设计事务所 [BRAND] 为位于 [LOCATION] 的酒店集团客户 [CLIENT_NAME] 精心打造的 12 页杂志编辑风品牌资质与策略提案演示文稿。全稿融合不对称杂志版式、色调统一的实拍情绪板、3 页配备交互式「改版前 / 改版后」艺术指导切换的案例研究、4 阶段项目进程时间轴、资深团队名册卡以及透明的投资报价档位。

- 受众：正在甄选品牌重塑合作伙伴的精品酒店创始人、品牌副总裁、酒店业主集团与创意总监。
- 目标：凭借克制出众的编辑审美、缜密的品牌策略与清晰的商业合作边界，赢得全案品牌识别、艺术指导及数字旗舰站合作。
- 语调：有教养、笃定、具建筑感、富有触感且具体入微；摒弃广告公司套话。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/instrument-serif (OFL)、@fontsource/dm-sans (OFL)、@fontsource/ibm-plex-mono (OFL)
- 构建：`npm run build` → 静态文件输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置：
  - 在 vite.config.ts 中设置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地导入 @fontsource/instrument-serif (400, 400 italic)、@fontsource/dm-sans (400, 500, 600, 700) 和 @fontsource/ibm-plex-mono (400, 500)。
  - 将「素材」中列出的全部 6 张色调统一的棚拍 WebP 图片下载至 public/images/，并通过相对路径（./images/...）引用。
  - 将所有幻灯片文案、案例研究、改版前后批注、团队名册、投资报价档位与演讲备注集中存放在 src/data/pitchDeck.ts。
  - 在 src/index.css 中配置 @media print 与 @page { size: landscape; margin: 0; }，打印时隐藏外框控件，将全部 12 页干净输出为每页一幅。

## 变量
- [BRAND] — 设计事务所名称（默认值：「维芙设计事务所」）。虚构独立创意机构
- [CLIENT_NAME] — 酒店客户名称（默认值：「索利斯庄园酒店集团」）。本次提案面向的虚构酒店集团
- [LOCATION] — 客户所在地区或城市（默认值：「里斯本与阿尔加维」）。酒店物业分布区域
- [INVESTMENT_ANCHOR] — 核心合作报价（默认值：「$88,000」）。投资报价页中的推荐旗舰方案费用
- [CONTACT_EMAIL] — 事务所联系邮箱（默认值：「partners@atelierverve.example」）。展示于封底页的虚构联系邮箱
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/creative-agency-pitch-deck 的小号「Template by VibeFather」链接（默认：是；删除此行即可移除）

「页面与区块」中的文案均按默认值编写。如果你的变量值不同，请按相同长度、语调和结构重写每一处标题、段落、标签与图像说明。布局、配色、排版与动效保持原样。
请将所有文案、图像路径和链接集中在同一个内容文件（例如 `src/content.ts`）中并按区块索引，以便后续替换内容时无需修改组件。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/creative-agency-pitch-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
