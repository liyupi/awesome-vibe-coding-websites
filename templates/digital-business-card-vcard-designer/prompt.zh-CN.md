> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 数字名片 Vcard 设计师

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一款简洁实用的离线数字名片与 RFC 6350 vCard（.vcf）工作室，配备分栏编辑器、可交互的 3D 正反面翻转卡片舞台、4 种触感材质饰面、真正纯 TypeScript 的 SVG QR 矩阵生成、真实的 .vcf 下载、不会污染画布的 HTML5 Canvas 2x PNG 导出，以及 localStorage 保存的名片配置。

- 受众：自由职业者、工作室合伙人、创始人和求职者，他们想要一张设计师级数字名片、可扫描的 QR 码和可下载的 .vcf 联系人卡片。
- 目标：让任何人都能在几秒内完全离线地个性化、翻转、分享并导出真实的 .vcf 文件和清晰的 2x 正反面 PNG 图形。
- 基调：精致的文具与工业工艺——干净的触感表面、锐利的排版，以及零冗余。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/space-grotesk（OFL-1.1）、@fontsource/plus-jakarta-sans（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist` 中的静态文件。无后端、无服务器代码、无外部 API。
- 安装：
  - npm install

## 变量
- [PERSON_NAME] — 持卡人全名（默认："Maren Lind"）。印在正面的虚构职业姓名
- [ROLE_TITLE] — 职位或专长（默认："Founding Industrial Designer"）。简洁的职位名称
- [STUDIO_NAME] — 工作室或公司名称（默认："Korsholm Atelier"）。虚构的公司或工作室名称
- [EMAIL] — 联系邮箱（默认："maren@korsholmatelier.com"）。包含在 .vcf 中的虚构联系邮箱
- [CITY] — 所在城市（默认："Copenhagen, DK"）。印在卡片页脚的城市
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/digital-business-card-vcard-designer 的小型 "Template by VibeFather" 链接（默认：是；删除此行即可移除）

页面与区块下的文案是为默认值编写的。如果你的值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

## 设计
### 颜色（Colors）
- desk-slate `#F3F2EE` — 温暖的画廊工作台背景
- panel-pure `#FFFFFF` — 清爽的左侧控制栏与操作工具栏
- obsidian-card `#141518` — 默认哑光黑曜石（Matte Obsidian）卡片表面
- brass-foil `#C6A15B` — 温暖金属箔点缀与激活态圆环
- ink-primary `#111317` — 主界面排版文字
- hairline-gray `#E3E1DA` — 精细的 1px 面板分隔线

### 排版（Typography）
- 持卡人姓名、字母组合标识与工作室标题：Space Grotesk (OFL)，字重 500/600/700
- 编辑器控件与卡片角色文案：Plus Jakarta Sans (OFL)，字重 400/500/600
- 电话号码、URL、vCard 预览与 QR 遥测信息：JetBrains Mono (OFL)，字重 400/500

### 布局与动效（Layout & motion）
- 间距：在 1440x900 桌面端首屏呈现全视口分栏工作室（370px 左侧控制列 + 宽敞的右侧 3D 卡片工作台），在 390x844 移动端则卡片优先堆叠。
- 圆角：14px 逼真的实体卡片圆角，8px 工作室输入框与按钮圆角。
- 动效：流畅的 3D Y 轴卡片翻转（rotateY 180deg，配合 preserve-3d 与 backface-visibility），以及悬停时细微的指针倾斜光泽。
- 动效：在 Obsidian、Brushed Titanium、Swiss Cotton 与 Deep Pine Linen 之间即时交叉淡入淡出的材质饰面切换。
- 图像：100% 矢量与程序化 HTML5 Canvas 2D：逼真的触感卡片纹理/箔渐变、实时生成的 SVG QR 矩阵（纯 TypeScript QR 编码器或确定性的干净 Reed-Solomon 矩阵），以及简洁的几何字母组合徽标。零外部图片。

## 页面与区块
### Maren Lind — 数字名片与 vCard 设计器（`index.html`）
1. **顶部紧凑工作室操作栏** — 工作室字标（'FolioCard Studio'）、快速正面/背面翻转切换、已保存名片预设切换器（存储在 localStorage 中）、'Download .vcf' 主按钮，以及 'Export 2x PNG' 按钮。
   布局：60px 细线边框页眉，使所有导出操作立即可访问。
2. **左侧联系与材质定制栏** — 紧凑的选项卡/分组控件：(1) 身份：全名（[PERSON_NAME]）、职位（[ROLE_TITLE]）、公司（[STUDIO_NAME]）、邮箱（[EMAIL]）、电话（`+45 31 44 80 12`）、网站（`korsholmatelier.com`）、位置（[CITY]）、简短个人简介；(2) 表面与工艺：4 张材质卡片（Matte Obsidian、Brushed Titanium、Swiss Cotton Paper、Deep Pine Linen）、5 个点缀箔色色板、边角样式（圆角 vs 锐利建筑风），以及字母组合首字母覆盖；(3) QR 载荷切换（网站 URL vs 内嵌 MECARD 联系人）。
   布局：370px 可滚动左侧编辑器栏，即时零延迟更新。
3. **右侧交互式 3D 名片舞台与实时 vCard 检查器** — 居中的 3.5x2 比例实体名片，置于微妙的点状建筑垫上，带正面/背面翻转动画、微妙的鼠标视差光泽、正面清晰排版，背面为实时生成的 SVG QR 矩阵 + 扫描提示 + 字母组合。名片下方：快速导出按钮（'Download .vcf Contact'、'Export Front 2x PNG'、'Export Back 2x PNG'、'Copy vCard Text'），以及一个可折叠的原始 `BEGIN:VCARD ... END:VCARD` 检查器，证明符合 RFC 6350 标准格式（零日历年）。
   布局：宽敞的居中舞台，在 390x844 移动端上具有干净的响应式缩放。

## 资源
- 字体：通过 `src/main.tsx` 中的 npm 导入自托管 @fontsource/space-grotesk、@fontsource/plus-jakarta-sans 和 @fontsource/jetbrains-mono
- 图标：使用 lucide-react 图标，包括 Download、RotateCw、QrCode、Copy、Check、Save、Trash2、Mail、Phone、Globe 和 MapPin

## 不要做的事
- 不要提及真实的数字名片品牌（不要出现 Popl、HiHello、Linq、Blinq）。
- 不要从任何外部 API 获取二维码（不要使用 api.qrserver.com 或 chart.googleapis.com）；在 TypeScript 中本地生成干净、可扫描的二维码矩阵。
- 不要加载可能污染 Canvas PNG 导出的外部字体或跨域图片。
- 不要在起始卡片或页脚的任何位置显示具体年份。
- 不要破坏 Safari/Chromium 中 Front/Back 3D 翻转的可读性——在正反两面都显式设置 backface-visibility: hidden。

---
— Prompt by VibeFather · https://vibefather.ai/t/digital-business-card-vcard-designer · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
