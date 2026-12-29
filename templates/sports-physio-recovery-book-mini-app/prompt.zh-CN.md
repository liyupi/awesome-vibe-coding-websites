> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 运动理疗与冷疗恢复预约小程序

请严格按照以下规范构建本网站。将其中的 [VARIABLES] 替换为你自己的值，其余布局、样式与交互保持不变。

## 简介
打造 [BRAND]——坐落于 [CLINIC_SUITE]、由主理康复师 [LEAD_CLINICIAN] 领衔的移动优先运动理疗、运动按摩与冰浴冷疗恢复预约小程序，提供 [SESSION_RATE] 标准 60 分钟单次理疗及实时 [CRYO_TEMP] 冷热交替恢复舱。在 <=640px 移动端视口下以 100% 满屏原生小程序呈现、无任何多余外框；在桌面端（>640px）则以极简临床磨砂移动视口展示框搭配同步康复接诊总览侧栏呈现。核心流程涵盖可切换正面/背面的交互式 SVG 人体肌群紧张图谱与酸痛度滑块、按所选紧张部位动态匹配的靶向理疗方案卡（深层筋膜放松 / 关节活动度 / 低温冰浴）、持证康复治疗师资质卡与相对预约时段，以及多节次恢复疗程包结账并生成电子签到通行证——全部状态持久化至 localStorage，零后端请求且全程零日历日期。

- 目标受众：预约针对性运动恢复的跑者、力量训练者与业余运动员、升级移动端初诊流程的运动康复诊所，以及偏好临床极简磨砂风格的 UI 开发者。
- 核心目标：让运动者在不到一分钟内于交互式人体解剖 SVG 图谱上标出精准紧张部位，匹配对应深层放松、活动度或冷疗课程与持证治疗师，并完成次卡疗程包核销下单。
- 语气风格：临床磨砂日光质感、瑞士极简运动医学精度、克制可信赖的医疗清晰度与锐利诊断视觉锚点。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建命令：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 在 `vite.config.ts` 中设置 `base: './'` 与 `build: { sourcemap: false }`，确保相对静态资源路径正确解析且不生成 source maps。
  - 在 `src/main.tsx` 中引入 `@fontsource/plus-jakarta-sans`（500、600、700、800）、`@fontsource/inter`（400、500、600）与 `@fontsource/jetbrains-mono`（500、600、700），并在 `tailwind.config.ts` 中分别映射为 display、sans 与 mono。
  - 在 `src/content.ts` 中集中维护全部品牌变量（[BRAND]、[CLINIC_SUITE]、[LEAD_CLINICIAN]、[SESSION_RATE]、[CRYO_TEMP]）、8 处带 SVG 热点坐标的正面/背面交互式人体解剖肌群区、5 套靶向康复方案（深层筋膜松解、关节活动度与 PNF 拉伸、冰浴冷热交替循环、拔罐与声波减压、赛后双效恢复）、4 位虚构持证运动康复治疗师及相对预约时段，以及 3 档恢复次卡疗程包。
  - 将所选人体图谱紧张区域与酸痛度分值（1–10）、当前正面/背面视图、所选靶向理疗方案、可选冰浴加购项、选定康复师与相对到店时段、恢复疗程包档位及已确认电子签到通行证按 [BRAND] 为键持久化至 localStorage。
  - 通过哈希路由（`#/bodymap`、`#/therapies`、`#/team`、`#/packs`）同步 4 个核心视图，无哈希打开时默认平滑进入 `#/bodymap`。

## 变量
- [BRAND] — 运动理疗恢复诊所品牌名（默认：「动衡运动康复」）。展示于顶栏与电子接诊通行证上的虚构运动理疗及恢复工作室品牌。
- [CLINIC_SUITE] — 诊所位置与楼层标识（默认：「北门运动医学馆 · 4F」）。显示在顶部导航与电子通行证上的简短虚构诊所区域标签。
- [LEAD_CLINICIAN] — 首席物理治疗师姓名（默认：「陈明雅 · DPT 首席康复师」）。展示于康复师团队页与桌面接诊侧栏中的虚构领衔治疗师。
- [SESSION_RATE] — 标准 60 分钟单次理疗价（默认：「¥580」）。展示于深层筋膜理疗卡与次卡省费计算器中的单次基准价。
- [CRYO_TEMP] — 冰浴冷疗舱实时温度标（默认：「3°C 冰浴舱」）。显示于顶部状态条与冷疗方案卡上的实时低温遥测标签。
- [CREDIT] — 在页脚保留小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/sports-physio-recovery-book-mini-app（默认：保留；删除此行可移除）

以下「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按相同长度、语气和结构改写每一处标题、段落、标签与图示；布局、配色、字体与动效严格保持不变。
请将全部文案、素材路径与链接集中存放在单个内容文件（如 `src/content.ts`）并按区块键名组织，便于后续替换内容而无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/sports-physio-recovery-book-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
