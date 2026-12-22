> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 全息集换式卡牌展示

请严格按照以下说明构建此网站。将其中的 [VARIABLES] 替换为你自己的内容，其余部分保持不变。

## 简介
为 [BRAND] 打造交互式 3D 全息烫箔集换式卡牌展示与预订网站，重点呈现深海生物收藏系列 [SERIES_NAME]（整盒补充包 [PACK_COUNT]，预订价 [BOX_PRICE]）。每张卡牌均由纯代码绘制原创 SVG 深海生物插画，支持实时 3D 倾斜交互并配备 6 种光学烫箔工艺（虹彩全息、星河闪箔、碎冰折射、蚀刻鎏金、深空星云、反转闪面）。完整涵盖交互式「撕封—扇形展开—翻转」开包仪式（抽中稀有卡触发耀眼闪光）、带多维筛选的 localStorage 收藏卡册、呈现生态数值与图鉴故事的卡牌详情鉴赏弹窗、6 卡探险卡组构筑器，以及本地补充包整盒预订表单。

- 目标受众：集换式卡牌收藏玩家、桌游创作者、独立插画师，以及展示 3D CSS 光学着色质感的前端设计师。
- 核心目标：首屏即以可实时倾斜把玩的 3D 全息标本主卡与烫箔工艺切换器瞬间抓住访客，随即引导其体验拆包惊喜、翻阅卡册并构筑专属卡组。
- 视觉调性：充满奇幻探索气息的海洋学珍奇陈列馆——精准水深读数、深海生物荧光志异，以及收藏级印制工艺术语。

## 技术栈
- 框架：Vite 6 + React 18 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：lucide-react (ISC)、@fontsource/syne (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 在 vite.config.ts 中设置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中引入 @fontsource/syne（字重 700、800）、@fontsource/inter（字重 400、500、600）与 @fontsource/jetbrains-mono（字重 400、500、600）。
  - 在 src/index.css 中从零编写全部 6 种全息烫箔光学图层（rainbow、galaxy、cracked-ice、etched-gold、cosmos、reverse），借助 CSS 自定义属性（--rx、--ry、--px、--py）响应指针、触控及可选 DeviceOrientation 陀螺仪事件平滑更新。
  - 在 src/components/CreatureArt.tsx 中以多层精致 SVG 原创绘制全部 12 种深海生物，并在 src/data/cardCatalog.ts 中预置生态数值、图鉴故事、稀有度、栖息深度与烫箔工艺类型。
  - 在 localStorage 中持久化已收藏卡牌数量、当前 6 卡探险卡组、累计开包次数以及本地整盒预订记录。

## 变量
- [BRAND] — 发行社名称（默认值：「深渊烫箔社」）。虚构的集换式卡牌发行品牌
- [SERIES_NAME] — 卡牌系列名称（默认值：「超深渊花绽：第一弹」）。虚构的深海收藏系列名
- [BOX_PRICE] — 整盒补充包价格（默认值：「¥598」）。一盒补充包的预订售价
- [PACK_COUNT] — 单盒内含包数（默认值：「24 包全息补充包」）。每盒包含的卡包数量说明
- [CREDIT] — 在页脚保留一个轻量的「Template by VibeFather」链接并指向 https://vibefather.ai/t/holographic-trading-card-showcase（默认值：yes；删除此行即可移除）

下方「页面与区块」中的文案均针对默认值编写。如果你替换了变量值，请按相同篇幅、语气与结构重写每一处标题、段落、标签与视觉内容；布局、配色、字体与动效规范保持不变。
请将所有文案、图片路径与链接集中保存在单一内容文件中（例如 `src/content.ts`）并按区块键名组织，方便后续无需改动组件代码即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/holographic-trading-card-showcase?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
