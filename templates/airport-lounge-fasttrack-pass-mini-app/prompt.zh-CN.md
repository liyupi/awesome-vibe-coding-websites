> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 机场贵宾厅与快速通道小程序

请严格按照下方规范构建本网站。用你的自定义内容替换所有 [VARIABLES]，其余布局、配色、字体、动效与交互细节保持不变。

## 简介
面向 [BRAND] 在 [TERMINAL] 航站楼内运营的移动端优先机场 VIP 贵宾厅导览、淋浴套房排号、快速安检通道凭证与拉丝金属二维码入场小程序。在移动端视口（<=640px）中，界面 100% 满屏贴边呈现原生小程序体验，无外置边框且零横向溢出；在桌面端视口（>640px）中，则以暗调杂志级建筑视口框架搭配右侧交互式场景控制台呈现。

- 目标受众：国际常旅客、商务出行人士，以及需要实时贵宾厅上座率透视、便捷淋浴套房预约、快速安检省时评估与高质感电子会员卡体验的航空礼宾产品团队。
- 核心目标：让旅客按实时上座率与设施标签筛选航站楼贵宾厅、在矢量连廊图上查看前往登机口的步行时长、预约私人淋浴套房或静音睡眠舱并定制筹备服务、一键激活快速安检凭证，并出示拉丝金属质感二维码入场卡，所有操作完整持久化至 `localStorage`。
- 品牌语气：克制、静谧、从容且富于建筑秩序感——如同融合瑞士精密仪表清晰度的受邀制国际出发静谧圣殿。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 `vite.config.ts` 中设置 `base: './'` 与 `build.sourcemap: false`，确保所有静态资源通过相对路径加载且不生成 source map。
  - 在 `src/main.tsx` 中引入 `@fontsource/cormorant-garamond`（500、600、700）、`@fontsource/inter`（400、500、600）与 `@fontsource/jetbrains-mono`（400、500、600）。
  - 将航站楼元数据、登机口步行计时条、各贵宾厅实时上座率、套房平面图隔间、筹备偏好项、快速安检通道、会员信息与近期到访记录按区块集中维护在 `src/content.ts` 中。
  - 编写轻量级 Web Audio API 礼宾提示音工具（`src/sound.ts`），仅在用户首次交互后于核销入场或预约套房时播放温润柔和的双音铜管迎宾提示音，并配顶部可见静音/开启按钮。
  - 在基于 [BRAND] 派生的命名空间下，将当前选中贵宾厅、设施筛选、淋浴/静音舱预约、筹备选项、已激活快速安检凭证、随行宾客数与到访记录持久化至 `localStorage`，并在桌面端控制台提供一键重置演示状态按钮。
  - 全局遵循 `prefers-reduced-motion`，妥善降级金属流光扫掠、激光核销扫描线与底部抽屉滑入动效。

## 变量
- [BRAND] — 贵宾厅通行品牌名称（默认值：「云栖礼遇 SkyHaven」）。虚构的机场贵宾厅与快速通道会员品牌名。
- [TERMINAL] — 机场与航站楼名称（默认值：「北辰国际机场 · T3 航站楼」）。展示在顶栏的虚构国际机场与航站楼。
- [FLAGSHIP_LOUNGE] — 旗舰贵宾厅名称（默认值：「子午线云端露台」）。排在航站楼导览首位的旗舰休息室。
- [BOARDING_GATE] — 当前航班与登机口徽标（默认值：「SH-408 航班 · B14 登机口」）。用于计算步行时长的虚构航班号与登机口。
- [TIER_NAME] — 会员卡尊享等级（默认值：「黑曜私享卡」）。压印在拉丝金属二维码入场卡上的等级头衔。
- [GUEST_ALLOWANCE] — 免费携伴额度（默认值：「免费携伴 2 位宾客」）。展示在入场卡页的携伴特权标识。
- [CREDIT] — 在页脚保留一行小号 "Template by VibeFather" 链接指向 https://vibefather.ai/t/airport-lounge-fasttrack-pass-mini-app（默认值：yes；删除本行即可移除）

下方「页面与区块」中的示例文案按默认值撰写。若你替换了自定义变量值，请同步改写所有标题、段落、标签与文案，保持同等篇幅、语气与结构；布局、色彩、字体与动效保持如下规范不变。
请将全部文案、图标路径与链接集中维护在单一内容文件中（例如 `src/content.ts`），按区块键值索引，方便后续无需改动组件代码即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/airport-lounge-fasttrack-pass-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
