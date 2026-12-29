> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 共享办公会议室预约小程序

请严格按照以下规范构建该网站。将所有 [VARIABLES] 替换为你自己的业务数值，其余设计与架构细节保持不变。

## 简介
面向 [BRAND]（[BUILDING_WING]）打造的交互式移动优先共享办公流动工位、会议室预约与电子门禁钥匙小程序。在移动端（<=640px）下 100% 贴边全屏运行且零横向溢出，在桌面端（1440x900）下则呈现于带有实时办公空间场景控制台的瑞士建筑风移动视口展台之中。核心包含支持切换工位、静音电话亭与玻璃会议室的多楼层交互式建筑 SVG 平面图（配鼠尾草绿与暖琥珀实时空闲圆点）、半小时连续时段选择器、一键 NFC/QR 门禁脉冲开锁面板，以及访客 Wi-Fi 与访客电子通行证生成器。

- 目标受众：习惯在手机端快速预订安静工位、隔音电话亭与配备音视频设备会议室的常驻办公会员、到访团队及独立创作者。
- 核心目标：让会员在建筑级 SVG 平面图上一眼发现空闲空间、按透明积分制预订连续半小时时段、一键 NFC/QR 开启门禁，并通过 localStorage 持久化签发访客通行证。
- 风格基调：沉静、建筑感、克制精准的瑞士网格秩序，配以利落细线结构与称手的移动空间实用体验。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/archivo (OFL-1.1)、@fontsource/ibm-plex-sans (OFL-1.1)、@fontsource/ibm-plex-mono (OFL-1.1)
- 构建：`npm run build` → 输出纯静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 在 vite.config.ts 中设置 base: './' 与 build.sourcemap: false，确保静态 CDN 子路径部署解析准确且不输出 source map。
  - 在 src/main.tsx 中本地引入 @fontsource/archivo（600、700）、@fontsource/ibm-plex-sans（400、500、600、700）与 @fontsource/ibm-plex-mono（500、600），禁止使用任何外部字体链接。
  - 将全部品牌变量、多楼层建筑 SVG 房间/工位/静音亭多边形坐标、设备配置、半小时排期表、积分定价、门禁区域、Wi-Fi 凭据与预置访客通行证集中管理在 src/content.ts 中。
  - 使用基于品牌 slug 命名的 localStorage 键持久化会员积分余额、已确认的工位与会议室预约、NFC 开门日志与新签发访客通行证，并在桌面展台面板中提供「重置演示状态」按钮。
  - 实现与移动端底部 4 栏导航同步的 Hash 客户端路由（#/、#/book、#/key、#/passes），确保离线直接访问与各页面切换流畅无错。

## 变量
- [BRAND] — 共享办公品牌名（默认值：「中庭共作」）。虚构的建筑美学共享办公与灵活工作室品牌名称。
- [BUILDING_WING] — 楼栋与楼层标识（默认值：「东翼空间 · 3F–4F」）。显示在顶部建筑导航栏的简短楼栋与楼层信息。
- [PRIMARY_CTA] — 预约空间按钮文案（默认值：「预订时段」）。位于平面图选中空间详情卡的主行动按钮。
- [WIFI_SSID] — 会员 Wi-Fi 网络名（默认值：「Atrium-5G-Studio」）。显示在访客与网络页中的虚构办公空间 Wi-Fi 名称。
- [MEMBER_NAME] — 当前登录会员姓名（默认值：「林若汐」）。印制在电子门禁卡与访客通行证邀请人一栏的虚构会员姓名。
- [CREDIT] — 在页脚保留一行小号 "Template by VibeFather" 链接指向 https://vibefather.ai/t/coworking-meeting-room-booking-mini-app（默认保留；删除本行即可移除）

下方「页面与区块」中的示例文案均基于默认值编写。当你替换变量值时，请按相同长度、语气与结构重写全部标题、正文、标签与空间名称；布局、配色、字体与动效规范保持不变。
请将全部文案、图片路径与链接按区块键名集中存放在单个内容文件（如 `src/content.ts`）中，方便后续无需改动组件即可快速替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/coworking-meeting-room-booking-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
