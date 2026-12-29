---
name: "3D 限量球鞋定制发售旗舰店"
name_en: "3D Limited Sneaker Customizer Drop Store"
rounded: "none"
colors:
  gallery_obsidian: "#080A0D"
  studio_concrete_stage: "#12161D"
  tactical_charcoal_seam: "#242B36"
  titanium_chalk_ink: "#F3F5F8"
  titanium_silver: "#9AA5B4"
  electric_volt_lime: "#C8FF2E"
  kinetic_cyan_rim: "#38BDF8"
  scarcity_amber: "#F59E0B"
typography:
  condensed_runway_display_headlines_model_titles_and_bold_drop_banners: { family: "Barlow Condensed", weights: [600, 700, 800] }
  configurator_ui_material_descriptions_preset_copy_and_checkout_drawer_forms: { family: "Inter", weights: [400, 500, 600] }
  live_drop_countdown_shoe_weight_g_energy_return_size_matrices_and_serial_pass_codes: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "紧致利落的画廊工程精度：1400px 最大宽度棚拍容器，移动端 16px / 桌面端 32px 外边距，首屏高密度触控定制网格，下方秀场预设、生物力学解剖与发售规格表之间以 88px–112px 垂直节奏区隔。"
radius: "战术工业几何感：尺码格、材质芯片与规格矩阵采用 4px 锐利微圆角，3D 棚拍视口与预设卡片采用 12px 倒角框，仅在灯光方案切换与状态徽章使用 9999px 全圆角胶囊。"
---

# 3D 限量球鞋定制发售旗舰店 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **画廊黑曜石** `#080A0D` — 深邃暗黑秀场主画布与高对比度发售旗舰店底色
- **棚拍清水泥** `#12161D` — 悬浮 3D 展台底座面板、定制操控坞、秀场预设卡与结账抽屉表面
- **战术炭灰缝** `#242B36` — 利落的 1px 结构发丝边框、遥测分割线与未选中尺码格
- **钛白展示墨** `#F3F5F8` — 深色界面上的高对比度窄体展示标题与主正文墨色
- **切削钛合金银** `#9AA5B4` — 次级工程注释、单位标签、坐标刻度与金属质感硬件装饰色
- **高压伏特青柠** `#C8FF2E` — 标志性动能主强调色，用于抢购行动按钮、3D 激活分区光环、推进遥测条与倒计时脉冲点
- **动能青蓝轮廓** `#38BDF8` — 次级战术棚拍轮廓光强调色、气流矢量高亮与碳板抗扭刚度指标
- **稀缺警戒琥珀** `#F59E0B` — 低库存尺码提醒角标（「仅剩 2 双」）与限量批次状态标签

## 字体排版
- **窄体秀场展示标题、鞋款主标与硬核发售横幅** — Barlow Condensed（OFL），字重 600/700/800。请自托管字体文件。
- **定制面板控件、材质说明、预设文案与结账抽屉表单** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **实时发售倒计时、单鞋克重 (g)、能量回弹率 %、尺码矩阵与序列通行证号** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：紧致利落的画廊工程精度：1400px 最大宽度棚拍容器，移动端 16px / 桌面端 32px 外边距，首屏高密度触控定制网格，下方秀场预设、生物力学解剖与发售规格表之间以 88px–112px 垂直节奏区隔。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 程序化 Three.js WebGL 雕塑感性能跑鞋几何体，搭配本地合成的 HTML5 CanvasTexture 针织、碳纤编织、防撕裂网格与微绒 PBR 贴图及本地 RoomEnvironment 反射，再辅以原创内联 SVG 等轴配色徽章与生物力学纵剖蓝图。零外部 3D 模型、零 HDRI、零实拍照片。

## 形状与圆角
- 圆角规范：战术工业几何感：尺码格、材质芯片与规格矩阵采用 4px 锐利微圆角，3D 棚拍视口与预设卡片采用 12px 倒角框，仅在灯光方案切换与状态徽章使用 9999px 全圆角胶囊。（规范档位：`none`）

## 动效语言
- 带惯性阻尼的 Three.js 指针拖拽环绕旋转、平滑镜头视角 slerp/lerp 切换，以及点击任意 3D 鞋身分区时的微弱自发光脉冲反馈
- 覆盖全部 5 个雕塑鞋身区的瞬时 PBR 材质与程序化画布纹理热切换，同步平滑过渡棚拍灯光方案
- 每当更换材质时平滑滑动的生物力学遥测能量条（克重、能量回弹、抗扭刚度）
- 与部件说明卡严格联动的 SVG 解剖蓝图热点光晕点亮动效
- 极致跟手的右侧滑出限量结账抽屉（240ms cubic-bezier(0.22, 1, 0.36, 1)），在移动端无缝化身为全宽底部/侧滑面板

## 品牌语气
凌厉、充满动能、画廊级机能街头美学——极具冲击力的窄体秀场展示标题搭配严谨真实的生物力学工程遥测数据。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/3d-limited-sneaker-customizer-drop-store · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
