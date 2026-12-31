---
name: "浏览器 3D 设备样机场景工作室"
name_en: "Browser 3D Device Mockup Scene Studio"
rounded: "full"
colors:
  obsidian_stage_ground: "#06080E"
  frosted_carbon_glass: "#0E131F"
  elevated_slate_surface: "#161D2E"
  titanium_ink: "#F3F6FC"
  steel_mist: "#8E99B2"
  electric_cyan_rim: "#22D3EE"
  cinema_coral_amber: "#F97316"
  studio_violet_glow: "#818CF8"
  render_emerald: "#10B981"
typography:
  display_studio_headers: { family: "Space Grotesk", weights: [500, 600, 700] }
  interface_controls_body: { family: "Plus Jakarta Sans", weights: [400, 500, 600] }
  numeric_telemetry_sliders_export_specs: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "紧凑的深色工作室桌面网格：顶部 56px 悬浮磨砂玻璃栏，主视口舞台占满除顶栏外的全部高度并搭配右侧 344px 固定磨砂玻璃检查器栏（内部 16px 内边距、12px 控件组间距、8px 胶囊间距），首屏下方衔接 64px 上下留白的发布大片配方陈列带。"
radius: "精密机加工几何圆角：外层玻璃面板与配方卡 16px，分段控件组与拖放上传区 12px，按钮与色块 8px，视口悬浮 HUD 胶囊 9999px。"
---

# 浏览器 3D 设备样机场景工作室 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **深曜石舞台底色** `#06080E` — 应用主画布、深邃电影暗角与 WebGL 舞台视觉锚点
- **磨砂碳黑玻璃** `#0E131F` — 半透明背景模糊检查器面板、悬浮 HUD 胶囊与卡片（rgba(14,19,31,0.82) 搭配 1px rgba(255,255,255,0.09) 细描边）
- **悬浮板岩表层** `#161D2E` — 交互控制胶囊、设备贴图槽位卡片与激活态分段标签
- **钛白主墨色** `#F3F6FC` — 主标题、控件标签、数值读数与激活态文字（深色背景下达 WCAG AAA 对比度）
- **冷钢微雾灰** `#8E99B2` — 次级说明、滑块单位与辅助提示文案（符合 WCAG AA 对比度标准）
- **电光青轮廓光** `#22D3EE` — 摄影棚主轮廓光、激活预设高亮、焦点描边与交互滑块填充
- **电影珊瑚橙** `#F97316` — 3D 主舞台逆向轮廓暖光、录制状态徽标与主要导出操作高亮
- **影棚紫罗兰辉光** `#818CF8` — 氛围网格渐变光晕与次级布光情绪点缀
- **渲染翡翠绿** `#10B981` — 导出完成提示、60fps 运行状态灯与自定义截图映射成功反馈

## 字体排版
- **展示标题与工作室抬头** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **界面控件与正文说明** — Plus Jakarta Sans（OFL），字重 400/500/600。请自托管字体文件。
- **数值遥测、滑块刻度与导出规格** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与布局
- 间距系统：紧凑的深色工作室桌面网格：顶部 56px 悬浮磨砂玻璃栏，主视口舞台占满除顶栏外的全部高度并搭配右侧 344px 固定磨砂玻璃检查器栏（内部 16px 内边距、12px 控件组间距、8px 胶囊间距），首屏下方衔接 64px 上下留白的发布大片配方陈列带。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 程序化 WebGL 3D 硬件模型、拉丝金属 CanvasTexture PBR 粗糙度/凹凸贴图、网格渐变摄影棚背景与 4 套高清晰 2x 程序化 Canvas2D UI 界面作品（脉动分析、以太 IDE、至日支付、韵律音频），并支持用户自定义 PNG/JPG/WebP 截图实时映射。零外部图库照片、零 HDRI/EXR 下载、零真实硬件品牌标志。

## 形状与圆角
- 圆角规范：精密机加工几何圆角：外层玻璃面板与配方卡 16px，分段控件组与拖放上传区 12px，按钮与色块 8px，视口悬浮 HUD 胶囊 9999px。（规范档位：`full`）

## 动效语言
- 在悬浮双机、等轴测矩阵、戏剧低仰角与轨道旋转台 4 套预设间切换时，镜头坐标与设备空间姿态执行 650ms 临界阻尼三次/指数平滑过渡。
- 悬浮设备持续保持柔和的零重力微漂浮（2.4px 垂直正弦起伏与 0.8deg 轻缓摆动），在开启 prefers-reduced-motion 或暂停旋转台时平滑静止。
- 设备屏幕表面覆盖对角线光泽玻璃反射高光，随用户拖拽旋转 3D 镜头或调节主光方位角自然流转。
- 触发 4K PNG 导出时取景框四周闪现 160ms 光学相机快门环；录制 60fps WebM 旋转视频时显示实时脉动珊瑚红录制灯与环形进度指示。

## 品牌语气
电影感、建筑几何感、精密工程化的深色玻璃工业设计工作室——克制自信、双色高光点缀、零营销废话。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/browser-3d-mockup-device-scene-studio · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
