> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 精品烘焙坊每日出炉预订小程序

请严格按照以下规范构建本网站。将 [VARIABLES] 替换为你自己的内容值，其余所有结构、样式与交互保持一致。

## 简介
为独立社区烘焙坊 [BRAND]（位于 [CITY_DISTRICT]，由主理烘焙师 [HEAD_BAKER] 领衔，主打 [SPECIALTY]）打造一款温润纸感、触感细腻的移动优先每日出炉预订小程序。顾客可浏览带有实时倒计时与动态余量标签的当日窑炉批次，在交互式礼盒工坊自由拼配 4 枚 / 6 枚 / 12 枚酥点礼盒，预约位于 [STREET_ADDRESS] 的错峰外带取餐时段，并获取持久化存储于 localStorage 的撕票式二维码取餐单。

- 目标受众：社区常客、晨间咖啡通勤族、周末早午餐主理人，以及希望在售罄前提前锁定限量批次酸种欧包与酥脆晨间维也纳酥点的精品烘焙爱好者。
- 核心目标：无需任何后端服务，让顾客在手机、平板或桌面端 60 秒内完成限量批次欧包抢订、自选酥点礼盒搭配与外带取餐时段锁定。
- 语气与气质：温润、富有纸面触感、从容克制的杂志编辑工艺美学——扎根于面粉与发酵的真实细节（含水率、低温发酵时长、石磨谷物、窑炉出炉时刻），摒弃企业腔套话与杂乱的外卖平台促销感。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：react (MIT)、react-dom (MIT)、lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 在 vite.config.ts 中配置 base: './' 与 build.sourcemap: false，确保静态资源在任意子路径下正确解析且不输出 source map。
  - 在 src/main.tsx 中本地引入 @fontsource/fraunces（字重 500、600、700 及 500-italic）、@fontsource/plus-jakarta-sans（400、500、600、700）与 @fontsource/jetbrains-mono（400、500、600）；禁止引入任何外部字体 CDN 链接。
  - 在 tailwind.config.js 中扩展烘焙语义色彩令牌（paper、buttercream、espresso、terracotta、ambercrust、sage、rye、linen）与触感弹性缓动工具类。
  - 将所有可编辑烘焙文案、变量默认值（[BRAND]、[CITY_DISTRICT]、[HEAD_BAKER]、[SPECIALTY]、[STREET_ADDRESS]）、窑炉出炉批次、12 款手工烘焙单品、礼盒自选口味、取餐时间窗口以及 1 份预置生效中的二维码取餐单全部集中于单文件 src/content.ts。
  - 在 App.tsx 中采用基于 hash 的客户端路由（#/、#/box、#/pickup、#/pass），未知路由回退至 #/，确保静态托管下的深链与刷新永不 404。
  - 将购物袋商品、定制酥点礼盒、所选取餐时段、补炉提醒订阅、历史及当前订单、音效静音状态统一持久化至 localStorage 的单命名空间键（bakery_preorder_state_v1），并提供安全 JSON 解析与一键重置演示数据能力。
  - 在 src/lib/sound.ts 实现轻量 Web Audio API 音效模块，纯代码使用振荡器与滤波噪声合成温润的木质/纸面机械轻响与下单确认和弦；严禁在首次用户交互前自动启动音频，并在顶栏提供清晰可见的静音切换按钮。
  - 在 src/lib/qr.ts 实现确定性 SVG 二维码矩阵生成器（21x21 或 25x25 标准定位符结构，依据 orderCode 与 pickupSlot 哈希生成确定性数据模块），让每张取餐单都能零外部依赖渲染锐利清晰的高对比度矢量二维码。
  - 将 3 张 VibeFather 生成的编辑级 WebP 摄影图下载至 public/images/，以相对路径引用（./images/hero-sourdough-spread.webp、./images/laminated-viennoiserie-tray.webp、./images/artisan-pastry-gift-box.webp），并在项目根目录 ASSETS.md 中记录来源与授权。

## 变量
- [BRAND] — 烘焙坊名称（默认：「酵香麦坊」）。展示于顶栏、侧边导航栏与二维码取餐单的虚构手工烘焙坊名称。
- [CITY_DISTRICT] — 所在街区与城市（默认：「上海安福路街区」）。展示于品牌标题下方及取餐指引中的所在社区。
- [HEAD_BAKER] — 主理烘焙师姓名（默认：「林知微」）。署名于每日窑炉批次笔记与烘焙师精选一键填充的虚构主理人姓名。
- [SPECIALTY] — 核心烘焙工艺方向（默认：「36 小时天然酵母酸种欧包与发酵黄油丹麦酥」）。简短精准地概括烘焙坊的面团与开酥特色。
- [STREET_ADDRESS] — 外带取餐窗地址（默认：「梧桐里 148 号 · B 号外带取餐窗」）。展示于取餐卡片与取餐票据的虚构街道门牌与取餐窗。
- [CREDIT] — 在页脚保留一行小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/boutique-bakery-pre-order-mini-app（默认：开启；删除本行即可移除）

以下「页面与区块」中的示例文案按默认值撰写。当你更换变量值时，请同步改写每一处标题、段落、标签与配图描述，保持相同的字数体量、语气与结构；布局、配色、字体与动效保持不变。
请将全部文案、图片路径与链接集中保存在单一内容文件中（例如 `src/content.ts`），按区块分键管理，方便后续不改组件即可快速换皮。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/boutique-bakery-pre-order-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
