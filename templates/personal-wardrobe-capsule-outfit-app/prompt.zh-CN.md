> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 个人极简胶囊衣橱穿搭应用

请严格按照以下规范构建该网站。将 [VARIABLES] 替换为你自己的值；其余设计、结构与交互保持不变。

## 简介
构建 [BRAND]，一款静奢极简风格的胶囊衣橱管理、三槽位混搭造型画册工坊、单次穿着成本（ROI）追踪与智能旅行打包胶囊 Web 应用。用户可在外套、上装、裤装、鞋履与配饰五大品类中浏览筛选预置的 18 件精选单品，一键记录穿着次数，在搭配造型时通过自动色彩和谐度仪实时评估色系与冷暖色调平衡，按单次穿着成本查看衣橱价值排行，并生成可持久化保存至 localStorage 的多日互通旅行打包清单。

- 目标受众：注重克制审美的职场人士、极简穿搭实践者、造型顾问与高频差旅人士，希望在手机、平板与桌面端拥有一款沉静编辑感的胶囊衣橱助手。
- 产品目标：交付一款开箱即用、预填充真实单品的编辑感移动优先 PWA——以影棚平拍大片定调首屏视觉，全站所有单次穿着成本与总穿着次数共享唯一数据源实时联动，让日常穿搭混搭既具手感又一目了然。
- 语气与质感：静奢、建筑秩序感、杂志编辑感、温润且克制——仿佛印制在哑光洞石暖纸上的哥本哈根剪裁造型册，配以精致的服装工艺标注。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态文件输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 vite.config.ts 中设置 base: './' 与 build.sourcemap: false，确保静态资源与 public/images/*.webp 在任意子路径下稳定加载且不生成 source map。
  - 在 src/main.tsx 中引入 @fontsource/cormorant-garamond (500, 600, 700)、@fontsource/plus-jakarta-sans (400, 500, 600, 700) 与 @fontsource/jetbrains-mono (400, 500, 600)，并在 tailwind.config.js 中映射 font-display、font-sans 与 font-mono。
  - 将 3 张生成的影棚平拍 WebP 照片下载至 public/images/（flatlay-outerwear-look.webp、flatlay-linen-capsule.webp、flatlay-travel-edit.webp），通过相对路径 './images/...' 本地引用且严禁外链，并完整登记在 ASSETS.md 中。
  - 将全部品牌变量（[BRAND]、[BRAND_SLUG]、[TAGLINE]、[CURRENCY_SYMBOL]、[TARGET_CPW]）、18 件精选初始单品、3 套编辑造型画册、旅行打包预设与界面文案统一收拢在清晰的 src/content.ts 文件中。
  - 在 src/lib/harmony.ts 中实现确定性的 HSL/RGB 色彩和谐度算法，使造型画册工坊能够依据任意单品组合真实计算中性基底占比、冷暖色调凝聚力、明度对比跨度与配色流派名称。
  - 在 src/storage/wardrobeStore.ts 中实现基于 `${BRAND_SLUG}_wardrobe_v1` 键名的 localStorage 持久化存储，内置防御性解析兜底、唯一数据源派生指标（衣橱总值、平均单次穿着成本、总穿着次数、品类分布）以及一键重置辅助方法。
  - 采用基于 hash 的视图路由（#/、#/lookbook、#/value、#/packing）并与 window.location.hash 保持同步，确保静态文件部署下直达链接与浏览器历史记录顺畅工作。

## 变量
- [BRAND] — 应用名称（默认值：「素裁衣橱」）。展示在导航侧栏、移动端顶栏与文档标题中的简短虚构编辑感衣橱应用名。
- [BRAND_SLUG] — 存储标识（默认值：「atelier-closet」）。用于 localStorage 键名与复制打包清单标题的小写连字符标识符。
- [TAGLINE] — 编辑副标题（默认值：「精简件数，调和色度，以穿着次数丈量价值」）。展示在品牌徽标下方的静奢格言。
- [CURRENCY_SYMBOL] — 货币符号（默认值：「¥」）。用于单品购入价格与单次穿着成本统计的货币符号（如 $、€、£、¥）。
- [TARGET_CPW] — 目标单次穿着成本（默认值：「10」）。用于 ROI 进度条与衣橱排行榜的默认目标单次穿着成本基准。
- [CREDIT] — 在页脚保留一行小巧的 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/personal-wardrobe-capsule-outfit-app（默认保留；删除本行即可移除）

以下「页面与区块」中的示例文案按默认值撰写。若你修改了变量值，请同步改写所有标题、段落、标签与图示说明，保持同等篇幅、语气与信息结构；布局、配色、字体与动效规范保持不变。
请将全部文案、素材路径与链接集中保存在单一内容文件中（例如 `src/content.ts`），按区块键名组织，方便日后无需改动组件即可快速替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/personal-wardrobe-capsule-outfit-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
