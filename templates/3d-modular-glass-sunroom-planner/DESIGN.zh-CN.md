---
name: "3D 模块化玻璃阳光房规划器"
name_en: "3D Modular Glass Sunroom Planner"
rounded: "full"
colors:
  sunlit_alabaster: "#FBF8F3"
  warm_travertine: "#F2EAE0"
  botanical_forest: "#1A3C34"
  fired_terracotta: "#C85A32"
  espresso_ink: "#1E1B18"
  warm_umber: "#5C534A"
  bronze_hairline: "#DDD2C3"
  deep_conservatory_night: "#12211D"
typography:
  architectural_display_headings: { family: "Fraunces", weights: [500, 600, 700] }
  ui_controls_and_body_prose: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  measurements_thermal_metrics_and_bom_pricing: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "全幅 100% 视口配置器工作台（最小高度 680px，桌面端高度 calc(100vh - 64px)），检查器内边距 16px–24px，控件卡片间距 12px，下方建筑规格区块垂直间距 72px。"
radius: "卡片与抽屉 14px，触感分段控件与材质色块 10px，镜头预设胶囊与状态标签 999px。"
---

# 3D 模块化玻璃阳光房规划器 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **暖阳雪花白** `#FBF8F3` — 主页面背景与温暖建筑画廊底色
- **暖石灰华** `#F2EAE0` — 次级面板表面、控件托盘与规格参数行
- **植物森绿** `#1A3C34` — 品牌主视觉锚点，用于首屏徽章、激活态、主按钮与建筑说明卡片
- **窑烧陶土橙** `#C85A32` — 温暖第二强调色，用于日照轨迹滑块、激活标签指示条、热工高亮与报价角标
- **意式深咖墨** `#1E1B18` — 主标题与高对比度正文文字（雪花白底色下达 WCAG AAA 级）
- **暖棕灰** `#5C534A` — 辅助标签、建筑尺寸标注与注释文字
- **古铜细线** `#DDD2C3` — 分隔卡片、检查器分区与表格行的 1px 细腻边框
- **深夜温室墨绿** `#12211D` — 深色页脚通栏与高对比度报价汇总弹窗头部

## 字体排版
- **建筑展示标题** — Fraunces（OFL），字重 500/600/700。请自托管字体文件。
- **界面控件与正文内容** — Plus Jakarta Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **尺寸测量、热工指标与 BOM 报价** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：全幅 100% 视口配置器工作台（最小高度 680px，桌面端高度 calc(100vh - 64px)），检查器内边距 16px–24px，控件卡片间距 12px，下方建筑规格区块垂直间距 72px。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 程序化 Three.js 建筑几何与离屏 HTML5 Canvas PBR 纹理（红雪松木纹、青石露台、人字拼橡木、陶土砖、灰泥墙面）配锐利 Lucide SVG 图标，零外部图片 URL。

## 形状与圆角
- 圆角规范：卡片与抽屉 14px，触感分段控件与材质色块 10px，镜头预设胶囊与状态标签 999px。（规范档位：`full`）

## 动效语言
- 带阻尼的平滑 OrbitControls，在室外 3/4、室内起居、俯视平面与暮色花园预设间执行 550ms cubic-out 镜头插值切换
- 实时 60fps 太阳轨迹光照扫描，拖动时间滑块时平滑更新平行光阴影矩阵、天空穹顶渐变与暮色室内吊灯暖光
- 弹性缓动推拉玻璃前门沿铝合金轨道实现 0% 至 100% 顺滑开合
- 检查器标签、材质色块与拨动开关具备 160ms 触感阻尼过渡，配可选轻柔 Web Audio 点击音
- 遵循 prefers-reduced-motion，镜头预设与标签指示器直接切换并关闭持续晃动

## 品牌语气
温暖人文、建筑感强、触感清晰、克制务实，深植于物理工艺与自然日光体验。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/3d-modular-glass-sunroom-planner · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
