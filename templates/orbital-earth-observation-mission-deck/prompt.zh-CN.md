> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 轨道对地观测任务演示模板

严格按照以下说明构建本网站。将 `[VARIABLES]` 替换为你自己的内容；其余所有规范保持不变。

## 简介
打造一套 10 页 16:9 深色航天编辑风对地观测与高光谱卫星任务演示文稿，以三张真实感轨道摄影与洁净室光学载荷摄影为核心视觉锚点，配备键盘/触控/网格总览导航、可折叠演讲者备注抽屉、交互式 SVG 轨道幅宽与重访周期探索页、高光谱波段对比分析页，以及横向 PDF 打印导出功能。

- 目标受众：硬科技风险投资合伙人、气候监测机构、海事与农业遥感数据买家，以及航天任务评审委员会。
- 目标：交付一套极具权威感与电影级质感的航天任务简报演示，将真实感航空航天摄影与动态轨道星座遥测数据融为一体。
- 语气与格调：航天测控中心级精密感——凝练克制、技术深厚、在深空黑曜底色上熠熠生辉，彻底摒弃俗套科幻浮夸风。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist` 输出静态文件。无后端、无服务端代码、无外部 API。
- 环境配置：
  - npm install

## 变量
- [BRAND] — 航天科技公司名称（默认：「微光轨道航天」）。虚构的对地观测卫星运营商
- [MISSION_NAME] — 任务代号名称（默认：「日球四号高光谱观测任务」）。旗舰卫星星座任务标题
- [CHIEF_ENGINEER] — 任务总工程师姓名与头衔（默认：「纳迪亚·奥卡福博士，任务系统总师」）。虚构的航天总师姓名与头衔
- [ORBIT_ALTITUDE] — 目标轨道壳层（默认：「540 km 太阳同步低地轨道」）。标称轨道高度与倾角
- [MISSION_PHASE] — 任务就绪阶段眉标（默认：「四号飞行星 · 关键设计评审」）。无具体年份的经典航天评审里程碑（不出现公历年份）
- [CREDIT] — 在页脚保留一处小巧的「Template by VibeFather」链接，指向 https://vibefather.ai/t/orbital-earth-observation-mission-deck（默认：是；删除此行即可移除）

「页面与区块」下的文案按上述默认值撰写。如果你的变量值不同，请相应重写所有标题、段落、标签与图片说明——保持相近长度、语气与结构；布局、色彩、字体与动效严格按规范保留。
将所有文案、图片路径与链接集中存放在同一内容文件中（例如 `src/content.ts`），按区块键值索引，方便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/orbital-earth-observation-mission-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
