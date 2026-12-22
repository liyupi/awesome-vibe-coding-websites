---
name: "产品更新日志页"
name_en: "Product Changelog Page"
colors:
  warm_white: "#FBFAF7"
  panel: "#FFFFFF"
  line: "#E5E1D8"
  ink: "#1F211C"
  soft_ink: "#5F6258"
  violet: "#6D5BD0"
  violet_deep: "#54469F"
  violet_mist: "#EDEAF9"
  feature: "#2F7D5B"
  improvement: "#3E6B9E"
  fix: "#B0812A"
  breaking: "#B4443C"
  good: "#3E7A52"
typography:
  display_page_title_entry_titles_dm_serif_display_notes_with_personality_serif: { family: "DM Serif Display", weights: [400] }
  text_and_ui_standfirsts_changes_chips_buttons_inter: { family: "Inter", weights: [400, 500, 600] }
  mono_version_chips_anchor_ids_the_feed_chip_shortcut_notes: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "8px 基准单位。阅读单栏最大宽度 760px 居中，左右内边距 32px（视口小于 640px 时为 20px）。时间轴：左侧 12px 处绘制 1px 细线轨道并嵌条目圆点；各条更新间距 56px；所有条目均开放排布（不套卡片框），仅以极细线勾勒秩序。字号层级：页面标题 34px DM Serif；条目标题 22px DM Serif；导语 15.5px Inter 400 / 行高 1.6 柔墨灰；变更列表 15px / 行高 1.65 墨黑无序列表（项距 6px）；版本胶囊等宽 13px，1px 鸢尾紫边框配纯白底；类型标签 11px 大写 600 字距 0.08em，置于对应色 12% 浅底上；计数 13px 等宽柔墨灰。按钮高 44px，Inter 600 13.5px，主按钮鸢尾紫底配白字。输入框高 44px，纯白底、1px 细线边框，聚焦时鸢尾紫边框加 2px 外扩焦点环。全局焦点态：2px 鸢尾紫轮廓，偏移 3px。"
radius: "标签、按钮、输入框与面板 8px；版本胶囊与订阅源胶囊 999px。"
---

# 产品更新日志页 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **暖纸白** `#FBFAF7` — 全站页面背景。
- **面板纯白** `#FFFFFF` — 订阅面板、胶囊悬停底色。
- **细线灰米** `#E5E1D8` — 1px 极细线：时间轴轨道、卡片边框、分隔线。
- **墨黑** `#1F211C` — 标题、正文与图标。
- **柔墨灰** `#5F6258` — 导语、计数、图注与附注。
- **鸢尾紫** `#6D5BD0` — 唯一主强调色：版本胶囊边框与文字、锚点、链接、主按钮、焦点环与激活筛选填充。
- **深鸢尾紫** `#54469F` — 悬停与按下状态。
- **浅紫雾** `#EDEAF9` — 激活胶囊底色、标签底色与条目悬停微光。
- **新功能绿** `#2F7D5B` — 「新功能（feature）」标签色。
- **优化蓝** `#3E6B9E` — 「优化（improvement）」标签色。
- **修复琥珀** `#B0812A` — 「修复（fix）」标签色。
- **破坏性变更红** `#B4443C` — 「破坏性变更（breaking）」标签色——克制使用且绝不单靠颜色表意（标签须带文字）。
- **翠绿** `#3E7A52` — 订阅成功提示与复制成功对勾。

## 字体排版
- **展示标题：页面大标题、各条更新标题——富有个性的衬线体 DM Serif Display** — DM Serif Display（OFL），字重 400。请自托管字体文件。
- **正文与界面：导语、变更项、标签、按钮——Inter** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **等宽字体：版本胶囊、锚点 ID、订阅源胶囊与快捷键附注** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：8px 基准单位。阅读单栏最大宽度 760px 居中，左右内边距 32px（视口小于 640px 时为 20px）。时间轴：左侧 12px 处绘制 1px 细线轨道并嵌条目圆点；各条更新间距 56px；所有条目均开放排布（不套卡片框），仅以极细线勾勒秩序。字号层级：页面标题 34px DM Serif；条目标题 22px DM Serif；导语 15.5px Inter 400 / 行高 1.6 柔墨灰；变更列表 15px / 行高 1.65 墨黑无序列表（项距 6px）；版本胶囊等宽 13px，1px 鸢尾紫边框配纯白底；类型标签 11px 大写 600 字距 0.08em，置于对应色 12% 浅底上；计数 13px 等宽柔墨灰。按钮高 44px，Inter 600 13.5px，主按钮鸢尾紫底配白字。输入框高 44px，纯白底、1px 细线边框，聚焦时鸢尾紫边框加 2px 外扩焦点环。全局焦点态：2px 鸢尾紫轮廓，偏移 3px。
- 圆角：标签、按钮、输入框与面板 8px；版本胶囊与订阅源胶囊 999px。

## 动效语言
- 缓动曲线 --ease-out: cubic-bezier(0.22, 0.61, 0.36, 1)。如纸页般静谧：除条目的初次显现外，一切过渡均不超过 240ms。
- 条目显现：每条记录进入视口时在 400ms 内上浮 8px（Motion whileInView，once）；时间轴轨道在初次可见时自上而下绘出（scaleY 0→1，600ms）。
- 筛选过滤：按规范在 180ms 内淡化下沉；TypeChip 底色 140ms 交叉淡变；计数行 160ms 交叉淡变。
- AnchorLink：悬停或聚焦条目时图标 140ms 淡入；复制切换为对勾时 120ms 轻弹缩放。
- 含破坏性变更（Breaking）标签的条目：首次显现时轨道圆点轻搏一次 4px 脉冲（减少动态效果下关闭）。
- 订阅交互：240ms 交叉淡变至翠绿成功提示；校验提示 160ms 淡入。
- 链接：.link-draw 在悬停与 focus-visible 时于 240ms 内延展出 1px currentColor 下划线。
- prefers-reduced-motion: reduce 模式下：关闭显现动画、轨道绘制与脉冲效果；筛选仅通过不透明度即时淡化；页面静止且完整可用。在 index.css 中结合 CSS @media 与 Motion 的 useReducedMotion 实现。

## 视觉与图像风格
不使用任何照片或插画：整页纯粹依靠排版、胶囊与极细线构建美感；圆点、标签与 favicon 均以代码绘制。图标仅使用 lucide-react，统一描边宽度 1.75。

## 品牌语气
地道更新日志口吻：具体、克制，聊到 Bug 时偶带一丝幽默。每条记录都用一句话说清改了什么以及为何重要。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/product-changelog-page · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
