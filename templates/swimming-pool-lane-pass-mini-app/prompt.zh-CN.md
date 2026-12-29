> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 泳池泳道预约与次卡小程序

请严格按照以下规范构建此网站。用你自己的业务内容替换 [VARIABLES] 中的变量默认值；其余视觉、布局与交互规范保持不变。

## 简介
为 [POOL_WING] 打造的泳馆品牌 [BRAND] 构建一款移动端优先的游泳馆泳道预约、实时水温与拥挤度监测、游泳记录及电子次卡小程序，内置实时 [WATER_TEMP] 水质清澈度遥测胶囊、涵盖慢/中/快速道的 8 泳道实时占用图解、触感 [PUNCH_PACK] 次卡打孔面板及智能 [LOCKER_CODE] 扫码入闸凭证。在 <=640px 视口下以无外框的沉浸式原生移动端铺满全屏；在桌面端（>640px）则呈现极简建筑风移动端互动展台与同步状态侧栏。所有泳道预约、次卡核销、更衣柜分配与个人游泳里程记录均持久化存于 localStorage，全程零外部网络请求。

- 目标受众：出发游泳前习惯查看泳道拥挤度与水温的日常长距离泳者、精品恒温泳馆运营者，以及专注健康运动场景的移动端产品团队。
- 核心目标：帮助泳者一眼掌握 8 条泳道的实时配速拥挤度与 27.5°C 水质清澈度、数秒锁定心仪泳道时段、记录每周游程与百米配速，并凭 10 次电子打卡与更衣柜二维码丝滑入场。
- 语气与风格：通透、日光感、充满运动节奏、沉静清晰——宛如清晨踏入波光粼粼的恒温室内泳池。

## 技术栈
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/outfit (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- Setup:
  - 在 vite.config.ts 中配置 base: './' 和 build: { sourcemap: false }，确保相对路径资源正常加载且不输出 source map。
  - 在 src/main.tsx 中引入 @fontsource/outfit (500, 600, 700)、@fontsource/inter (400, 500, 600) 和 @fontsource/jetbrains-mono (400, 500, 600)，并在 tailwind.config.ts 中映射为 display、sans 与 mono。
  - 将全部品牌变量、8 泳道实时状态（慢速/中速/快速分档、在池人数、目标 /100m 配速、泳道绕行方向与水深）、水质遥测指标（27.5°C 水温、99% 清澈度、pH 7.4、UV 紫外循环）、相对 45 分钟泳池时段、智能更衣柜区域、借用装备开关、10 次卡默认余次与示例游泳日志集中在 src/content.ts。
  - 将选中泳道、当前预约时段、分配更衣柜号、剩余次卡印章（默认 7/10 次）、更衣柜解锁状态与个人游泳历史持久化存储在以 [BRAND] 为命名空间的 localStorage 中。
  - 通过哈希路由（#/pool、#/book、#/log、#/pass）同步四大核心页面，无哈希打开时默认平滑落入 #/pool。

## 变量
- [BRAND] — 游泳俱乐部品牌名称（默认：「澄澜泳社」）。显示在顶栏、次卡钱包与桌面总览侧栏的虚构长距离游泳俱乐部名。
- [POOL_WING] — 泳池场馆区位与规格（默认：「东馆 · 50m 标准恒温池」）。显示在俱乐部名称下方与入场凭证上的虚构泳池场馆标注。
- [WATER_TEMP] — 实时泳池水温读数（默认：「27.5°C」）。呈现于顶部实时水质遥测胶囊中的目标恒温池水温。
- [PUNCH_PACK] — 10 次游泳套卡名称与定价（默认：「10 次自由畅游卡 (¥580)」）。展示在预约支付开关与电子次卡钱包中的套卡规格。
- [LOCKER_CODE] — 默认分配的智能更衣柜编号（默认：「智能柜 #B-114」）。绑定在入闸核销二维码上的虚构更衣柜编号。
- [CREDIT] — 在页脚保留一行小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/swimming-pool-lane-pass-mini-app（默认保留；删除本行即可移除）

以下「页面与区块」中的示例文案按变量默认值撰写。若替换为其他业务值，请按同等篇幅、语气与结构重写所有标题、标签与数据；布局、色彩、排版与动效保持不变。
请将全部文案、资源路径与链接集中维护在单一内容文件（如 `src/content.ts`）中并按区块组织，方便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/swimming-pool-lane-pass-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
