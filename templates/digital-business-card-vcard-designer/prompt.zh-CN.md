> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 数字名片 Vcard 设计器

请严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一款利落实用的离线数字名片与 RFC 6350 vCard (.vcf) 制作工作台，配备分栏式编辑器、支持正反面 3D 翻转的交互名片舞台、4 种触感材质工艺、纯 TypeScript 实时生成的 SVG 二维码矩阵、标准 .vcf 联系人下载、无跨域污染的 HTML5 Canvas 2x PNG 导出，以及基于 localStorage 的名片方案本地保存功能。

- 目标受众：希望拥有设计师级质感数字名片、可扫码二维码及可下载 .vcf 电子名片的自由职业者、工作室合伙人、创业者与求职者。
- 目标：让任何人都能在完全离线的环境中，几秒内完成个性化定制、翻转预览、分享并导出真实 .vcf 文件与高清 2x 正反面 PNG 图片。
- 语调：考究纸品文具与工业设计工艺感——干练的触感材质、锋利精准的字体排版、零冗余装饰。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - npm install

## 变量
- [PERSON_NAME] — 持卡人姓名（默认：「林墨然」）。印制在名片正面的虚构职业姓名
- [ROLE_TITLE] — 职位或专业领域（默认：「联合创始人 · 工业设计师」）。简明清晰的头衔
- [STUDIO_NAME] — 工作室或公司名称（默认：「廓森设计事务所」）。虚构的公司或工作室名
- [EMAIL] — 联系邮箱（默认：「maren@korsholmatelier.com」）。写入 .vcf 文件的虚构联系邮箱
- [CITY] — 所在城市（默认：「哥本哈根，丹麦」）。印制于名片底栏的城市信息
- [CREDIT] — 在页脚保留一小行「Template by VibeFather」链接至 https://vibefather.ai/t/digital-business-card-vcard-designer（默认：yes；删除此行可移除）

以下「页面与区块」中的文案基于默认值编写。如果你的变量值不同，请相应重写每条标题、段落、标签与画面说明——保持相同篇幅、语调与结构。布局、配色、字体与动效保持不变。
将所有文案、图像路径与链接集中在同一个内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需修改组件即可替换内容。

## 设计规范
### 色彩
- 案台石板灰 `#F3F2EE` — 温润画廊工作台底色
- 纯白面板 `#FFFFFF` — 利落的左侧控制栏与顶部操作工具条
- 黑曜石卡面 `#141518` — 默认哑光黑曜石名片底面
- 烫金黄铜 `#C6A15B` — 温润金属烫印强调色与激活光环
- 主墨黑 `#111317` — 主界面字体颜色
- 细丝浅灰 `#E3E1DA` — 精致 1px 面板分隔线

### 字体排版
- 持卡人姓名、字母徽标与工作室标题：Space Grotesk (OFL)，字重 500/600/700
- 编辑器控件与名片职位文案：Plus Jakarta Sans (OFL)，字重 400/500/600
- 电话号码、网址、vCard 源码预览与二维码参数信息：JetBrains Mono (OFL)，字重 400/500

### 布局与动效
- 间距：1440x900 桌面端首屏即呈全视口分栏工作台（左侧 370px 控制栏 + 右侧宽敞 3D 名片工作台），390x844 移动端以名片置顶纵向堆叠。
- 圆角：实体名片质感圆角 14px，工作台输入框与按钮圆角 8px。
- 动效：丝滑 3D Y 轴名片翻转（rotateY 180deg，启用 preserve-3d 与 backface-visibility），悬停时叠加细腻的指针倾斜光泽反光
- 动效：黑曜石、拉丝钛金、瑞士棉纸与深松亚麻四种材质工艺之间实现即时交叉平滑切换
- 视觉图像：100% 矢量图形与程序化 HTML5 Canvas 2D 绘制：逼真的触感纸纹/金属烫印渐变、实时生成的 SVG 二维码矩阵（纯 TypeScript 二维码编码器或确定性清晰 Reed-Solomon 矩阵）以及简洁几何字母徽标，零外部图片。

## 页面与区块
### 林墨然 — 数字名片与 vCard 设计器 (`index.html`)
1. **顶部紧凑工作台操作栏** — 工作室字标（「FolioCard Studio」）、正反面快速翻转切换、已保存名片预设切换器（存储于 localStorage）、「下载 .vcf」主按钮以及「导出 2x PNG」按钮。
   布局：60px 细线边框顶栏，让全部导出与切换操作触手可及。
2. **左侧联系信息与材质定制栏** — 紧凑分组/标签页控件：（1）身份信息：姓名（[PERSON_NAME]）、职位（[ROLE_TITLE]）、公司（[STUDIO_NAME]）、邮箱（[EMAIL]）、电话（`+45 31 44 80 12`）、网站（`korsholmatelier.com`）、所在城市（[CITY]）、简短个人简介行；（2）材质与工艺：4 张材质卡（哑光黑曜石、拉丝钛金、瑞士棉纸、深松亚麻）、5 枚烫印强调色卡、切角风格（圆润倒角 vs 建筑直角）以及字母徽标（Monogram）自定义覆盖；（3）二维码内容模式切换（个人网站 URL vs 内嵌 MECARD 联系人名片）。
   布局：370px 宽可滚动左侧编辑栏，所有修改零延迟实时同步预览。
3. **右侧交互 3D 名片舞台与实时 vCard 检视器** — 居中的 3.5×2 经典比例实体名片静置于细密点阵建筑工作垫上，支持正反面 3D 翻转动画与细腻的鼠标视差光泽；正面呈现利落排版，背面展示实时生成的 SVG 二维码矩阵、扫码提示语与几何字母徽标。名片下方提供快捷导出按钮组（「下载 .vcf 联系人」「导出正面 2x PNG」「导出背面 2x PNG」「复制 vCard 文本」）及可折叠的原始 `BEGIN:VCARD ... END:VCARD` 源码检视器，直观验证符合 RFC 6350 标准格式（不含任何具体日历年份）。
   布局：宽敞居中舞台，在 390x844 移动端自适应流畅缩放。

## 素材
- 字体：在 src/main.tsx 中通过 npm 本地导入并自托管 @fontsource/space-grotesk、@fontsource/plus-jakarta-sans 与 @fontsource/jetbrains-mono
- 图标：使用 lucide-react 图标库中的 Download、RotateCw、QrCode、Copy、Check、Save、Trash2、Mail、Phone、Globe 与 MapPin

## 禁忌事项
- 禁止提及任何真实数字名片品牌（不得出现 Popl、HiHello、Linq、Blinq）。
- 禁止从任何外部 API 拉取二维码（如 api.qrserver.com 或 chart.googleapis.com），必须在本地使用 TypeScript 生成清晰可扫描的二维码矩阵。
- 禁止加载外部字体或可能导致 Canvas PNG 导出污染的跨域图片。
- 禁止在初始名片示例或页脚任何位置展示具体日历年份。
- 禁止破坏 Safari/Chromium 下的正反面 3D 翻转可读性——必须为正反两面显式设置 backface-visibility: hidden。

---
— Prompt by VibeFather · https://vibefather.ai/t/digital-business-card-vcard-designer · CC BY-NC 4.0（非商业使用；商业使用需获得 VibeFather Pro 授权） · 申请下架：https://vibefather.ai/takedown
