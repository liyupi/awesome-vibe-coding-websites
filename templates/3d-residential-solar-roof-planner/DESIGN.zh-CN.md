---
name: "3D 住宅太阳能屋顶规划器"
name_en: "3D Residential Solar Roof Planner"
colors:
  daylight_alabaster: "#F5F6F3"
  architectural_stone: "#EAEDE7"
  slate_carbon: "#141A21"
  solar_harvest_gold: "#D97706"
  clean_emerald: "#059669"
  blueprint_mist: "#D4DBD1"
typography:
  brand_wordmark_proposal_headings: { family: "Space Grotesk", weights: [500, 600, 700] }
  roof_controls_sliders_homeowner_explanations: { family: "Inter", weights: [400, 500, 600] }
  kw_size_kwh_yield_pitch_azimuth_payback_yr_25y_savings: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "全屏满幅 1440x900 清洁科技工作台：顶部 52px 指令栏，左侧 276px 屋面几何、遮挡物与储能配置栏，居中 Three.js 建筑光伏三维视口（内置悬浮太阳时刻与季节拖动条 + 一键自动排布 + 辐照热力图胶囊），视口下方无缝停靠 176px 实时月度发电 vs 负荷及 25 年 ROI 曲线条，右侧 292px 阵列摘要、自发自用与方案经济性面板。390x844 移动端将明亮的 46vh 3D 光伏住宅置于上方，下方以标签页切换屋面、发电/ROI 与方案面板。"
radius: "克制的建筑几何规范：工程图表 2px，卡片与开关 6px，日照/季节与机位胶囊 999px。"
---

# 3D 住宅太阳能屋顶规划器 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **日光雪花石膏** `#F5F6F3` — 主工作区背景与方案报告画布
- **建筑浅石灰** `#EAEDE7` — 控制侧栏、储能电池卡片与遥测瓷片
- **碳黑板岩** `#141A21` — 主标题、深色光伏屋面强调与激活控件
- **光伏丰收金** `#D97706` — 3D 天球太阳轨迹弧、峰值发电柱条与主行动按钮 CTA
- **清洁祖母绿** `#059669` — 用电抵消率 %、储能备电状态与 25 年累计净收益
- **蓝图薄雾线** `#D4DBD1` — 1px 建筑分隔细线与图表坐标轴

## 字体排版
- **品牌字标与方案报告标题** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **屋面控制项、滑块与业主说明文案** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **kW 装机、kWh 发电量、倾角 °、方位角 °、回本年数与 25 年收益 $** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：全屏满幅 1440x900 清洁科技工作台：顶部 52px 指令栏，左侧 276px 屋面几何、遮挡物与储能配置栏，居中 Three.js 建筑光伏三维视口（内置悬浮太阳时刻与季节拖动条 + 一键自动排布 + 辐照热力图胶囊），视口下方无缝停靠 176px 实时月度发电 vs 负荷及 25 年 ROI 曲线条，右侧 292px 阵列摘要、自发自用与方案经济性面板。390x844 移动端将明亮的 46vh 3D 光伏住宅置于上方，下方以标签页切换屋面、发电/ROI 与方案面板。
- 圆角：克制的建筑几何规范：工程图表 2px，卡片与开关 6px，日照/季节与机位胶囊 999px。

## 动效语言
- 60fps 发光太阳光球沿 3D 天穹轨迹弧流畅运行，实时投射真实方向的屋面与树荫阴影。
- 点击单块光伏板或执行一键自动排布时触发利落的弹出落位动效。
- 调整屋面倾角、方位角或电池容量时，SVG 月度发电与 25 年现金流曲线即时重算刷新。

## 视觉与图像风格
100% 程序化 Three.js 现代建筑住宅、精细单晶硅光伏组件、天球太阳轨迹弧以及 SVG 能源与 ROI 图表。

## 品牌语气
北欧清洁科技建筑美学：明朗通透的日光感、值得信赖的能源测算精度、零浮夸噱头。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/3d-residential-solar-roof-planner · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
