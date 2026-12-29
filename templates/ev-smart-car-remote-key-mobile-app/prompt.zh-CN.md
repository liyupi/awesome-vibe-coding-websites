> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 智能电动车远程车控与车钥匙移动端应用

严格按照以下规范构建本网站。请将方括号内的 [VARIABLES] 替换为你自己的内容，其余设计、布局、动效与工程要求保持不变。

## 简介
面向 [BRAND]（车型 [VEHICLE_MODEL]，车主 [DRIVER_NAME] 爱车昵称 [VEHICLE_NICKNAME]）打造的移动端优先智能电动车远程车控、双区座舱预温控、充电上限弧形旋钮与哨兵周界遥测伴侣应用。在手机端以满屏贴边原生形态运行，在桌面端则呈现于磨砂石墨展台视口框架中并附一键场景控制台。

- 目标受众：通过手机远程控制爱车的电动车车主，以及打造网联汽车移动端交互界面的车载 UX 团队与前端工程师。
- 核心目标：提供即刻响应的远程车控操作（锁车/解锁、前备箱、后备箱、闪灯、车窗透气）、双区座舱气流可视化预温控、交互式充电上限弧形拨盘与行程能耗遥测，以及哨兵周界告警动态——100% 在浏览器本地运行，零外部请求。
- 视觉与文案语气：精密机加工工业质感、克制沉稳的磨砂座舱操控、清晰等宽遥测数字；短促硬件标签，零营销废话。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/ibm-plex-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建命令：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build: { sourcemap: false }`，确保静态资源在任意相对路径下正常解析。
  - 在 `src/main.tsx` 中引入 `@fontsource/space-grotesk`（500、600、700）、`@fontsource/ibm-plex-sans`（400、500、600、700）与 `@fontsource/jetbrains-mono`（400、500、600）。
  - 将车辆参数、文案、初始遥测数据、充电预设、哨兵事件与行程能耗序列按区块集中存放在 `src/content.ts` 中，替换五个变量即可同步更新所有文案与里程单位换算。
  - 通过 `src/lib/storage.ts` 将门锁状态、前/后备箱与透气开关、双区温度、座椅加热、充电上限、充电状态、哨兵布防、已归档告警与音效静音状态持久化到 `localStorage`。
  - 通过 `src/lib/sound.ts` 基于 Web Audio API 在用户首次交互后纯代码合成细腻的机械继电器咔哒声、锁车双响提示与拨盘刻度音，默认静音并提供无障碍静音/开启切换。
  - 在 `src/index.css` 中配置 `@media (prefers-reduced-motion: reduce)` 规则，使 LED 扫光、座舱气流流线与雷达扫描环在减弱动态模式下干净收敛为静态指示。

## 变量
- [BRAND] — 智能电动车品牌名（默认：「伏特矩行」）。虚构电动整车品牌名（严禁使用真实车企）
- [VEHICLE_MODEL] — 车型与配置代号（默认：「VM-04 猎装 GT」）。虚构电动车车型代号与版本
- [VEHICLE_NICKNAME] — 车主自定义爱车昵称（默认：「黑曜行者」）。显示在座舱顶栏的爱车名称
- [DRIVER_NAME] — 主数字钥匙持有人姓名（默认：「周衍」）。虚构驾驶者档案姓名
- [DISTANCE_UNIT] — 里程单位（默认：「km」）。用于续航与能耗读数的 km 或 mi 单位
- [CREDIT] — 在页脚保留一行小巧的 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/ev-smart-car-remote-key-mobile-app（默认：保留；删除本行即可移除）

以下「页面与区块」中的示例文案按默认变量值撰写。如果你替换了变量值，请同步改写所有标题、段落、标签与配图说明，保持相近的长度、语气与结构；布局、色彩、字体与动效规范保持不变。
将所有文案、图片路径与链接集中存放在单个内容文件（例如 `src/content.ts`）中并按区块索引，方便后续只改内容不改组件。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/ev-smart-car-remote-key-mobile-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
