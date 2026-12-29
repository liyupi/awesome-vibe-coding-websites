> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 共享充电宝租借地图小程序

请严格按照下方规范构建本网站。用你的自定义内容替换所有 [VARIABLES]，其余布局、配色、字体、动效与交互细节保持不变。

## 简介
面向 [BRAND] 在 [DISTRICT] 区域运营的移动端优先城市共享充电宝机柜地图、扫码即刻弹舱与实时租借计费小程序。在移动端视口（<=640px）中，界面 100% 满屏贴边呈现原生小程序体验，无外置边框且零横向溢出；在桌面端视口（>640px）中，则以极简无品牌磨砂建筑级移动端视口框架搭配右侧交互式场景控制台呈现。

- 目标受众：城市通勤者、商旅出行人群、咖啡馆访客，以及需要快速网点查找、透明槽位余量展示、机柜弹舱动效反馈与就近归还匹配能力的共享出行产品团队。
- 核心目标：让用户在矢量街区地图上浏览周边充电宝机柜、查看 8 槽位实时电量状态、触发扫码与机械弹舱解锁动效、监控实时租借计时与费用表，并模拟将充电宝归还至就近空槽位，全部状态持久化至 localStorage。
- 品牌语气：清爽、通透、富于触感、可信且即时响应——如同专为单手拇指操作打造的高精度日光城市通勤工具。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 `vite.config.ts` 中设置 `base: './'` 与 `build.sourcemap: false`，确保所有静态资源通过相对路径加载且不生成 source map。
  - 在 `src/main.tsx` 中直接引入 `@fontsource/plus-jakarta-sans`（500、600、700）、`@fontsource/inter`（400、500、600）与 `@fontsource/jetbrains-mono`（400、500、600）。
  - 将全部品牌文案、街区道路、网点坐标、8 槽位机柜电池数组、计费规则、会员卡权益与虚构租借账单按区块集中存放在 `src/content.ts` 中。
  - 编写轻量级 Web Audio API 合成音效工具（`src/sound.ts`），仅在用户首次交互后触发细腻的机械锁扣滴答声与柔和解锁提示音，并由顶部可见静音/开启按钮控制。
  - 在基于 [BRAND] 派生的命名空间下，将当前选中网点、收藏网点、进行中租借状态与计时秒数、钱包余额、畅享卡剩余分钟数及已完成账单持久化至 `localStorage`，并在桌面端控制台提供一键重置演示状态按钮。
  - 全局遵循 `prefers-reduced-motion`，平滑降级弹性抽屉过渡并暂停环境定位脉冲动效。

## 变量
- [BRAND] — 机柜网络品牌名称（默认值：「闪充柜 VoltGo」）。虚构的共享充电宝网络品牌名。
- [DISTRICT] — 服务街区与城市（默认值：「滨江艺文区 · 杭州」）。显示在矢量地图顶栏的虚构城市片区。
- [PACK_CAPACITY] — 充电宝容量与快充规格（默认值：「10,000 mAh · 65W PD」）。印制在电池卡与机柜详情中的规格标签。
- [HOURLY_RATE] — 基础租借费率标签（默认值：「¥3.00 / 30 分钟」）。展示在网点卡片上的透明计费标准。
- [PASS_NAME] — 会员畅享卡名称（默认值：「闪充通勤卡」）。展示在会员页与解锁弹层中的免押金会员卡名。
- [KIOSK_COUNT] — 活跃网点数量（默认值：「28 座在线机柜」）。展示在顶部遥测条的网络覆盖摘要。
- [CREDIT] — 在页脚保留一行小号 "Template by VibeFather" 链接指向 https://vibefather.ai/t/shared-powerbank-rental-map-mini-app（默认值：yes；删除本行即可移除）

下方「页面与区块」中的示例文案按默认值撰写。若你替换了自定义变量值，请同步改写所有标题、段落、标签与文案，保持同等篇幅、语气与结构；布局、色彩、字体与动效保持如下规范不变。
请将全部文案、图标路径与链接集中维护在单一内容文件中（例如 `src/content.ts`），按区块键值索引，方便后续无需改动组件代码即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/shared-powerbank-rental-map-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
