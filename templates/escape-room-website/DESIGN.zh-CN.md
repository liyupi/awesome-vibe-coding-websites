---
name: "密室逃脱网站"
name_en: "Escape Room Website"
colors:
  ink: "#0B0A08"
  char: "#15120D"
  smoke: "#1F1B15"
  bone: "#EDE5D3"
  ash: "#9C9080"
  amber_glow: "#E2A13C"
  amber_deep: "#B87E23"
  rule: "#2B261E"
typography:
  display_wordmark_h1_h2_room_names_panel_titles_bebas_neue_always_uppercase_letter_spacing_0_16em_0_12em_on_room_cards_tight_line_height_1_05: { family: "Bebas Neue", weights: [400] }
  text_body_copy_teasers_nav_buttons_barlow_600_caps_at_0_12em_tracking_for_labels: { family: "Barlow", weights: [400, 500, 600] }
  mono_slot_times_prices_party_count_phone_number_the_room_index_under_the_hero: { family: "Space Mono", weights: [400, 700] }
spacing: "区块间距桌面端 112px、移动端 72px；容器宽 1200px，左右内边距 32px。卡片留白充裕：内边距 32px，网格间距 32px。首屏高 92vh，文案垂直居中。"
radius: "利落锋利，呼应主题气质：卡片、面板与图片 2px；仅星期芯片与场次胶囊使用 999px；CTA 按钮为 2px 矩形。"
---

# 密室逃脱网站 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **墨夜黑** `#0B0A08` — 全局页面底色——宛如熄灯后的密室，叠加 3% 细腻胶片颗粒纹理。
- **炭褐黑** `#15120D` — 卡片槽底、预约摘要面板、FAQ 行与移动端菜单遮罩。
- **烟灰褐** `#1F1B15` — 悬停表面、芯片底色与人数步进器按钮。
- **象牙骨白** `#EDE5D3` — 主文本：标题、正文、导航与深底按钮文字。
- **灰烬褐** `#9C9080` — 次要文本：眉标、悬念短语、说明与未选场次。
- **琥珀微光** `#E2A13C` — 唯一强调色：主 CTA 填充、锁具图标、价格、已选标签、呼吸微光与聚焦环。
- **深琥珀** `#B87E23` — 琥珀色的悬停与按压态。
- **暗线褐** `#2B261E` — 1px 细线：卡片边框、页眉底线、FAQ 分隔线与步进器描边。

## 字体排版
- **展示 — 字标、H1、H2、主题名、面板标题。Bebas Neue，全大写，字距 0.16em（主题卡片 0.12em），紧凑行高 1.05** — Bebas Neue（OFL），字重 400。请自托管字体文件。
- **正文 — 正文、悬念简介、导航与按钮（标签使用 Barlow 600 全大写配 0.12em 字距）** — Barlow（OFL），字重 400/500/600。请自托管字体文件。
- **等宽 — 场次时间、价格、玩家人数、电话号码与首屏下方的主题索引** — Space Mono（OFL），字重 400/700。请自托管字体文件。

## 间距与圆角
- 间距：区块间距桌面端 112px、移动端 72px；容器宽 1200px，左右内边距 32px。卡片留白充裕：内边距 32px，网格间距 32px。首屏高 92vh，文案垂直居中。
- 圆角：利落锋利，呼应主题气质：卡片、面板与图片 2px；仅星期芯片与场次胶囊使用 999px；CTA 按钮为 2px 矩形。

## 动效语言
- 克制缓慢是关键：滚动入场在 480ms 内淡入并上移 24px，错峰 80–90ms，绝不生硬跳出。
- 琥珀强调色如呼吸般律动——CTA 与字标下划线运行 6s 的 text-shadow/box-shadow 脉冲（不透明度 1.0 至 1.15），在 prefers-reduced-motion 下完全停止。
- 微尘粒子：60 粒琥珀微尘以 3% 不透明度缓慢向首屏左上方飘浮；减弱动态效果下仅渲染静态单帧。
- 悬停交互：主题照片在 300ms 内将亮度由 0.9 提至 1.05；芯片按压缩放至 0.96；人数变更时预约总价在 180ms 内交叉淡变。
- 手风琴：220ms 高度缓动展开，伴随 ChevronDown 旋转 180deg。

## 视觉与图像风格
统一黑色电影实拍影调：每张照片均呈现深邃阴影中由单一暖琥珀实景光源照亮的密室或道具，带细腻胶片颗粒，无人物、无可读文字、无标志。首屏为广角秘库全景；主题卡片为对应核心道具；团建区块为简报休息厅。切勿过度提亮破坏影调。

## 品牌语气
黑色电影般的笃定气质：短促直白的陈述句，带一丝冷幽默，绝不浮夸装神弄鬼。密室低语，琥珀微光代为发声。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/escape-room-website · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
