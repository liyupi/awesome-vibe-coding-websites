> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 宠物医院预约与远程分诊小程序

请严格按照以下规范构建此网站。用你自己的业务内容替换 [VARIABLES] 中的变量默认值；其余视觉、布局与交互规范保持不变。

## 简介
为覆盖 [SERVICE_AREA] 的宠物医疗与远程分诊品牌 [BRAND] 构建一款移动端优先的宠物医院预约、宠物症状紧急程度分诊清单与 24/7 执业兽医视频问诊小程序，支持直连 [ER_CLINIC] 急诊导航、由 [LEAD_VET] 领衔的值班照护团队，以及公开透明的 [CONSULT_FEE] 视频分诊服务。在 <=640px 视口下以无外框的沉浸式原生移动端铺满全屏；在桌面端（>640px）则呈现极简建筑风移动端互动展台与同步状态侧栏。核心流程包括：动态症状紧急度分诊引擎、多宠物体重与用药剂量计算卡、最近 24/7 急诊宠物医院距离徽章与矢量地图预约，以及即时 24/7 兽医视频候诊室——全部状态存于 localStorage，全程零外部网络请求。

- 目标受众：在家面对宠物突发症状的犬猫主人、提供非工作时间远程分诊的社区宠物医院，以及打造温暖宠物健康产品的数字医疗团队。
- 核心目标：帮助宠主在 1 分钟内冷静评估症状紧急程度、核对按体重换算的日常护理剂量、查看最近 24/7 急诊医院距离、一键进入在线视频问诊队列或锁定门店号源。
- 语气与风格：温暖、沉静、专业临床可信、富有同理心，在焦虑时刻依然一目了然、绝无制造恐慌的杂乱感。

## 技术栈
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- Setup:
  - 在 vite.config.ts 中配置 base: './' 和 build: { sourcemap: false }，确保相对路径资源正常加载且不输出 source map。
  - 在 src/main.tsx 中引入 @fontsource/plus-jakarta-sans (500, 600, 700)、@fontsource/inter (400, 500, 600) 和 @fontsource/jetbrains-mono (400, 500, 600)，并在 tailwind.config.ts 中分别映射为 display、sans 与 mono。
  - 将全部品牌变量、多宠物档案（含体重 kg、物种、品种、年龄阶段标签、过敏标注及按体重动态换算的日常护理剂量公式）、分类症状分诊规则与紧急度权重、值班兽医、周边诊所矢量地图坐标及快捷问诊回复集中在 src/content.ts。
  - 将当前选中宠物、调整后的体重、勾选症状、每日用药打卡、在线视频队列状态、问诊聊天记录及已预约诊所号源持久化存储在以 [BRAND] 为命名空间的 localStorage 中。
  - 通过哈希路由（#/triage、#/pets、#/consult、#/clinics）同步四大核心页面，无哈希打开时默认平滑落入 #/triage。

## 变量
- [BRAND] — 宠物远程医疗品牌名称（默认：「暖爪兽医」）。显示在顶栏与诊疗摘要中的虚构宠物诊所与远程分诊品牌。
- [SERVICE_AREA] — 本地服务社区（默认：「溪畔与雪松公园片区」）。显示在顶部位置栏与诊所距离地图的虚构片区名称。
- [ER_CLINIC] — 最近 24/7 宠物急诊中心（默认：「溪畔 24/7 宠物急诊中心」）。显示在急诊距离徽章与地图导航中的虚构急诊动物医院名称。
- [LEAD_VET] — 在线值班主治兽医（默认：「林舒仪 执业兽医师 (DVM)」）。显示在 24/7 视频问诊大厅与问诊对话中的虚构执业兽医。
- [CONSULT_FEE] — 远程分诊定价标签（默认：「¥69 视频分诊」）。显示在问诊候诊卡上的透明标价。
- [CREDIT] — 在页脚保留一行小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/veterinary-telehealth-triage-mini-app（默认保留；删除本行即可移除）

以下「页面与区块」中的示例文案按变量默认值撰写。若替换为其他业务值，请按同等篇幅、语气与结构重写所有标题、标签与数据；布局、色彩、排版与动效保持不变。
请将全部文案、资源路径与链接集中维护在单一内容文件（如 `src/content.ts`）中并按区块组织，方便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/veterinary-telehealth-triage-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
