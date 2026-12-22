---
name: "3D 参数化网壳应力 CAD"
name_en: "3D Parametric Gridshell Stress CAD"
colors:
  drafting_stone: "#F3F1EB"
  card_ivory: "#FFFFFF"
  structural_ink: "#141821"
  tension_cobalt: "#2563EB"
  compression_amber: "#F59E0B"
  yield_crimson: "#EF4444"
typography:
  swiss_technical_headings_topology_titles_and_studio_mark: { family: "Space Grotesk", weights: [500, 600, 700] }
  parametric_controls_material_selectors_and_bom_labels: { family: "Inter", weights: [400, 500, 600, 700] }
  stress_mpa_deflection_mm_l_410_ratio_tonnage_t_tco_e_and_member_forces_kn: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "精密 1440x900 瑞士工程工作站：48px 顶部拓扑/显示模式/主题/导出栏、全幅 3D 网壳视口附悬浮标定应力色标图例与实时工程规范校核 KPI 胶囊（`Max Δ 34mm · L/820 PASS · 41% Util · 18.4t`）、324px 右侧三标签检查器（“参数形态” / “荷载与 FEA” / “材料与碳排 BOM”）以及 92px 底部 18 秒阵风荷载扫频导演条。390x844 移动端将高亮网壳居中呈现于形态/FEA/BOM 标签页上方。"
radius: "瑞士技术克制：3px 工程控件、6px 检查器卡片、999px 显示模式胶囊。"
---

# 3D 参数化网壳应力 CAD — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **制图石白** `#F3F1EB` — 清爽瑞士浅色建筑视口与外框
- **卡片象牙白** `#FFFFFF` — 参数检查器、FEA 指标卡与弹窗底面
- **结构墨黑** `#141821` — 锐利主标题、暗黑模式背景与导出主按钮
- **受拉钴蓝** `#2563EB` — 标定有限元色阶的低应力/受拉端
- **受压琥珀** `#F59E0B` — 高应力轴向受压指示色
- **屈服绯红** `#EF4444` — 峰值利用率警报（>85% 屈服强度）

## 字体排版
- **瑞士技术标题、拓扑名称与品牌徽标** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **参数控件、材料选择器与 BOM 清单标签** — Inter（OFL），字重 400/500/600/700。请自托管字体文件。
- **应力 MPa、挠度 mm、L/410 挠跨比、吨位 t、tCO₂e 与杆件轴力 kN** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：精密 1440x900 瑞士工程工作站：48px 顶部拓扑/显示模式/主题/导出栏、全幅 3D 网壳视口附悬浮标定应力色标图例与实时工程规范校核 KPI 胶囊（`Max Δ 34mm · L/820 PASS · 41% Util · 18.4t`）、324px 右侧三标签检查器（“参数形态” / “荷载与 FEA” / “材料与碳排 BOM”）以及 92px 底部 18 秒阵风荷载扫频导演条。390x844 移动端将高亮网壳居中呈现于形态/FEA/BOM 标签页上方。
- 圆角：瑞士技术克制：3px 工程控件、6px 检查器卡片、999px 显示模式胶囊。

## 动效语言
- 每次拖动滑块时瞬时 60fps 参数化网格重生与实时 FEA 应力热力图刷新。
- 叠加未变形虚影参考线框的平滑放大结构挠度可视化。
- 在 18 秒阵风演示期间流畅扫过的动态 3D 荷载矢量箭头。

## 视觉与图像风格
100% 实时 Three.js 参数化 3D 网壳杆件、玻璃幕墙表皮、钢制铰接支座、荷载矢量箭头与标定 FEA 应力热力图。

## 品牌语气
苏黎世计算建筑学派：刀锋般精准的瑞士制图克制、明晰的荷载矢量表达与富有雕塑感的结构诚实性。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/3d-parametric-gridshell-stress-cad · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
