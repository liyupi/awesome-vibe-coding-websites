---
name: "侘寂陶瓷工夫茶冲泡计时卡片"
name_en: "Wabi-Sabi Tea Steep Timer Card"
rounded: "full"
colors:
  unbleached_washi_paper: "#F3EFE6"
  warm_stoneware_glaze: "#FAF7F0"
  raw_clay_well: "#EFE9DC"
  kiln_ash_hairline: "#DDD5C7"
  kiln_charcoal_ink: "#23201D"
  weathered_stone_ink: "#6B645A"
  kyoto_moss_green: "#5C6B57"
  moss_mist_tint: "#E8ECE5"
  fired_clay_terracotta: "#9A5B3E"
  dry_reed_accent: "#B4A894"
typography:
  card_heading_serene_countdown_numerals_leaf_tasting_notes: { family: "Cormorant Garamond", weights: [400, 500, 600] }
  leaf_preset_labels_play_pause_buttons_controls_ui: { family: "DM Sans", weights: [400, 500, 600] }
  water_temperatures_steep_durations_infusion_steps_tsx_code: { family: "IBM Plex Mono", weights: [400, 500] }
spacing: "全屏 100dvh 居中弹性画廊舞台，将一枚沉静粗陶茶计时卡片正中置于充裕的 #F3EFE6 原浆和纸留白之中。桌面端宽 clamp(420px, 38vw, 490px)，内边距 28px，4 列紧凑茶叶预设栏，224px 居中手绘 SVG 进度环配 24px 上下留白，3 阶泡数条与底部控制行（触控热区 >=44px）；390x844 手机端宽 calc(100vw - 24px)、内边距 20px、0px 水平溢出；右下角控制胶囊固定于 16px 边距（bottom-4 right-4）。"
radius: "24px 有机粗陶卡片外框配 1px 窑灰细线与轻柔暖调阴影；14px 内凹茶叶托盘与泡数步进栏；10px 预设按钮；9999px 开始/暂停粗陶胶囊与右下角控制胶囊。"
---

# 侘寂陶瓷工夫茶冲泡计时卡片 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **原浆和纸白** `#F3EFE6` — 默认 100dvh 均匀纯色画廊舞台画布
- **温润陶釉白** `#FAF7F0` — 居中粗陶茶计时卡片主体与角落控制胶囊
- **素陶浅凹槽** `#EFE9DC` — 茶叶预设栏底槽、未激活泡数胶囊与柔和悬停底色
- **窑灰细描边** `#DDD5C7` — 1px 有机卡片细框、轻量分割线与未激活笔触底轨
- **窑灰炭墨色** `#23201D` — Cormorant Garamond 主倒计时、卡片标题、外层水墨笔触与主播放按钮（对比度 >14:1）
- **风化石副墨** `#6B645A` — 茶香风味注记、投茶比例与未激活预设文字（对比度 >5.6:1）
- **京都苔藓绿** `#5C6B57` — 主手绘圆形 SVG 进度环水墨着色、激活茶叶指示与计时呼吸微光
- **苔雾淡釉底** `#E8ECE5` — 激活茶叶预设与计时状态胶囊背后的柔和植物浅晕
- **窑烧陶土红** `#9A5B3E` — 微型泡数印章（一煎/二煎/三煎）与完成态微暖强调
- **枯芦苇细标** `#B4A894` — 细腻环形方位微刻度与次级图标描边

## 字体排版
- **卡片标题、宁静倒计时数字与茶香风味注记** — Cormorant Garamond（OFL），字重 400/500/600。请自托管字体文件。
- **茶叶预设标签、开始/暂停按钮与 Controls 界面** — DM Sans（OFL），字重 400/500/600。请自托管字体文件。
- **冲泡水温、秒数时长、泡数步进与 TSX 代码** — IBM Plex Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与布局
- 间距系统：全屏 100dvh 居中弹性画廊舞台，将一枚沉静粗陶茶计时卡片正中置于充裕的 #F3EFE6 原浆和纸留白之中。桌面端宽 clamp(420px, 38vw, 490px)，内边距 28px，4 列紧凑茶叶预设栏，224px 居中手绘 SVG 进度环配 24px 上下留白，3 阶泡数条与底部控制行（触控热区 >=44px）；390x844 手机端宽 calc(100vw - 24px)、内边距 20px、0px 水平溢出；右下角控制胶囊固定于 16px 边距（bottom-4 right-4）。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码手绘书法感 SVG 进度环（内置局部有机墨迹滤镜）、微型陶土印章图形与 Lucide 矢量图标——零位图或外部 URL。

## 形状与圆角
- 圆角规范：24px 有机粗陶卡片外框配 1px 窑灰细线与轻柔暖调阴影；14px 内凹茶叶托盘与泡数步进栏；10px 预设按钮；9999px 开始/暂停粗陶胶囊与右下角控制胶囊。（规范档位：`full`）

## 动效语言
- 手绘 SVG 进度环：随冲泡经过时间连续平滑回退 stroke-dashoffset，辅以细腻有机水墨边缘置换纹理。
- 茶叶预设与泡数切换：260ms cubic-bezier(0.22, 1, 0.36, 1) 粗陶底块滑移，风味注记与时长宁静淡入淡出。
- 冲泡完成呼吸涟漪：倒计时归零瞬间，1.4s 苔绿陶韵水波沿圆环外缘缓缓荡开一次，同步响起 Web Audio 颂钵清音。
- 减弱动态兼容：遵循 prefers-reduced-motion: reduce，关闭水波扩散，进度环按每秒整拍沉静刷新。

## 品牌语气
日式侘寂自然残缺美、克制「间（Ma）」留白韵律、原浆手工和纸暖意与不疾不徐的粗陶工艺感。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/wabi-sabi-tea-steep-timer-card · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
