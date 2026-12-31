---
name: "3D 服饰卫衣印花工作室"
name_en: "3D Apparel Hoodie Print Studio"
rounded: "full"
colors:
  cyclorama_obsidian: "#0B0B0D"
  atelier_graphite: "#121216"
  tactile_slate: "#1A1A21"
  seam_hairline: "#2B2B35"
  chalk_ivory: "#F4F1EA"
  muted_ash: "#9895A1"
  signal_vermilion: "#F05A28"
  acid_volt: "#D4F34A"
  warm_tungsten: "#E8C088"
  ice_rim: "#7AB8F5"
typography:
  studio_wordmark_garment_titles_and_lookbook_export_headers: { family: "Syne", weights: [600, 700] }
  inspector_controls_swatch_names_upload_prompts_and_navigation_labels: { family: "Inter", weights: [400, 500, 600] }
  gsm_garment_weights_pigment_hex_codes_uv_x_y_scale_coordinates_and_60fps_webm_telemetry: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "基于 4px 网格的编辑级制衣工坊比例：56px 顶栏、满幅左侧 68% 3D 影棚舞台搭配右侧 380px–420px 停靠检视面板、16px 面板内边距，圆形染剂色卡与精密滑块四周留白充裕。"
radius: "触感工坊几何圆角：舞台悬浮 HUD 胶囊与弹窗卡片 12px，图案缩略瓷砖与服装版型选择器 10px，分段开关与操作按钮 8px，水洗矿染色卡圆片与状态点 999px。"
---

# 3D 服饰卫衣印花工作室 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **影棚黑曜** `#0B0B0D` — 暗房主背景与 3D 摄影棚无缝背景墙底色
- **工坊石墨** `#121216` — 顶部命令栏、右侧停靠配置检视面板与导出抽屉表面
- **触感板岩** `#1A1A21` — 凸起色卡凹槽、分段切换开关、拖拽上传卡片与舞台悬浮胶囊
- **车缝细线** `#2B2B35` — 1px 缝线感结构边框、滑块轨道与面板分隔线
- **粉笔象牙** `#F4F1EA` — 编辑感主文字、服装标题、激活按钮文案与高对比图案描边
- **柔雾暖灰** `#9895A1` — 次级标签、克重 GSM 读数、UV 坐标参数与辅助提示
- **织标朱红** `#F05A28` — 品牌主织标强调色、激活色卡光环、主导出 CTA 与当前印花区标识
- **酸性电柠** `#D4F34A` — 街头潮牌次强调色，用于 60fps 录制脉冲、发泡印徽标与核心矢量图案高光
- **暖钨棚光** `#E8C088` — 棚拍主柔光箱暖调高光与拉丝金属抽绳绳头光泽
- **冰蓝轮廓** `#7AB8F5` — 棚拍冷调逆光轮廓强调与 UV 线框检视覆盖色

## 字体排版
- **工作室标识、服装标题与型录导出主标** — Syne（OFL），字重 600/700。请自托管字体文件。
- **检视面板控件、染剂名称、上传引导与导航标签** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **面料克重 GSM、染剂 HEX 色值、UV X/Y/缩放坐标与 60fps WebM 遥测读数** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：基于 4px 网格的编辑级制衣工坊比例：56px 顶栏、满幅左侧 68% 3D 影棚舞台搭配右侧 380px–420px 停靠检视面板、16px 面板内边距，圆形染剂色卡与精密滑块四周留白充裕。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 程序化 WebGL 3D 服装几何体、高分辨率 HTML5 CanvasTexture 棉质毛圈织纹/罗纹针织/酵素水洗矿染/丝网 UV 印花合成、6 款以清晰 Canvas/SVG 路径绘制的原创街头矢量图案、自定义内联 SVG 几何品牌标与 Lucide 矢量图标。零外部图片、零远程 HDRI、零真实服饰品牌。

## 形状与圆角
- 圆角规范：触感工坊几何圆角：舞台悬浮 HUD 胶囊与弹窗卡片 12px，图案缩略瓷砖与服装版型选择器 10px，分段开关与操作按钮 8px，水洗矿染色卡圆片与状态点 999px。（规范档位：`full`）

## 动效语言
- 切换机位预设（3/4 主角、正面、背面、袖口）或选中不同印花分区时，执行 420ms 缓出阻尼 3D OrbitControls 镜头插值。
- 服装具备细微呼吸悬浮感与可选电动 360° 转台自旋（支持 0.5x、1x、2x 转速），用户拖拽时平滑暂停。
- 色卡、图案卡与导出按钮采用 97% 按压阻尼与 160ms 边框提亮响应，并可搭配柔和的 Web Audio 快门/微动音效。
- 完整响应 prefers-reduced-motion，开启后关闭待机自动旋转并使机位切换即时定格，同时保留完整手动拖拽旋转与 WebM 转台导出功能。

## 品牌语气
触感奢华街头制衣工坊——深沉暗房棚拍光影、精密服装工艺规格排版、真实棉织物肌理与干脆的硬件级交互阻尼。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/browser-3d-apparel-hoodie-print-studio · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
