---
name: "奢华瑞士世界时机械表盘组件"
name_en: "Luxury World Horology Clock Dial"
rounded: "full"
colors:
  deep_obsidian_bronze: "#0A0908"
  guilloche_espresso_slate: "#13110F"
  smoked_bronze_well: "#1C1814"
  champagne_gold_bright: "#F3DCA6"
  brushed_champagne_gold: "#D4AF6A"
  antique_bronze_shadow: "#7D5E29"
  moonlit_indigo_horizon: "#172033"
  ivory_lume_cream: "#F7F2E7"
  warm_taupe_muted: "#9C9080"
  horizon_silver_mist: "#CBD5E1"
typography:
  dial_atelier_inscription_active_city_title_controls_headings: { family: "Cormorant Garamond", weights: [500, 600, 700] }
  world_city_pills_day_night_badges_stage_chrome_labels: { family: "Inter", weights: [400, 500, 600] }
  tabular_hh_mm_ss_digital_readout_utc_offset_24h_numerals_tsx_code: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "全视口 100dvh 居中弹性布局摄影棚舞台，在均一纯色 #0A0908 上居中呈现单一完整的高级制表世界时复杂功能组件并保留充裕深邃曜石古铜留白。1440x900 桌面端采用 388px 圆形表壳（388x388px SVG）、20px 间距接 6 城倒角选择器（宽约 460px）与 12px 间距接等宽数字读数胶囊（宽约 410px、高 54px），总占地约 460px x 520px。390x844 移动端表壳缩放至 min(336px, calc(100vw - 32px))，城市胶囊折为 3x2 网格且 0px 横向溢出。右下角舞台控件距边 16px（bottom-4 right-4）。"
radius: "圆形腕表表壳、数字读数胶囊、激活态城市胶囊与右下角舞台控件胶囊 9999px，Controls 浮层 16px，Code 抽屉左侧 14px。"
---

# 奢华瑞士世界时机械表盘组件 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **深邃曜石古铜** `#0A0908` — 满屏 100dvh 均一纯色摄影棚画布底色，零渐变或网格纹样
- **矶镂浓咖曜石** `#13110F` — 腕表主表盘底面、凹陷数字读数胶囊槽底与城市选择器表层
- **烟熏青铜槽底** `#1C1814` — 阶梯外圈刻度槽、激活态城市胶囊高光底色与舞台控件表面
- **香槟金高光** `#F3DCA6` — 坑纹表圈镜面棱脊、太妃针切面高光与 12 点位基准三角
- **拉丝香槟金** `#D4AF6A` — 坑纹表圈主体、扫秒针、立体条钉时标与日照昼半球弧段
- **复古古铜暗影** `#7D5E29` — 坑纹表圈凹槽阴影、细腻金属倒角边缘与柔和细分隔线
- **月影午夜蓝** `#172033` — 24 小时夜半球弧段底色，与日照香槟金形成鲜明昼夜对比
- **象牙夜光白** `#F7F2E7` — 高对比度 HH:MM:SS 数字读数、当前城市文字与夜光条钉填充
- **暖褐静默灰** `#9C9080` — 非选中世界城市铭文、UTC 偏移注记与次级控件标签色
- **地平银雾灰** `#CBD5E1` — 月牙图标与夜半球 24 小时数字刻度的清冷银色点缀

## 字体排版
- **表盘工坊铭文、当前城市标题与 Controls 浮层标题** — Cormorant Garamond（OFL），字重 500/600/700。请自托管字体文件。
- **世界城市胶囊、昼夜相位徽标与舞台控件标签** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **等宽 HH:MM:SS 数字读数、UTC 偏移、24H 刻度与 TSX 代码** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：全视口 100dvh 居中弹性布局摄影棚舞台，在均一纯色 #0A0908 上居中呈现单一完整的高级制表世界时复杂功能组件并保留充裕深邃曜石古铜留白。1440x900 桌面端采用 388px 圆形表壳（388x388px SVG）、20px 间距接 6 城倒角选择器（宽约 460px）与 12px 间距接等宽数字读数胶囊（宽约 410px、高 54px），总占地约 460px x 520px。390x844 移动端表壳缩放至 min(336px, calc(100vw - 32px))，城市胶囊折为 3x2 网格且 0px 横向溢出。右下角舞台控件距边 16px（bottom-4 right-4）。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 精密程序化内联 SVG 高级制表表壳、72 切面拉丝香槟金坑纹表圈、径向矶镂表盘纹理、天文日月昼夜地平盘、切面太妃指针与 Lucide 控件矢量图标（零照片、零外部网络资源）。

## 形状与圆角
- 圆角规范：圆形腕表表壳、数字读数胶囊、激活态城市胶囊与右下角舞台控件胶囊 9999px，Controls 浮层 16px，Code 抽屉左侧 14px。（规范档位：`full`）

## 动效语言
- 丝滑 60fps 机械扫秒针运动：基于 requestAnimationFrame 连续流畅扫动（可在 Controls 切换 8Hz 高频振频），轻盈掠过曜石矶镂表盘。
- 弹簧阻尼时区复杂功能联动：点击 24 城表圈或底部城市胶囊后，约 520ms 临界阻尼弹簧同步旋转世界城环、太妃时针与 24 小时昼夜地平盘。
- 触感表圈与城市胶囊按压回弹：150ms 香槟金倒角边框微光与 0.98 按压缩放反馈。
- 等宽数字读数平滑演进：零抖动 tabular-nums 秒针递增，搭配柔和 DAY/NIGHT 相位徽标交叉淡变。
- 手势门控 Web Audio 制表音效合成：切换城市时发出表冠棘轮声，并支持可选极轻柔瑞士机械擒纵滴答，服从静音开关与 prefers-reduced-motion。

## 品牌语气
克制静谧的高级制表精密美学——拉丝香槟金、深邃曜石古铜、丝绒般机械物理阻尼，以及优雅衬线与等宽数字的精妙平衡。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/luxury-world-horology-clock-dial · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
