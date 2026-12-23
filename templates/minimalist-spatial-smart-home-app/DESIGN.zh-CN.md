---
name: "极简空间智能家居应用"
name_en: "Minimalist Spatial Smart Home App"
colors:
  alabaster_plinth: "#ECEAE4"
  ceramic_white: "#FAF9F6"
  swiss_ink: "#141517"
  dial_orange: "#E85D04"
  daylight_cyan: "#0EA5E9"
  solar_green: "#16A34A"
typography:
  app_wordmark_room_headers_large_temperature_figures: { family: "Space Grotesk", weights: [500, 700] }
  room_tiles_scene_cards_tab_bar: { family: "Inter", weights: [400, 500, 600] }
  temperature_21_0_c_kelvin_3200k_kw_energy_aqi_telemetry: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "1440x900 桌面端舞台将 `390x800` 哑光钛金属拟真手机机身居中陈列，左侧紧邻紧凑的场景/皮肤伴随控制面板，右侧衔接实时住宅遥测面板，使整部手机与 3D 户型模型在一屏首屏内完整呈现、无需滚动。390x844 移动端自动隐去外部机身边框，以全出血原生形态运行。"
radius: "瑞士工业硬件级倒角打磨：桌面端手机机身圆角 46px，内部房间磁贴圆角 18px，旋钮温控盘与开关胶囊圆角 999px。"
---

# 极简空间智能家居应用 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **雪花石展台灰** `#ECEAE4` — 桌面端工业展台与摄影棚背景底色
- **哑光陶瓷白** `#FAF9F6` — 移动端浅色模式界面表面与卡片基底
- **瑞士曜石黑** `#141517` — 高对比度主文字色与深色模式界面底色
- **安全刻度橙** `#E85D04` — 旋钮温控指针、制热激活状态与核心交互强调色
- **冷昼气流蓝** `#0EA5E9` — 冷色温光谱区间与室内气流遥测指示色
- **光伏净盈绿** `#16A34A` — 太阳能净正发电与绿色能源盈余指示色

## 字体排版
- **应用品牌字标、房间标题与大号温度读数** — Space Grotesk（OFL），字重 500/700。请自托管字体文件。
- **房间控制磁贴、场景卡片与底部标签栏** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **温度（21.0°C）、色温（3200K）、kW 功率与 AQI 空气质量遥测数值** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：1440x900 桌面端舞台将 `390x800` 哑光钛金属拟真手机机身居中陈列，左侧紧邻紧凑的场景/皮肤伴随控制面板，右侧衔接实时住宅遥测面板，使整部手机与 3D 户型模型在一屏首屏内完整呈现、无需滚动。390x844 移动端自动隐去外部机身边框，以全出血原生形态运行。
- 圆角：瑞士工业硬件级倒角打磨：桌面端手机机身圆角 46px，内部房间磁贴圆角 18px，旋钮温控盘与开关胶囊圆角 999px。

## 动效语言
- 60fps 丝滑可旋转 3D 公寓户型图，支持点光源亮度与色温（Kelvin）颜色的平滑插值过渡。
- 带弹簧阻尼反馈的旋钮温控拖拽交互，同步触发基于 Web Audio 的清脆棘轮刻度微响。
- 太阳能至家庭负载的动态能量流光脉冲动画。

## 视觉与图像风格
100% 程序化构建的 Three.js 建筑级公寓 3D 模型、SVG 精密旋钮与能源拓扑示意图，以及 Lucide 极简线性图标。

## 品牌语气
瑞士建筑级精密美学：哑光陶瓷般通透的视觉层次、国际安全橙色旋钮精度、拟真机械棘轮触感与零冗余的克制界面。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/minimalist-spatial-smart-home-app · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
