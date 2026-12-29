> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 洗车精洗预约小程序

严格按照以下规范构建本网站。请将 [VARIABLES] 替换为你自己的内容值，其余所有设计、布局与交互细节保持不变。

## 简介
面向位于 [CITY] 的精密汽车护理工坊 [BRAND] 打造的移动优先洗车、镀晶与上门精洗预约小程序。在移动端视口（<=640px）下以全屏贴边原生小程序形态呈现，零横向溢出；在桌面端（>640px）下以无品牌特征的极简建筑感移动设备视口框架居中展示，并在右侧搭配实时场景切换与交互演示控制台。

- 目标受众：需要快速预约洗车工位、查看按车型透明计价、实时追踪洗车工位遥测进度并刷码核销会员卡的车主、汽车精洗爱好者与本地汽美工坊经营者。
- 核心目标：让车主选择车身类型、对比精洗与镀晶套餐、预约工位时段、在交互式画布上实时查看工位镀晶疏水与施工进度，并出示支持 localStorage 状态持久化的电子洗车会员二维码。
- 视觉气质：工业级精密感、触觉反馈清晰、沉稳克制且零冗余——宛如为日常移动端预约量身定制的汽车仪表遥测面板。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API 请求。
- 配置要点：
  - 在 vite.config.ts 中设置 `base: './'` 与 `build.sourcemap: false`，确保全部打包资源走相对静态路径且不生成 Source Map。
  - 在 src/main.tsx 中直接引入 @fontsource/space-grotesk (500, 600, 700)、@fontsource/inter (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500, 600)。
  - 将所有品牌文案、工位元数据、车型档位、服务套餐、加购项目、时段列表、实时遥测步骤与会员卡档位集中写在 src/content.ts 中，修改变量即可一键重构全站文案。
  - 将预约记录、工位实时模拟阶段、当前选中车型、已存车库车辆与会员剩余次数持久化到以 [BRAND] 标识为命名空间的 localStorage 中，并在桌面端场景面板提供一键重置。
  - 编写利落的 CSS 弹簧过渡与 prefers-reduced-motion 媒体查询，自动关闭连续画布动画与过渡延迟。

## 变量
- [BRAND] — 汽美工坊品牌名（默认：「光湾精洗工坊」）。虚构洗车或汽车镀晶工坊名称。
- [CITY] — 门店商圈与城市（默认：「滨海港区·青岛」）。显示在工位顶栏的虚构商圈与城市名。
- [FLAGSHIP_TIER] — 招牌镀晶套餐名（默认：「9H 液态陶瓷护盾」）。顶级精洗或漆面镀晶服务名称。
- [PASS_NAME] — 会员洗车卡名称（默认：「黑曜尊享洗车卡」）。月度循环洗车会员卡名称。
- [BAY_COUNT] — 开放工位规模（默认：「6 座精密工位」）。显示在遥测条中的工位承载数。
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」并链接至 https://vibefather.ai/t/car-wash-detailing-booking-mini-app（默认：开启；删除本行即可移除）

以下「页面与区块」中的示例文案均基于默认值编写。当你替换变量值时，请按相同字数、语气与信息结构改写全部标题、说明、标签与视觉文案；布局、配色、字体与动效保持不变。
请将全部文案、资源路径与链接统一存放在单个内容文件（如 `src/content.ts`）中并按区块分键，方便后续不改组件即可快速换皮。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/car-wash-detailing-booking-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
