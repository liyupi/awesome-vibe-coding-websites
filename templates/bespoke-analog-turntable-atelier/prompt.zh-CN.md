> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 定制模拟黑胶唱机工坊

严格按照以下规范构建此网站。请将 [VARIABLES] 替换为你自己的内容，其余设计与结构保持不变。

## 简介
专为位于 [WORKSHOP_CITY] 的虚构整块石板与磷青铜参考级黑胶唱机工坊 [BRAND] 打造的建筑感工业奢华精密模拟专著式官网。首屏开启于阳光洒满的暖调洞石与胡桃木格栅聆听室，以雕塑感哑光深石板与拉丝磷青铜皮带驱动黑胶唱机配钛合金唱臂为主视觉（./images/hero-slate-bronze-turntable.webp），左侧保留纯粹的暖洞石灰泥负空间，承托 Cormorant Garamond / DM Sans 与 JetBrains Mono 排版、转盘质量参数以及直达「交互式循迹几何工作室」和「规格档案抽屉」的主按钮。整站顺畅串联：标志性交互式「转盘惯量与唱臂循迹几何工作室」（自由选配底座架构：整块石板与磷青铜 / 复合层压与铝合金 / 双唱臂参考级底座，唱臂有效长度：9 英寸万向节 / 10.5 英寸油阻尼 / 12 英寸广播监听级，以及唱头顺服度：低顺服度动圈 MC / 中顺服度参考级，实时绘制双 SVG 模拟工程可视化图表：(1) 60mm–146mm 纹槽半径区间的 Baerwald 零误差点循迹误差曲线 deg/mm，以及 (2) 唱臂-唱头系统谐振峰 Hz 与转盘转动惯量 kg·cm²，同时联动更新整机质量 kg、抖晃率 % 与定制估价，并支持「保存唱机方案至档案」持久化到 localStorage）、三幅参考工程与聆听室典藏档案（胡桃木格栅声学聆听室、钛合金万向节轴承与磷青铜配重锤、CNC 精车唱片镇与石板底座）、轴承研磨与微纹工艺规程（./images/bronze-platter-bearing-spindle.webp 与 ./images/stylus-vinyl-microgrooves-macro.webp），以及私享聆听室与定制委托服务台。

- 目标受众：参考级模拟发烧友、工业设计藏家、建筑声学聆听室设计师及母带后期工程师。
- 核心目标：礼赞亚微米流体动压磷青铜轴承、高惯量转盘的极致宁静，以及经数学严格校验的唱臂循迹几何校准，并将访客转化为私享试听与定制唱机委托客户。
- 语气风格：精准、静谧、磐石厚重、触感细腻——瑞士与日本制表级精密机加工与沉静建筑声学的交汇。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/dm-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 生成静态文件。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中引入 @fontsource/cormorant-garamond (400, 500, 600)、@fontsource/dm-sans (400, 500, 600) 和 @fontsource/jetbrains-mono (400, 500)。
  - 将全部品牌变量、3 种底座架构、3 种唱臂长度及其 SVG Baerwald 循迹误差曲线（60mm-146mm）与谐振曲线（Hz）、2 种唱头顺服度、3 组参考典藏图版及 4 道精密加工工序集中存放在 src/content.ts 中。
  - 将全部 6 张生成的摄影作品下载至 public/images/，并通过 ./images/<file> 引用。

## 变量
- [BRAND] — 唱机工坊名称（默认值：「磐座与衡臂」）。虚构精密模拟黑胶唱机工程工坊名称
- [WORKSHOP_CITY] — 精密加工工坊城市（默认值：「温特图尔与长野」）。虚构的瑞士与日本精密工坊所在城市
- [HERO_HEADLINE] — 首屏主标题（默认值：「整块石板与磷青铜精雕，归于静谧无声的旋转恒定。」）。精准沉静的模拟唱机主标语
- [DECK_BASE] — 参考级唱机起售价（默认值：「¥128,000」）。定制模拟黑胶唱机的起步制作价格
- [WORKSHOP_EMAIL] — 聆听室预约邮箱（默认值：「bench@plinthgimbal.example」）。虚构的模拟唱机工坊联系邮箱
- [CREDIT] — 在页脚保留小号「Template by VibeFather」链接并指向 https://vibefather.ai/t/bespoke-analog-turntable-atelier（默认：yes；删除此行即可移除）

下方「页面与区块」中的文案均基于默认值撰写。若你的变量值不同，请相应重写所有标题、段落、标签与视觉内容，保持相近的字数、语气和结构；布局、色彩、字体与动效则保持规范不变。
请将所有文案、图片路径和链接统一集中存放在一个内容文件中（例如 `src/content.ts`），按区块键名组织，以便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/bespoke-analog-turntable-atelier?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
