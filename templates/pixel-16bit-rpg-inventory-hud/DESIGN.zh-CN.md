---
name: "像素 16-Bit RPG 背包状态面板"
name_en: "Pixel 16-Bit RPG Inventory HUD"
rounded: "none"
colors:
  deep_twilight_stage: "#130F23"
  obsidian_slate_panel: "#1E1836"
  recessed_slot_well: "#151029"
  twilight_pixel_border: "#4B3F7A"
  pixel_ivory_ink: "#F4F1FF"
  muted_lavender_ink: "#B3A8D6"
  crimson_heart_hp: "#E8455A"
  cerulean_mana_mp: "#3AA6FF"
  sunlit_gold_xp: "#F4B41B"
  astral_violet_epic: "#B76BFF"
  emerald_herb_uncommon: "#3DE39A"
typography:
  hero_name_pixel_hud_stamps_stat_deltas: { family: "Press Start 2P", weights: [400] }
  item_names_rarity_tags_stat_values_action_buttons: { family: "Silkscreen", weights: [400, 700] }
  readable_item_descriptions_tsx_code_drawer: { family: "JetBrains Mono", weights: [500, 700] }
spacing: "全屏 100dvh 居中弹性舞台，将一枚锐利 16-bit RPG 背包 HUD 正中呈现于充裕的 #130F23 暮紫留白中。桌面端宽 clamp(460px, 38vw, 540px)，内边距 18px-20px，4x3 背包槽间距 10px（桌面 >=56pxx56px，手机 >=48px），底部集成稀有度检视栏；390x844 手机端宽 calc(100vw - 24px)、严格 0px 水平溢出；右下角控制胶囊固定于 16px 边距（bottom-4 right-4）。"
radius: "HUD 外壳、背包槽位、分段 HP/MP/XP 条、操作按钮与像素徽章全员严格 0px 阶梯像素角（通过整数 box-shadow 像素框实现缺角）；右下角控制胶囊采用 2px 微阶梯像素廓形。"
---

# 像素 16-Bit RPG 背包状态面板 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **深邃暮紫画布** `#130F23` — 默认 100dvh 均匀纯色舞台背景
- **黑曜石板岩面板** `#1E1836` — 16-bit RPG 状态与背包 HUD 主外壳底色
- **凹陷像素槽腔** `#151029` — 内凹背包格子与能量条底槽色
- **暮紫阶梯像素边框** `#4B3F7A` — 阶梯式外沿倒角描边与结构分隔线
- **像素象牙白** `#F4F1FF` — 像素主标题、属性数值与道具名称（对比度 >14:1）
- **淡薰衣草文字** `#B3A8D6` — 道具背景小传、格子角标与辅助说明（对比度 >6.8:1）
- **绯红生命 HP** `#E8455A` — 分段 HP 血条填充与余烬药水高光色
- **蔚蓝魔力 MP** `#3AA6FF` — 分段 MP 蓝条填充与稀有道具边框色
- **曜金经验 XP** `#F4B41B` — 分段 XP 经验条、传奇稀有度边框、已穿戴角标与选中准星
- **星界紫罗兰史诗** `#B76BFF` — 史诗稀有度徽章、符文之盾镶边与奥术点缀色
- **翠绿草药精良** `#3DE39A` — 精良道具边框、正向属性增量飘字与使用确认高光

## 字体排版
- **英雄名、像素印记与飘字数值** — Press Start 2P（OFL），字重 400。请自托管字体文件。
- **道具名、稀有度标签、属性数值与操作按钮** — Silkscreen（OFL），字重 400/700。请自托管字体文件。
- **易读道具描述与 TSX 代码抽屉** — JetBrains Mono（OFL），字重 500/700。请自托管字体文件。

## 间距与布局
- 间距系统：全屏 100dvh 居中弹性舞台，将一枚锐利 16-bit RPG 背包 HUD 正中呈现于充裕的 #130F23 暮紫留白中。桌面端宽 clamp(460px, 38vw, 540px)，内边距 18px-20px，4x3 背包槽间距 10px（桌面 >=56pxx56px，手机 >=48px），底部集成稀有度检视栏；390x844 手机端宽 calc(100vw - 24px)、严格 0px 水平溢出；右下角控制胶囊固定于 16px 边距（bottom-4 right-4）。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 原创整数网格内联像素 SVG 插画（16x16 crispEdges 矩形手绘英雄头像及全部 10 件 RPG 道具）、阶梯 CSS 像素边框与分段像素槽——零外部精灵图、位图与外链 URL。

## 形状与圆角
- 圆角规范：HUD 外壳、背包槽位、分段 HP/MP/XP 条、操作按钮与像素徽章全员严格 0px 阶梯像素角（通过整数 box-shadow 像素框实现缺角）；右下角控制胶囊采用 2px 微阶梯像素廓形。（规范档位：`none`）

## 动效语言
- 分段像素槽逐格填充：回复 HP、补充 MP 或获取 XP 时，能量块按格逐段点亮并伴随 180ms 高光闪烁。
- 上浮属性变化飘字：穿戴装备或饮用药水时，上方弹出像素风数值徽章（+45 HP、+18 ATK、LEVEL UP!），以阶梯帧感上浮 28px 并在 900ms 内淡出。
- 选中槽位准星脉冲：当前选中格子四角亮起曜金（#F4B41B）像素角括弧，以经典 2 步 16-bit 节奏轻柔闪烁。
- Web Audio 8-bit 芯片音效：选格、穿戴、消耗与升级均触发方波/三角波微琶音，严格由用户首次手势激活并受 data-vf-stage-chrome 内静音开关控制。
- 减弱动态兼容：遵循 prefers-reduced-motion: reduce，关闭准星闪烁与飘字位移，保留即时清晰的像素状态切换。

## 品牌语气
怀旧 16-bit 掌机温润质感、整数像素级锐利精度、宝石般明艳的 RPG 稀有度配色与俏皮触感反馈。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/pixel-16bit-rpg-inventory-hud · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
