---
name: "Roguelike 卡牌构筑游戏"
name_en: "Roguelike Deckbuilder Card Game"
colors:
  storm_navy: "#14213D"
  hull_slate: "#1C2D50"
  sea_glass: "#7FD1C7"
  lamp_amber: "#FFB347"
  parchment: "#F4ECD8"
  squall_crimson: "#E85D75"
typography:
  game_title_act_banners_card_headers: { family: "Cinzel", weights: [600, 700] }
  card_rules_text_event_narrative: { family: "Inter", weights: [400, 500, 600] }
  hp_block_energy_seed_codes: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "桌面端为满视口风暴灯火战术竞技场（顶部紧凑远征 HUD 栏、中央浮空岛战斗舞台、底部交互式扇形手牌托盘），在 390px 移动端流畅适配为可滚动单列战斗布局。"
radius: "卡牌采用 12px 圆角配黄铜/海玻璃稀有度描边；HUD 铭牌与操作按钮采用 10px 圆角。"
---

# Roguelike 卡牌构筑游戏 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **风暴深蓝** `#14213D` — 主战术战场背景与深邃暮海天幕
- **船壳岩蓝** `#1C2D50` — HUD 面板、地图节点、敌人铭牌与弹窗抽屉
- **海玻璃青** `#7FD1C7` — 格挡护盾、潮汐派系高亮、抽牌堆与可达地图路径
- **提灯琥珀** `#FFB347` — 能量球、提灯派系攻击、强化（+）卡牌与遗物微光
- **羊皮纸白** `#F4ECD8` — 高对比度清晰卡面、悬浮提示与主排印文字
- **狂涛绯红** `#E85D75` — 敌人攻击意图、生命受击闪光与精英/首领标识

## 字体排版
- **游戏标题、章节横幅与卡牌标题** — Cinzel（OFL），字重 600/700。请自托管字体文件。
- **卡牌规则文本与奇遇叙事** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **生命值、格挡、能量与种子编码** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：桌面端为满视口风暴灯火战术竞技场（顶部紧凑远征 HUD 栏、中央浮空岛战斗舞台、底部交互式扇形手牌托盘），在 390px 移动端流畅适配为可滚动单列战斗布局。
- 圆角：卡牌采用 12px 圆角配黄铜/海玻璃稀有度描边；HUD 铭牌与操作按钮采用 10px 圆角。

## 动效语言
- 扇形手牌悬停时利落抬升并轻倾，实时以琥珀/绿/红色高亮精确伤害计算。
- 卡牌结算时目标触发流畅的受击闪光以及飘字伤害/格挡弹出效果。
- 章节首领在战斗中途翻转涨潮（潮汐牌 +40%）与落潮（提灯牌 +40%）时，呈现极具氛围感的潮汐转换横幅与画面色调过渡。
- 在 prefers-reduced-motion 下关闭卡牌摇曳与受击震动，同时保留清晰即时的状态更新。

## 视觉与图像风格
原创分层内联 SVG 插画，覆盖灯塔守望者、浮空石岛、雷云天幕、12 种敌人与首领剪影、20 枚遗物图标以及 60 种独特卡牌徽章边框。

## 品牌语气
风暴灯火映照的航海奇幻氛围——历经风霜的黄铜提灯、海玻璃般的清透质感与锐利的战术精度。

---
灵感来源：Storm Lighthouse Roguelike Deckbuilder（作者 @kimmonismus） — https://news.sulat.com/
— VibeFather 原创提示词 · https://vibefather.ai/t/roguelike-deckbuilder-card-game · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
