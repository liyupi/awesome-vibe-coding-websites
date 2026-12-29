> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 城市交通枢纽行李寄存与智能柜预约小程序

请严格按照以下规范构建本网站。将其中的 [VARIABLES] 替换为你自己的值，其余布局、样式与交互保持不变。

## 简介
打造 [BRAND]——服务于 [CITY_DISTRICT]、以 [FEATURED_HUB] 为核心旗舰网点的移动优先城市交通枢纽行李寄存与智能储物柜预约小程序，标准登机箱格口每小时 [HOURLY_RATE]/小时起，内置最高 [INSURANCE_CAP] 行李保障。在 <=640px 移动端视口下以 100% 满屏原生小程序呈现、无任何多余外框；在桌面端（>640px）则以极简瑞士日光磨砂建筑感移动视口壳层搭配同步寄存订单总览侧栏呈现。核心流程涵盖带实时空柜坐标的交互式 SVG 矢量片区枢纽地图、配正视剖面 SVG 尺寸图解的登机箱与大号托运箱格口选择器、带单日封顶计费与保障徽章的实时按时计费仪表，以及一键开柜二维码通行证——全部状态持久化至 localStorage，零外部网络请求且全程零日历日期。

- 目标受众：在退房与乘车/乘船间隙寄存行李的城市短途旅客与通勤者、部署自助智能寄存柜的交通枢纽与商旅运营方，以及偏好瑞士极简磨砂风格的移动端 UI 开发者。
- 核心目标：让旅客在 45 秒内于清晰矢量地图找到最近有空柜的枢纽网点，按行李尺寸选定登机箱或大号箱格口，清晰核对按时计费与行李保障，并一键远程弹开已分配柜门。
- 语气风格：瑞士国际主义平面设计精度、通透日光磨砂玻璃质感、沉静建筑级交通导视清晰度、严谨等宽计费仪表与锐利瑞士交通朱红点缀。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/inter (OFL-1.1)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建命令：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 在 `vite.config.ts` 中设置 `base: './'` 与 `build: { sourcemap: false }`，确保相对静态资源路径正确解析且不生成 source maps。
  - 在 `src/main.tsx` 中引入 `@fontsource/space-grotesk`（500、600、700）、`@fontsource/inter`（400、500、600）与 `@fontsource/jetbrains-mono`（500、600、700），并在 `tailwind.config.ts` 中分别映射为 display、sans 与 mono。
  - 在 `src/content.ts` 中集中维护全部品牌变量（[BRAND]、[CITY_DISTRICT]、[FEATURED_HUB]、[HOURLY_RATE]、[INSURANCE_CAP]）、5 处带 SVG 地图坐标与各尺寸实时空柜数的虚构交通枢纽网点、3 档储物格口规格（登机箱、大号托运箱、超大装备柜，含厘米净尺寸与时租/日封顶价）、4 档相对存包时间窗及默认生效格口订单数据。
  - 将所选枢纽网点、当前筛选标签、格口尺寸与数量、寄存小时数（1–12 小时）、相对存包时段、升级贵重物品保障开关、生效寄存订单及电磁锁门状态（锁定/开启）按 [BRAND] 为键持久化至 localStorage。
  - 通过哈希路由（`#/map`、`#/sizes`、`#/meter`、`#/unlock`）同步 4 个核心视图，无哈希打开时默认平滑进入 `#/map`。

## 变量
- [BRAND] — 智能行李寄存柜品牌名（默认：「暂存格」）。虚构城市交通枢纽行李寄存与智能柜预约小程序品牌。
- [CITY_DISTRICT] — 主覆盖城市交通片区名（默认：「中心铁路枢纽区」）。显示在矢量地图顶栏的简短虚构片区名称。
- [FEATURED_HUB] — 默认预选旗舰寄存网点（默认：「中心高铁站 · B 换乘厅」）。首次打开默认高亮的枢纽智能柜网点。
- [HOURLY_RATE] — 登机箱格口基础时租价（默认：「¥15」）。标准登机箱智能柜每小时起始费率。
- [INSURANCE_CAP] — 基础含赠行李保障额度标（默认：「含 ¥10,000 保障」）。展示于枢纽卡片、计费仪表与开柜通行证上的标准保障徽章。
- [CREDIT] — 在页脚保留小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/luggage-storage-drop-locker-mini-app（默认：保留；删除此行可移除）

以下「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按相同长度、语气和结构改写每一处标题、段落、标签与图示；布局、配色、字体与动效严格保持不变。
请将全部文案、素材路径与链接集中存放在单个内容文件（如 `src/content.ts`）并按区块键名组织，便于后续替换内容而无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/luggage-storage-drop-locker-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
