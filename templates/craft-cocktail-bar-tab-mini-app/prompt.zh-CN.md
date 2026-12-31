> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 精酿鸡尾酒吧桌边点单与分账小程序

请严格按照以下规范构建本网站。将 [VARIABLES] 替换为你自己的内容，其余设计、交互与工程细节保持一致。

## 简介
面向 [CITY] 的 [BRAND] 打造的暗黑奢华风隐秘精酿鸡尾酒吧桌边点单、2D 交互式风味罗盘推荐与多人共享分账小程序。采用原生三断点响应式架构（768px 以下为移动端毛玻璃底部标签栏与上滑调酒师定制抽屉；768px 及以上为平板/桌面端左侧导航栏与常驻实时桌台账单抽屉——绝不套用假手机边框）。核心亮点包括可拖拽的 2D 烈酒 × 风味罗盘（烟熏 / 草本 / 柑橘 / 烈酒主导）、100% 代码绘制的多图层自定义 SVG 酒杯剪影插画（动态呈现冰块与饰物状态）、调酒师定制面板（手工冰球、雪松烟熏罩、无酒精植物风味替换）、实时桌台点单制作队列，以及支持 `localStorage` 本地持久化的多人分账与即刻结账小票。

- 目标受众：落座精品隐秘酒吧的鸡尾酒爱好者、希望轻松 AA 或按座分账的聚会酒客，以及计划上线暗黑奢华桌边点单 Web 应用的餐饮主理人与开发者。
- 核心目标：帮助落座宾客通过 2D 交互风味罗盘找到契合味蕾的特调酒饮，自由定制冰块、酒精度与香气收尾，一键下单至吧台制作队列，并无缝完成多人共享桌台分账与结账。
- 语气风格：克制沉静、充满药房炼金感与从容奢华的待客之道——精准的感官风味品鉴词与简洁的调酒工艺术语，温暖得体，杜绝浮夸行话。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build.sourcemap: false`，确保所有静态资源在任意子路径下正确加载。
  - 在 `src/main.tsx` 中引入 `@fontsource/cormorant-garamond`（500、600、700）、`@fontsource/plus-jakarta-sans`（400、500、600、700）与 `@fontsource/jetbrains-mono`（400、500、600）。
  - 在 `tailwind.config.ts` 中配置定制药房色调令牌、字体族（serif: Cormorant Garamond、sans: Plus Jakarta Sans、mono: JetBrains Mono）以及赤铜与苦艾翡翠环境光阴影。
  - 将全部品牌变量、10 款原创特调鸡尾酒（含 2D 罗盘坐标、杯型、酒液渐变色值、装饰规范与四维风味分值）、3 款无酒精植物特调、4 款深夜佐酒小食、加料定价、品鉴套装以及默认预置的桌台座位与轮次数据统一集中于 `src/content.ts` 单文件。
  - 在 `src/lib/storage.ts` 中使用带版本号的 `localStorage` 键名（`nocturne_tab_state_v1`）持久化当前座位、未发单草稿轮次、已下单制作队列、桌台呼叫服务、小费比例、分账模式与已结清座位 ID，并做好安全 JSON 降级，保证首次打开即呈现充实的预置桌台实况。
  - 在 `src/lib/sound.ts` 中使用 Web Audio API 纯代码合成可选的触感微音效（清脆水晶碰杯声、罗盘刻度轻嗒声、温润黄铜确认和弦），严格在用户首次交互后解锁，并由顶栏显眼的静音/开启按钮控制（默认静音）。
  - 使用基于 Hash 的前端路由（`#/compass`、`#/menu`、`#/queue`、`#/tab`），默认回退至 `#/compass`，确保直接打开 `index.html` 或在任意路由刷新都一致可用。
  - 专为结账小票视图编写整洁的 `@media print` 打印样式，点击「打印 / 保存小票」即可输出高对比度黑白分项账单。

## 变量
- [BRAND] — 鸡尾酒吧品牌名（默认：「夜曲药房酒廊」）。虚构隐秘酒吧或鸡尾酒廊名称，用于导航徽章、页面标题与结账小票抬头。
- [CITY] — 所在街区与城市（默认：「上海·安福路静谧街区」）。显示在位置徽标、场馆信息抽屉与小票抬头。
- [TABLE_LABEL] — 当前入座桌号标签（默认：「04 号丝绒角落卡座」）。显示在顶部桌台状态胶囊、点单队列标题与账单抬头。
- [TAGLINE] — 酒吧主旨标语（默认：「特调烈酒炼金、交互风味罗盘与从容桌台分账」）。展示在首屏标题下方的一句话定位。
- [ADDRESS] — 地下酒廊地址（默认：「安福里 118 号地下酒窖 B 侧门」）。虚构街道地址，用于桌面左侧栏底部与分项结账小票。
- [CREDIT] — 在页脚保留一行小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/craft-cocktail-bar-tab-mini-app（默认保留；删除此行即可移除）

以下「页面与区块」中的示例文案按默认值编写。若你的变量值不同，请按相同长度、语气与结构重写全部标题、段落、标签与画面说明；布局、配色、字体与动效规范保持不变。
请将全部文案、资源路径与链接集中维护在单一内容文件（例如 `src/content.ts`）并按区块键名组织，方便后续无需改动组件即可快速替换。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/craft-cocktail-bar-tab-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
