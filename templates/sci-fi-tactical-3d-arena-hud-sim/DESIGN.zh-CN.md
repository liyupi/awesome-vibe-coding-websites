---
name: "科幻战术 3D 竞技场 HUD 模拟"
name_en: "Sci-Fi Tactical 3D Arena HUD Sim"
colors:
  conduit_void: "#07090F"
  armor_slate: "#121621"
  optic_cyan: "#00E5FF"
  threat_crimson: "#FF3355"
  rail_amber: "#FFB020"
  hud_white: "#F1F5F9"
typography:
  angular_tactical_hud_headers_weapon_names_and_arena_title: { family: "Chakra Petch", weights: [500, 600, 700] }
  mode_toggles_and_export_modal_descriptions: { family: "Inter", weights: [400, 500, 600] }
  ammo_counter_28_30_shield_percentage_radar_distance_and_timecode: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "1440x900 全出血沉浸式视口（纯 3D 竞技场画面占比 >=84%，搭配边缘锋锐叙事 HUD），仅以极简 44px 顶部模式/区域/导出条与修长 64px 底部武器/播放导演栏框定。在 390x844 移动端保持全宽 3D 战术画面居中，下方排布清晰的触控开火/武器/模式按钮。"
radius: "军工科幻级精密几何：2px 切角 HUD 边框、4px 武器切换键、999px 模式状态胶囊。"
---

# 科幻战术 3D 竞技场 HUD 模拟 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **导管虚空黑** `#07090F` — 战术竞技场核心深邃暗背景
- **装甲岩灰** `#121621` — 顶部指令栏、底部导演控制条与弹窗卡片底色
- **光学青** `#00E5FF` — 叙事 HUD 主准星、雷达扫描扇区与脉冲火力光效
- **威胁绯红** `#FF3355` — 敌方无人机雷达光点、命中确认标记与录制短片主按钮
- **磁轨琥珀** `#FFB020` — 磁轨长枪模式、换弹警告与连击倍率高亮
- **HUD 冰白** `#F1F5F9` — 锐利高对比度的战术遥测读数文字

## 字体排版
- **凌厉战术 HUD 标题、武器名称与竞技场标识** — Chakra Petch（OFL），字重 500/600/700。请自托管字体文件。
- **模式切换标签与导出弹窗说明文字** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **弹药计数器（28/30）、护盾百分比、雷达距离与时间码** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：1440x900 全出血沉浸式视口（纯 3D 竞技场画面占比 >=84%，搭配边缘锋锐叙事 HUD），仅以极简 44px 顶部模式/区域/导出条与修长 64px 底部武器/播放导演栏框定。在 390x844 移动端保持全宽 3D 战术画面居中，下方排布清晰的触控开火/武器/模式按钮。
- 圆角：军工科幻级精密几何：2px 切角 HUD 边框、4px 武器切换键、999px 模式状态胶囊。

## 动效语言
- 干脆利落的弹簧武器后坐力、枪口火光实时照亮场景以及高速发光能量弹曳光。
- 无人机金属碎片在重力作用下呈抛物线飞溅，火花清晰倒映在湿润导管地面上。
- 灵敏扩张的十字准星与实时旋转扫描的战术雷达。

## 视觉与图像风格
100% 实时 Three.js 赛博朋克战术走廊、第一人称武器视图模型、哨兵无人机与锐利矢量叙事 HUD。

## 品牌语气
高肾上腺素的新粗野主义科幻风：锋锐几何叙事 HUD、湿润金属上的霓虹倒影、极具实感的武器后坐力。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/sci-fi-tactical-3d-arena-hud-sim · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
