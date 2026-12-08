> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 轨道地球观测任务演示文稿

完全按照以下描述构建此网站。将 [VARIABLES] 替换为您自己的值；其余内容保持不变。

## 简介
一个 10 页 16:9 深色航空航天编辑风格的 Earth observation & hyperspectral satellite mission 演示文稿，以三张轨道与洁净室光学照片为锚点，支持键盘/触摸/网格导航、可折叠的演讲者备注、一个交互式 SVG Orbital Swath & Revisit Cadence Explorer 幻灯片、一个 Hyperspectral Band Comparator 幻灯片，以及横向 PDF 打印导出。

- 受众：深科技风险投资合伙人、气候监测机构、海事与农业数据买家，以及航空航天任务评审委员会。
- 目标：交付一份权威、电影感的任务简报演示文稿，将真实的航空航天摄影与实时轨道星座遥测相结合。
- 基调：任务控制般的精准——克制、深度技术化、在深空黑曜石背景上熠熠生辉，且不落科幻俗套。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/space-grotesk（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist` 中的静态文件。无后端、无服务器代码、无外部 API。
- 安装：
  - npm install

## 变量
- [BRAND] — 航空航天公司名称（默认：“Vespera Orbital”）。虚构的地球观测卫星运营商
- [MISSION_NAME] — 任务代号（默认：“Heliosphere-04 Hyperspectral Mission”）。旗舰卫星星座任务名称
- [CHIEF_ENGINEER] — 任务首席工程师（默认：“Dr. Nadia Okafor, Mission Systems Lead”）。虚构的首席航空航天工程师姓名与头衔
- [ORBIT_ALTITUDE] — 目标轨道壳层（默认：“540 km Sun-Synchronous LEO”）。标称轨道高度与倾角
- [MISSION_PHASE] — 就绪阶段引导语（默认：“Flight Unit 04 · Critical Design Review”）。不标注具体年份的航空航天评审里程碑
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/orbital-earth-observation-mission-deck（默认：是；删除此行即可移除）

“页面与区块”下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接集中放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/orbital-earth-observation-mission-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
