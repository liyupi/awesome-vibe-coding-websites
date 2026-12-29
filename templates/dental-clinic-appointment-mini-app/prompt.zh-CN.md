> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 口腔诊所预约小程序

严格按照以下规范构建本网站。请将 [VARIABLES] 替换为你自己的内容值，其余所有设计、布局与交互细节保持不变。

## 简介
面向位于 [CLINIC_BRANCH] 的 [BRAND] 打造的移动优先牙科与隐形正畸诊所预约、牙位图分诊及口腔护理时间轴小程序。在移动端视口（<=640px）下以全屏贴边原生小程序形态呈现，零横向溢出；在桌面端（>640px）下以明亮磨砂建筑感移动视口框架居中展示，并在右侧搭配实时场景切换控制面板。

- 目标受众：需要低焦虑移动端预约、可视化牙位分诊与无接触刷码报到的口腔患者、隐形牙套佩戴者、管理全家口腔检查的家庭用户及现代化牙科诊所运营者。
- 核心目标：让患者在交互式 SVG 牙弓图上点选具体牙齿标记症状、挑选护理套餐与医生时段、追踪每日隐形牙套佩戴时长与连胜天数，并通过持久化至 localStorage 的无接触 SVG 二维码卡片完成到院签到。
- 视觉气质：沉静通透、专业克制而令人安心、零冗余且沐浴在柔光日光之中——宛如一座洁净陶瓷质感建筑诊所化身为随身口腔护理助手。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API 请求。
- 配置要点：
  - 在 vite.config.ts 中设置 `base: './'` 与 `build.sourcemap: false`，确保全部静态资源走相对路径且不生成 Source Map。
  - 在 src/main.tsx 中直接引入 @fontsource/plus-jakarta-sans (500, 600, 700)、@fontsource/inter (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500, 600)。
  - 将全部诊所文案、分院信息、牙位图元数据、症状标签、护理套餐、医生资料、预约时段、隐形牙套里程碑与家庭档案集中写在 src/content.ts 中，替换变量即可干净同步全部视图。
  - 将已选牙位症状、已确认预约、牙套佩戴计时与补录时长、到院签到状态及家庭档案持久化到以 [BRAND] 为命名空间的 localStorage 中，并在桌面展示面板提供一键重置。
  - 采用克制的磨砂玻璃半透明层（backdrop-blur-md）并确保正文满足 WCAG AA 对比度，同时完整支持 prefers-reduced-motion 优雅暂停连续画布动效。

## 变量
- [BRAND] — 口腔诊所品牌名（默认：「晴微笑口腔」）。虚构牙科或隐形正畸诊所名称。
- [CLINIC_BRANCH] — 诊所商圈与城市（默认：「海湾院区·杭州」）。显示在顶栏的虚构院区商圈与城市名。
- [SIGNATURE_CARE] — 招牌正畸或护理项目（默认：「隐适清 3D 光学口扫」）。预约列表中重点推荐的核心诊疗套餐。
- [PASS_LABEL] — 电子报到通行卡名（默认：「护齿微笑通行卡」）。印在无接触电子报到卡片上的名称。
- [ROOM_CAPACITY] — 诊室规模容量（默认：「5 间独立诊室」）。显示在实时空余诊室顶栏的容量标识。
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」并链接至 https://vibefather.ai/t/dental-clinic-appointment-mini-app（默认：开启；删除本行即可移除）

以下「页面与区块」中的示例文案均基于默认值编写。当你替换变量值时，请按相同字数、语气与信息结构改写全部标题、说明、标签与视觉文案；布局、配色、字体与动效保持不变。
请将全部文案、资源路径与链接统一存放在单个内容文件（如 `src/content.ts`）中并按区块分键，方便后续不改组件即可快速换皮。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/dental-clinic-appointment-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
