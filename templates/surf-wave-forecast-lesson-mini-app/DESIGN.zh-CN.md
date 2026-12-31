---
name: "冲浪浪况预报与私教预约小程序"
name_en: "Surf Wave Forecast & Lesson App"
rounded: "full"
colors:
  deep_pelagic_navy: "#0B1C2C"
  abyssal_slate: "#13293D"
  sea_mist_alabaster: "#F5F2EB"
  dune_linen: "#EBE5D8"
  pure_salt_white: "#FFFFFF"
  atlantic_ink: "#0E1B26"
  driftwood_slate: "#526473"
  pacific_teal: "#0D9488"
  tidefoam_cyan: "#5EEAD4"
  coral_buoy: "#E85D3F"
  kelp_gold: "#D99B26"
  coastal_hairline: "#D7CFC0"
typography:
  editorial_serif_headings_break_titles_and_coach_board_feature_names: { family: "Newsreader", weights: [400, 500, 600, 700] }
  clean_ui_controls_descriptions_booking_slots_and_cart_items: { family: "Inter", weights: [400, 500, 600, 700] }
  tabular_wave_heights_swell_periods_tide_levels_compass_degrees_board_liter_volumes_and_prices: { family: "JetBrains Mono", weights: [400, 500, 600, 700] }
spacing: "基于 8px 韵律的克制编辑风栅格：移动端外边距 16px，配 1px 精致横线且触控热区 >= 44px；桌面端在 max-w-[1400px] 自适应左轨 + 分栏画布内采用 28px–36px 舒展留白。"
radius: "克制的建筑几何圆角：深色电影感遥测仪表台与主卡片 18px，预约/租板卡片与输入框 12px，筛选胶囊与单位开关 9999px；以利落 1px 细描边替代厚重投影。"
---

# 冲浪浪况预报与私教预约小程序 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **深远洋藏青** `#0B1C2C` — 首屏海况遥测仪表台背景、桌面端左侧导航轨底色与电影感图表画布
- **深渊石板蓝** `#13293D` — 暗色遥测子卡片、风向罗盘内环与暗底悬停表面
- **海雾雪花石** `#F5F2EB` — 计算器、私教约课与板库页面的清爽编辑风主画布
- **沙丘亚麻** `#EBE5D8` — 柔和暖沙色次级卡片、筛选托盘与参数规格带
- **净盐纯白** `#FFFFFF` — 浅色激活态预约卡、租板卡与侧滑行程袋表面
- **大西洋深墨** `#0E1B26` — 浅底上的编辑风主标题与正文主色（对比度 >= 14:1）
- **浮木灰蓝** `#526473` — 次级说明文字、图表脚注与板型规格副文（在 #F5F2EB 上对比度 >= 5.8:1）
- **太平洋青绿** `#0D9488` — 主涌浪包络渐变填充、离岸好浪徽章与激活标签高亮
- **浪沫亮青** `#5EEAD4` — 暗底遥测台内的发光正弦潮汐曲线、罗盘离岸扇区与核心数据读数（在 #0B1C2C 上对比度 >= 9:1）
- **珊瑚浮标橙** `#E85D3F` — 高辨识度航海信号强调色，用于活跃时间游标、主预约按钮与行程袋角标
- **海带暖金** `#D99B26` — 晨浪与傍晚玻璃海黄金时段高亮带及水温点缀色
- **海岸细线** `#D7CFC0` — 浅色界面的 1px 精准编辑风分隔线（暗色遥测台内搭配 #1E354A 网格线）

## 字体排版
- **编辑感衬线标题、浪点主名及教练与冲浪板特性名称** — Newsreader（OFL），字重 400/500/600/700。请自托管字体文件。
- **清爽界面控件、说明文案、预约时段与行程袋条目** — Inter（OFL），字重 400/500/600/700。请自托管字体文件。
- **等宽浪高、涌浪周期、潮位、罗盘方位角、板体升数与价格读数** — JetBrains Mono（OFL），字重 400/500/600/700。请自托管字体文件。

## 间距与布局
- 间距系统：基于 8px 韵律的克制编辑风栅格：移动端外边距 16px，配 1px 精致横线且触控热区 >= 44px；桌面端在 max-w-[1400px] 自适应左轨 + 分栏画布内采用 28px–36px 舒展留白。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码绘制的程序化 SVG 海洋遥测与海岸几何艺术，零外部图片。含双轴逐小时涌浪与潮汐 SVG 波形图、360° 离岸/向岸风向罗盘、带中梁与尾舵组合的等比例冲浪板俯视轮廓，以及极简海浪徽章式教练标识。

## 形状与圆角
- 圆角规范：克制的建筑几何圆角：深色电影感遥测仪表台与主卡片 18px，预约/租板卡片与输入框 12px，筛选胶囊与单位开关 9999px；以利落 1px 细描边替代厚重投影。（规范档位：`full`）

## 动效语言
- 点击或拖拽双轴潮汐×涌浪 SVG 曲线时，水平时间游标平滑滑行并实时插值更新读数。
- 切换时间点或浪点时，360° SVG 风向罗盘指针与涌浪来向扇形以阻尼弹簧旋转。
- 滑动冲浪板升数计算器滑块时，程序化冲浪板俯视轮廓 SVG 流体形变过渡。
- 四大 Hash 路由之间采用轻柔的编辑感渐隐微移切换，完整支持 prefers-reduced-motion。

## 品牌语气
杂志编辑感、含盐海风气息、电影感且高度克制——宛如一本航海潮汐年鉴遇上现代海洋观测仪表台。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/surf-wave-forecast-lesson-mini-app · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
