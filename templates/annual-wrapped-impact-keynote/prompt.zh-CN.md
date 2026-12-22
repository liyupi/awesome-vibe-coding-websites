> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 年度回顾影响力主题演讲

请严格按照以下说明构建此网站。将其中的 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [BRAND] 打造的 12 页 16:9 交互式年度影响力回顾主题演讲，题为 [EDITION_LABEL]，聚焦 [HEADLINE_METRIC] 与来自 [HQ_CITY] 的年度主题「[TAGLINE]」。整体采用明朗的瑞士编辑部日光美学，在温润的画廊象牙白底面上以鲜明的国际钴蓝、日光万寿菊黄与信号珊瑚红编排色彩节奏，涵盖实时生成式彩色棱镜 Canvas 封面、交互式 Q1–Q4 季度势能与里程碑浏览器、交互式全球点阵遥测地图、实时下周期 ARR 增长情景规划器、细腻的可选开启 Web Audio 提示音，支持键盘/滑动/G 键总览网格/N 键讲稿计时器/F 键全屏控制，以及干净的每页一幅 16:9 横版 PDF 打印输出。

- 受众：共同回顾年度里程碑并展望下一周期蓝图的创始人、产品负责人、市场团队、董事会成员与客户。
- 目标：将枯燥的年度数据转化为令人难忘、易于分享的浏览器交互式主题演讲，兼具当代美术馆展览海报般的视觉张力，并可一键干净导出为 PDF。
- 语调：欢庆而立足数据、清澈、温暖、富有编辑质感与匠心——利落数字与人文手艺相得益彰。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态文件输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置：
  - 在 vite.config.ts 中设置 base: './' 与 build: { sourcemap: false }，确保所有打包资源在任意子目录下均能稳定加载。
  - 在 src/main.tsx 中直接导入 @fontsource/fraunces (500, 600, 700)、@fontsource/plus-jakarta-sans (400, 500, 600, 700) 和 @fontsource/jetbrains-mono (400, 500)——严禁引用远程字体 CDN。
  - 将全部 12 页幻灯片的文案、季度势能曲线、区域遥测数据、发布亮点、客户证言、下周期模拟器默认值、演讲者备注以及变量全部集中存放在 src/content.ts 中。
  - 在 src/audio.ts 中纯以 Web Audio API 编写细腻的可选五声音阶马林巴/风铃翻页提示音（严格仅在用户手势后启动，并由顶栏清晰的静音/开启音效按钮控制）。
  - 编写专用的 @media print 样式表，配置 @page { size: 16in 9in landscape; margin: 0; } 与 print-color-adjust: exact，打印时隐藏舞台控制栏与讲稿，使全部 12 页精准以每页一幅 16:9 幻灯片输出。
  - 确保每一页在 1440x900 桌面端 16:9 画幅内完整呈现、零裁切、无内部滚动条，同时在 390x844 移动端优雅适配为纵向排版且无横向溢出。

## 变量
- [BRAND] — 公司或工作室名称（默认值：「隼翼工坊」）。虚构的软件或创意公司名称
- [EDITION_LABEL] — 无年份辑号标签（默认值：「年度影响力 · 第 04 辑」）。不含硬编码日历日期的辑号标头
- [HEADLINE_METRIC] — 旗舰年度里程碑（默认值：「420 万活跃团队」）。展示于封面与总结页的核心指标
- [TAGLINE] — 编辑主题语（默认值：「疾驰之中不失匠心，以里程碑丈量每一步。」）。简短的封面副标题
- [HQ_CITY] — 总部城市（默认值：「苏黎世」）。展示于封面及封底版权页的城市署名
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/annual-wrapped-impact-keynote 的小号「Template by VibeFather」链接（默认：是；删除此行即可移除）

「页面与区块」中的文案均按默认值编写。如果你的变量值不同，请按相同长度、语调和结构重写每一处标题、段落、标签与图像说明。布局、配色、排版与动效保持原样。
请将所有文案、图像路径和链接集中在同一个内容文件（例如 `src/content.ts`）中并按区块索引，以便后续替换内容时无需修改组件。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/annual-wrapped-impact-keynote?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
