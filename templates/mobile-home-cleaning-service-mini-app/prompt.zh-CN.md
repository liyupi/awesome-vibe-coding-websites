> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 居家保洁预约小程序

严格按照以下规范构建本网站。请将 [VARIABLES] 替换为你自己的内容值，其余所有设计、布局与交互细节保持不变。

## 简介
面向服务 [SERVICE_ZONE] 的 [BRAND] 打造的移动优先家庭深度保洁与家电洗护预约、实时按小时计价器及分房间验收清单小程序。在移动端视口（<=640px）下以全屏贴边原生小程序形态呈现，零横向溢出；在桌面端（>640px）下以明亮磨砂建筑感移动视口框架居中展示，并在右侧搭配实时场景切换展示台。

- 目标受众：追求房间与家电洗护透明计价、持证保洁师甄选及分房验收清单实时追踪的公寓住户、忙碌家庭、民宿房东及环保家政服务运营者。
- 核心目标：让住户在交互式 SVG 户型平面图上配置居室数量与深度加购项、实时测算按小时费用与服务人数、挑选认证保洁师、预约相对上门时段，并勾选持久化至 localStorage 的实时分房清洁验收清单。
- 视觉气质：清透晨光、模块化、值得信赖且井然有序——宛如刚晒透阳光的洁净亚麻织物化身为顺手的掌心居家洗护助手。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API 请求。
- 配置要点：
  - 在 vite.config.ts 中设置 `base: './'` 与 `build.sourcemap: false`，确保所有静态资源走相对路径且不生成 Source Map。
  - 在 src/main.tsx 中直接引入 @fontsource/plus-jakarta-sans (500, 600, 700)、@fontsource/inter (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500, 600)。
  - 将全部服务文案、服务片区信息、保洁强度档位、居室计价标准、家电深度加购、认证保洁师档案、分房验收清单与常用住宅集中写在 src/content.ts 中，替换变量即可干净同步全站视图。
  - 将居室数量、已选加购项、指派保洁师、已确认订单、分房验收进度与常用住宅档案持久化到以 [BRAND] 为命名空间的 localStorage 中，并在桌面展示面板提供一键重置。
  - 采用半透明磨砂白瓷表面（backdrop-blur-md）与 1px 细腻描边，严格保证 WCAG AA 对比度，并全面支持 prefers-reduced-motion 优雅暂停连续画布微光。

## 变量
- [BRAND] — 居家保洁品牌名（默认：「净巢家护」）。虚构家庭深度保洁或居家洗护服务品牌名。
- [SERVICE_ZONE] — 服务片区与城市（默认：「城中与西区·成都」）。显示在顶栏的虚构服务商圈与城市名。
- [FLAGSHIP_PACKAGE] — 主打深度保洁档位名（默认：「全屋深度焕新」）。重点推荐的综合深度清洁服务档位名称。
- [ECO_STANDARD] — 环保洗护装备标准（默认：「植萃 HEPA 洁净套装」）。展示在信任条中的无毒环保洗剂与设备标准。
- [CREW_AVAILABILITY] — 当日可约服务团队数（默认：「8 支认证保洁组」）。显示在实时空档顶栏的服务承载规模。
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」并链接至 https://vibefather.ai/t/mobile-home-cleaning-service-mini-app（默认：开启；删除本行即可移除）

以下「页面与区块」中的示例文案均基于默认值编写。当你替换变量值时，请按相同字数、语气与信息结构改写全部标题、说明、标签与视觉文案；布局、配色、字体与动效保持不变。
请将全部文案、资源路径与链接统一存放在单个内容文件（如 `src/content.ts`）中并按区块分键，方便后续不改组件即可快速换皮。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/mobile-home-cleaning-service-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
