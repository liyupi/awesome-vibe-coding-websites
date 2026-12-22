---
name: "海岸潮汐涌浪规划 App"
name_en: "Coastal Tide Swell Planner App"
colors:
  chalk_sand_paper: "#F7F5F0"
  salt_foam_white: "#FFFFFF"
  deep_harbor_ink: "#10232B"
  tidal_kelp_teal: "#0D6E7A"
  dawn_offshore_amber: "#C96A2B"
  chart_hairline: "#E3DFD7"
typography:
  break_title_optimal_window_callouts_section_headers: { family: "Plus Jakarta Sans", weights: [500, 600, 700] }
  session_notes_spot_character_forecast_descriptions: { family: "Inter", weights: [400, 500, 600] }
  tide_height_1_84_m_swell_1_6_m_13_s_wind_8_kt_ene_times_06_42: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "通透的单列移动优先布局（`max-w-[430px]`），配备舒适的 44px+ 触控热区与清爽的底部三标签栏（`潮汐`、`浪点`、`日志`）。"
radius: "柔和的编辑杂志风 12px–16px 航海卡片与胶囊形日期选择器。"
---

# 海岸潮汐涌浪规划 App — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **粉笔沙纸** `#F7F5F0` — 主日光航海 PWA 背景色
- **盐沫纯白** `#FFFFFF` — 潮汐图表卡片、涌浪罗盘磁贴与活动日志面板
- **深港墨青** `#10232B` — 主标题、等宽潮高数字与利落的航海标尺刻度
- **潮汐海藻青** `#0D6E7A` — 调和潮汐曲线填充、实时滑动指示点与激活导航标签
- **破晓离岸琥珀** `#C96A2B` — 最佳黄金时段窗口色带与高潮峰值徽章
- **海图细线** `#E3DFD7` — 利落的 1px 航海图表边框

## 字体排版
- **浪点标题、最佳窗口提示与区块标题** — Plus Jakarta Sans（OFL），字重 500/600/700。请自托管字体文件。
- **下水笔记、浪点特性与预报说明** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **潮高（`+1.84 m`）、涌浪（`1.6 m @ 13 s`）、风速风向（`8 kt ENE`）、时间（`06:42`）** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：通透的单列移动优先布局（`max-w-[430px]`），配备舒适的 44px+ 触控热区与清爽的底部三标签栏（`潮汐`、`浪点`、`日志`）。
- 圆角：柔和的编辑杂志风 12px–16px 航海卡片与胶囊形日期选择器。

## 动效语言
- 沿 SVG 潮汐曲线实现丝滑的 60fps 指针/触摸拖拽滑动，持续实时更新潮高、时间读数与涨落流向箭头
- 在 6 个海岸浪点或 7 个相对预报日期之间切换时呈现平滑的曲线形变过渡

## 视觉与图像风格
100% 锐利矢量 SVG 调和潮汐曲线图、定向涌浪/风向罗盘与月相插画（零外部图片）。

## 品牌语气
日光航海图志专刊——温润的粉笔沙砾日光纸底、深海石板色排版、半透明潮汐青绿曲线与利落的陶土色破晓/离岸风点缀。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/coastal-tide-swell-planner-app · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
