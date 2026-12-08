> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 巴塔哥尼亚暗夜天文台观景台

请完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一份为 [BRAND]（'[LATITUDE]'、'[RAISE_TARGET]'、'[SITE_NOTE]'）打造的 10 页 16:9 实景照片交互式网页演示文稿。融合 4 张真实的巴塔哥尼亚天文台与生态旅舍照片，配备键盘/方向键翻页导航、一个实时交互式 Canvas 南半球星空视宁度与光污染模拟器、一幅建筑展亭平面图 SVG，以及一个实时季节性 ADR / IRR 酒店模型器。

- 受众：酒店业房地产投资者、奢华生态旅行合作伙伴、天文台赞助人，以及建筑开发委员会。
- 目标：呈现一份博物馆级的 16:9 投资与品牌路演演示文稿，证明为何 Bortle-1 暗夜酒店业态能够支撑超高 ADR 与全年科学驻留的声望。
- 基调：南天星光之下的建筑静谧——黑曜石般的夜色对比、温暖炉火般的木质克制，以及精准的天文制图。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 始终在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，以便 dist/index.html 加载相对路径的 ./assets/... 脚本和样式表（绝不使用绝对路径 /assets/...）。
  - 从 https://media.vibefather.ai/assets/fe383c71-40c4-4e80-9dee-bea935e1536b/ 下载全部 4 张托管真实摄影图版到 public/images/，并通过相对路径 ./images/... 引用。
  - 在 src/main.tsx 中导入 @fontsource/cormorant-garamond（500、600、700）、@fontsource/inter（400、500、600、700）和 @fontsource/jetbrains-mono（400、500、600）。
  - 在 1440x900 桌面端构建严格锁定 16:9 的演示视口，零垂直裁切，支持左/右方向键、Space、Home/End、幻灯片概览网格（'G'）、演讲者备注切换（'N'），并在 390x844 移动端提供干净的可垂直滑动的幻灯片堆栈。

## 变量
- [BRAND] — 暗夜天文台旅舍名称（默认：“Australis 48°S”）。虚构的巴塔哥尼亚天文旅游圣地
- [BRAND_SLUG] — 小写域名标识（默认：“australis48”）。用于投资者演示文稿的联系邮箱
- [LATITUDE] — 天文坐标与天空等级（默认：“48° 14′ S · 1,340m Andean Steppe · Bortle Class 1”）。主视觉坐标遥测行
- [RAISE_TARGET] — 融资标签（默认：“Hospitality Development SPV · $18.0M”）。投资演示文稿页眉徽章
- [SITE_NOTE] — 核心气候与客房存量规格（默认：“304 Clear Nights · 14 Cantilevered Pavilions”）。关键资产指标
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/patagonian-dark-sky-observatory-deck（默认：是；删除此行即可移除）

页面与区块下的文案按默认值撰写。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/patagonian-dark-sky-observatory-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
