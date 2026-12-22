---
name: "箱式呼吸与平静节奏 PWA"
name_en: "Box Breathing & Calm Pacer PWA"
colors:
  morning_mist_paper: "#F4F7F4"
  deep_eucalyptus_ink: "#1B2A24"
  calm_sage_ring: "#3E7A62"
  warm_sand_hold: "#C49A5B"
  slate_exhale: "#4F6D7A"
  linen_mist_card: "#E9EFEA"
typography:
  gentle_phase_prompts_inhale_slowly_hold_softly_exhale_headings: { family: "Fraunces", weights: [400, 500, 600] }
  protocol_descriptions_session_buttons_bottom_tab_navigation: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  phase_seconds_3_4s_cycle_count_cycle_4_12_total_calm_minutes: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "零边框全出血移动壳体（`390x844`），以呼吸光环为视觉中心并配吸底 3 标签栏；在 `1440x900` 桌面端呈现宽敞宁静的居中布局。"
radius: "有机 999px 同心呼吸光环与柔和 18px 植物风卡片。"
---

# 箱式呼吸与平静节奏 PWA — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **晨雾纸白** `#F4F7F4` — 主宁静日间尤加利风移动 PWA 画布
- **深尤加利墨绿** `#1B2A24` — Fraunces 呼吸阶段引导语、标题与沉静正文
- **静谧鼠尾草环** `#3E7A62` — 吸气舒展呼吸曼陀罗、主开始按钮与连续天数方块
- **暖沙屏息金** `#C49A5B` — 轻柔屏息阶段光环晕影与方案高亮
- **岩青呼气蓝** `#4F6D7A` — 呼气收缩曼陀罗色调与计时读数
- **亚麻雾卡** `#E9EFEA` — 呼吸方案卡片、时长胶囊与 14 天练习记录

## 字体排版
- **轻柔呼吸阶段提示（`缓缓吸气`、`轻柔屏息`、`舒缓呼气`）与标题** — Fraunces（OFL），字重 400/500/600。请自托管字体文件。
- **呼吸方案说明、练习按钮与底部标签导航** — Plus Jakarta Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **阶段秒数 `3.4s`、循环计数 `第 4 / 12 轮`、累计平静分钟数** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：零边框全出血移动壳体（`390x844`），以呼吸光环为视觉中心并配吸底 3 标签栏；在 `1440x900` 桌面端呈现宽敞宁静的居中布局。
- 圆角：有机 999px 同心呼吸光环与柔和 18px 植物风卡片。

## 动效语言
- 基于 `requestAnimationFrame` 实现 60fps 丝滑正弦缓入缓出缩放，驱动多瓣半透明植物系呼吸光环与倒计时秒数及柔和阶段色彩平滑同步
- 单次练习结束后呈现轻柔完成脉冲，引导一键点选平静度感受（`踏实`、`清明`、`舒展`）并直接记入 14 天日志

## 视觉与图像风格
纯程序生成的植物系同心曼陀罗 SVG 与 14 天平静练习热力图（零外部照片或暗黑霓虹噱头）。

## 品牌语气
静谧北欧水疗极简主义——晨雾亚麻底色、尤加利鼠尾草宁静感、从容不迫的有机呼吸物理动效，以及纯粹的视觉沉静。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/box-breathing-calm-pacer-pwa · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
