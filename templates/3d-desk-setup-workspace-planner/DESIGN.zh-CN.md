---
name: "3D 桌面配置工作区规划器"
name_en: "3D Desk Setup Workspace Planner"
colors:
  studio_charcoal: "#121315"
  anodized_surface: "#1B1D21"
  warm_alabaster: "#F2EFE9"
  tungsten_amber: "#E59A4B"
  walnut_brass: "#9E7854"
  steel_hairline: "#2C3037"
typography:
  brand_wordmark_setup_titles_section_headings: { family: "Space Grotesk", weights: [500, 600, 700] }
  configurator_controls_options_descriptions: { family: "Inter", weights: [400, 500, 600] }
  desk_height_cm_user_height_ergonomic_angles_dimensions_bom_price: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "1440x900 桌面端采用 64/36 工作室分屏布局：顶部 54px 顶栏（品牌、4 套配置预设、声音开关、导出 PNG/规格单），左侧 64% 沉浸式 3D 舞台配悬浮坐/站升降控制坞 + 相机视角预设 + 灯光氛围栏，右侧 36% 清晰分页配置器（桌体与饰面 / 显示与外设 / 人体工学 / 物料清单）。移动端（390x844）顶部展示 46vh 3D 舞台及紧凑坐/站胶囊，下方整齐堆叠配置器标签页。"
radius: "精密机加工硬件质感：选项卡片 8px、舞台悬浮控制坞 12px、灯光与相机胶囊 999px。"
---

# 3D 桌面配置工作区规划器 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **工作室炭黑** `#121315` — 主氛围深色工作室画布背景
- **阳极氧化面板灰** `#1B1D21` — 右侧配置器机架与悬浮控制胶囊
- **暖雪花石白** `#F2EFE9` — 主体清晰 UI 文案与遥测数字
- **钨丝琥珀** `#E59A4B` — 当前桌高强调色、人体工学达标高亮及暖色工作室光效提示
- **胡桃黄铜** `#9E7854` — 材质徽章点缀与细腻分割线
- **精钢细线** `#2C3037` — 1px 工程边框与控件外框

## 字体排版
- **品牌字标、配置标题与区块主标题** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **配置器控件、选项与说明文案** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **桌面高度（cm）、用户身高、人体工学角度、尺寸规格与 BOM 价格** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：1440x900 桌面端采用 64/36 工作室分屏布局：顶部 54px 顶栏（品牌、4 套配置预设、声音开关、导出 PNG/规格单），左侧 64% 沉浸式 3D 舞台配悬浮坐/站升降控制坞 + 相机视角预设 + 灯光氛围栏，右侧 36% 清晰分页配置器（桌体与饰面 / 显示与外设 / 人体工学 / 物料清单）。移动端（390x844）顶部展示 46vh 3D 舞台及紧凑坐/站胶囊，下方整齐堆叠配置器标签页。
- 圆角：精密机加工硬件质感：选项卡片 8px、舞台悬浮控制坞 12px、灯光与相机胶囊 999px。

## 动效语言
- 双电机桌腿立柱在坐姿（73 cm）与站姿（112 cm）间采用物理缓动平滑升降，并伴随实时 LED 毫米级高度读数跳动。
- Three.js 相机在「主视觉 3/4」「坐姿第一视角」「人体工学侧视图」与「俯视平铺视角」之间平滑滑移切换。
- 环境工作室灯光在「自然日光（5600K）」「黄金黄昏（3600K）」与「深夜工作室（氛围 LED + 自发光屏幕 + 屏幕挂灯）」之间实时淡入淡出过渡。

## 视觉与图像风格
100% 程序化 Three.js 家具与电子外设模型、Canvas 渲染的 PBR 木纹材质以及高清显示器 IDE/设计 UI 屏幕画面。

## 品牌语气
富有触感的北欧工业设计、严谨专业的人体工学工程感、静谧温暖的工作室氛围。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/3d-desk-setup-workspace-planner · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
