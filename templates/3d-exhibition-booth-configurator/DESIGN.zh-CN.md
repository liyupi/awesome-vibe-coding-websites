---
name: "3D 展位配置器"
name_en: "3D Exhibition Booth Configurator"
colors:
  exhibition_concrete: "#F4F2EE"
  spec_sheet_white: "#FFFFFF"
  anodized_slate_ink: "#14171F"
  international_cobalt: "#1A4BFF"
  signal_coral: "#FF4F38"
  natural_oak: "#C79C69"
  architectural_hairline: "#DDD8CE"
typography:
  platform_wordmark_wall_graphics_section_titles: { family: "Space Grotesk", weights: [500, 600, 700] }
  clean_module_toggles_specification_labels: { family: "Inter", weights: [400, 500, 600] }
  meter_dimensions_kw_power_draw_sq_m_bom_pricing: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "1440x900 桌面端利落空间配置器布局（零垂直裁切与溢出）：顶部 54px 顶栏，宽阔的 3D 会展大厅视口（约占 66% 宽度）搭配右侧 400px 整洁模块化配置与实时预算控制台。移动端（390x844）清晰堆叠为顶部醒目 3D 视口加下方分页式「规格 / 模块 / 品牌与报价」面板。"
radius: "利落建筑几何感：视口外框 14px、控件 10px、状态与色板胶囊 999px。"
---

# 3D 展位配置器 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **展馆清水混凝土** `#F4F2EE` — 主体日光会展大厅背景与工作区画布
- **规格单纯白** `#FFFFFF` — 抬升式右侧配置侧栏、BOM 汇总卡片与控件底色
- **阳极氧化岩墨** `#14171F` — 主展示标题、铝合金桁架框架与深色强调元素
- **国际钴蓝** `#1A4BFF` — 默认品牌氛围灯效、激活态展位规格胶囊与主操作按钮
- **信号珊瑚红** `#FF4F38` — 观众人流动线视线箭头、激活态尺寸标签与强调色板
- **天然橡木** `#C79C69` — 建筑原木格栅立柱饰条与暖橡木地板选项
- **建筑细线灰** `#DDD8CE` — 1px 精密网格分割线与控件边框

## 字体排版
- **平台字标、灯箱墙画面与区块标题** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **简洁模块开关与规格标签** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **米制尺寸、kW 电力负荷、平方米面积与 BOM 报价** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：1440x900 桌面端利落空间配置器布局（零垂直裁切与溢出）：顶部 54px 顶栏，宽阔的 3D 会展大厅视口（约占 66% 宽度）搭配右侧 400px 整洁模块化配置与实时预算控制台。移动端（390x844）清晰堆叠为顶部醒目 3D 视口加下方分页式「规格 / 模块 / 品牌与报价」面板。
- 圆角：利落建筑几何感：视口外框 14px、控件 10px、状态与色板胶囊 999px。

## 动效语言
- 相机在预设视角（「通道主视角」「俯视平面」「前台正面」「洽谈区视角」）之间平滑过渡滑移，支持柔和阻尼轨道旋转交互。
- 切换模块化构件或展位面积时瞬时参数化重建 3D 展台并伴随轻盈缩放显现动画；开启观众视线引导后，地面动线箭头呈现柔和脉动流动。
- 全面遵循 prefers-reduced-motion，在减弱动效模式下保持利落直接的状态切换。

## 视觉与图像风格
100% 程序化 Three.js 建筑级贸易展馆地面网格、倒角抬升展台地台、配备高清 CanvasTexture 排版的 LED 背光拉膜形象墙、带射灯的铝合金顶部吊装桁架、雕塑感接待演示台、呈现清晰程序化 UI 界面的双联 4K 立屏、温暖竖向原木格栅鳍片、沙发茶几洽谈舱、玻璃台面发光产品展台以及克制风格化的比例参考人影标尺。

## 品牌语气
建筑级严谨精度、瑞士展陈清晰秩序、温暖触感材质、高管汇报就绪质感。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/3d-exhibition-booth-configurator · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
