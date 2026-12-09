> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 年度回顾影响力主题演讲

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简报
一份充满活力的 12 页幻灯片、16:9 交互式年度回顾主题演讲，面向 [BRAND]，标题为 [EDITION_LABEL]，聚焦 [HEADLINE_METRIC] 以及来自 [HQ_CITY] 的主题“[TAGLINE]”。采用明亮的瑞士编辑风格日光设计，在温暖的画廊象牙色背景上，以醒目的国际钴蓝、太阳万寿菊黄和信号珊瑚色进行色彩编排，包含一个实时生成式色彩棱镜 Canvas 封面、一个交互式 Q1-Q4 季度动能与里程碑探索器、一个交互式全球点阵遥测地图、一个实时下一周期 ARR 增长情景规划器、微妙的可选启用 Web Audio 提示音、键盘/滑动/G-grid/N-notes-timer/F-fullscreen 控制，以及干净的每页 1 张幻灯片的横向 PDF 打印输出。

- 受众：创始人、产品负责人、营销团队、董事会成员和客户，共同庆祝年度里程碑并设定下一周期的目标。
- 目标：将枯燥的年度数字转化为一场令人难忘、可分享的交互式浏览器主题演讲，看起来像现代博物馆展览海报，并能干净地导出为 PDF。
- 基调：庆祝但以数据为根基、清晰、温暖、编辑感、高工艺——利落的数字与人文工艺相搭配。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/fraunces（OFL-1.1）、@fontsource/plus-jakarta-sans（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务端代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }，以便所有打包资源可从任意子目录可靠加载。
  - 直接在 src/main.tsx 中导入 @fontsource/fraunces（500、600、700）、@fontsource/plus-jakarta-sans（400、500、600、700）和 @fontsource/jetbrains-mono（400、500）——绝不引用远程字体 CDN。
  - 将所有 12 张幻灯片的文案、季度动量曲线、区域遥测、发货亮点、客户故事、下一周期模拟器默认值、演讲者备注和变量存储在 src/content.ts 中。
  - 完全在 src/audio.ts 中通过 Web Audio API 构建微妙的、可选启用的五声音阶马林巴/铃声幻灯片反馈音效（严格在用户手势时启动，由顶栏中清晰的静音/取消静音切换控制）。
  - 包含一个专用的 @media print 样式表，带有 @page { size: 16in 9in landscape; margin: 0; }、print-color-adjust: exact，隐藏舞台框架/备注，以便所有 12 张幻灯片每页一张 16:9 幻灯片干净打印。
  - 确保每张幻灯片都能干净地适配 1440x900 桌面 16:9 框架内，零裁剪或内部滚动条，并干净地适配 390x844 移动垂直布局，零水平溢出。

## 变量
- [BRAND] — 公司或工作室名称（默认："Kestrel Studio"）。虚构的软件或创意公司名称
- [EDITION_LABEL] — 永恒版标签（默认："Annual Impact · Vol. 04"）。不含硬编码日历日期的版本页眉
- [HEADLINE_METRIC] — 旗舰年度里程碑（默认："4.2M Active Teams"）。封面和摘要幻灯片上展示的主视觉指标
- [TAGLINE] — 编辑主题语（默认："Craft at velocity, measured in milestones."）。简短封面副标题
- [HQ_CITY] — 总部城市（默认："Zurich"）。封面和结尾版权页上展示的城市署名
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/annual-wrapped-impact-keynote（默认：是；删除此行即可移除）

页面与区块下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/annual-wrapped-impact-keynote?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
