---
name: "3D 电动自行车车架配置器"
name_en: "3D Electric Bike Frame Configurator"
colors:
  cyclorama_light: "#F1F0EC"
  aluminum_tray: "#E7E6E1"
  graphite_ink: "#15171A"
  signal_vermilion: "#D94524"
  charge_emerald: "#15803D"
  anodized_rule: "#D2D0C8"
typography:
  brand_wordmark_frame_series_studio_poster_headers: { family: "Space Grotesk", weights: [500, 600, 700] }
  configurator_controls_options_order_summary: { family: "Inter", weights: [400, 500, 600] }
  range_km_wh_battery_nm_torque_kg_mass_stack_reach_mm_price: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "铺满视口的 1440x900 工业级配置器：顶部 52px 命令栏、左侧占 66% 宽度的 Three.js 影棚转台主视口，左上角配低调工程遥测条（`17.4 kg · 118 km 续航 · 85 Nm`），底部悬浮控制胶囊（机位视角、`影棚日光 / 城市暮色 LED`、`轮组运转`、`组件标注`），右侧占 34%（380px）配置器侧轨（车架与涂装、动力与实用套件、续航与人机物理实验室、定制汇总）。390x844 移动端顶部排布醒目的 48vh 3D 舞台，下方衔接标签页式配置面板。"
radius: "工业设计克制圆角：2px 几何蓝图、6px 色板与选项卡片、999px 机位与灯光胶囊按钮。"
---

# 3D 电动自行车车架配置器 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **无影棚浅灰** `#F1F0EC` — 日间影棚主背景色
- **哑光铝托盘** `#E7E6E1` — 配置器侧栏与遥测卡片底色
- **工业石墨黑** `#15171A` — 主标题、工程标注与主操作按钮墨色
- **信号朱红** `#D94524` — 当前步骤/模式指示、刹车卡钳细节与主行动按钮
- **充能翠绿** `#15803D` — 续航自主曲线与最佳人机工学贴合徽章
- **阳极细线** `#D2D0C8` — 1px 精密分隔线与输入框边框

## 字体排版
- **品牌字标、车架系列与影棚海报大标题** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **配置器控件、配件选项与订单摘要** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **续航 km、电池 Wh、扭矩 Nm、整备 kg、Stack/Reach 毫米尺寸与价格** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：铺满视口的 1440x900 工业级配置器：顶部 52px 命令栏、左侧占 66% 宽度的 Three.js 影棚转台主视口，左上角配低调工程遥测条（`17.4 kg · 118 km 续航 · 85 Nm`），底部悬浮控制胶囊（机位视角、`影棚日光 / 城市暮色 LED`、`轮组运转`、`组件标注`），右侧占 34%（380px）配置器侧轨（车架与涂装、动力与实用套件、续航与人机物理实验室、定制汇总）。390x844 移动端顶部排布醒目的 48vh 3D 舞台，下方衔接标签页式配置面板。
- 圆角：工业设计克制圆角：2px 几何蓝图、6px 色板与选项卡片、999px 机位与灯光胶囊按钮。

## 动效语言
- 平滑阻尼 Three.js 相机切换（3/4 主视角、正侧轮廓、驾驶舱细节、传动系统特写）。
- 可选顺滑旋转辐条车轮与曲柄驱动测试，以及瞬时点亮的城市暮色 LED 光束。
- 拖动电池容量、助力档位或坡度滑块时实时重绘 SVG 续航-坡度关系曲线。

## 视觉与图像风格
100% 程序化 Three.js 工业电动自行车、CanvasTexture 合金/碳纤/皮革 PBR 纹理以及清晰 2D 几何蓝图 SVG。

## 品牌语气
德国/北欧工业设计工作室风格：克制的哑光金属表面、清晰的工程标注，零廉价电竞霓虹。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/3d-electric-bike-frame-configurator · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
