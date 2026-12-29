---
name: "触感物理交互 UI 实验场"
name_en: "Tactile Physics UI Playground"
colors:
  matte_aluminum: "#EFECE6"
  ceramic_tile: "#FAF9F6"
  anodized_ink: "#141518"
  safety_orange: "#E85D04"
  hardware_recess: "#1E2026"
  telemetry_emerald: "#10B981"
typography:
  studio_brand_widget_titles: { family: "Space Grotesk", weights: [500, 700] }
  controls_presets_drawer_labels: { family: "Inter", weights: [400, 500, 600] }
  physics_values_k_280_c_22_m_1_0_dial_numbers_code: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "64px 吸顶物理调参工作台顶栏（品牌标识、4 档手感预设、紧凑型刚度/阻尼/质量滑块 + 实时 96x28px SVG 脉冲曲线、音效开关），下方紧接规整的 4 列 × 260px 组件网格（间距 18px）。390x844 移动端垂直单列排布并保留易触控的拖拽区域。"
radius: "精密工业倒角：陶瓷卡片 18px、硬件凹槽 10px、磁吸胶囊按钮 999px。"
---

# 触感物理交互 UI 实验场 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **哑光原铝** `#EFECE6` — 温润触感工作室背景底色
- **素白陶瓷** `#FAF9F6` — 利落微浮的交互组件展台卡片
- **阳极深墨** `#141518` — 主要高对比排版文字与硬件表盘
- **安全橙** `#E85D04` — 激活态指示灯、弹簧脉冲曲线描边与工业硬件点缀
- **深灰凹槽** `#1E2026` — 深色内嵌轨道、键帽井槽与旋钮外壳
- **遥测翠绿** `#10B981` — 稳定归位状态与音效开启 LED 指示灯

## 字体排版
- **工作室品牌名与组件标题** — Space Grotesk（OFL），字重 500/700。请自托管字体文件。
- **控件、预设与抽屉标签** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **物理参数数值（k=280, c=22, m=1.0）、表盘刻度与代码片段** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：64px 吸顶物理调参工作台顶栏（品牌标识、4 档手感预设、紧凑型刚度/阻尼/质量滑块 + 实时 96x28px SVG 脉冲曲线、音效开关），下方紧接规整的 4 列 × 260px 组件网格（间距 18px）。390x844 移动端垂直单列排布并保留易触控的拖拽区域。
- 圆角：精密工业倒角：陶瓷卡片 18px、硬件凹槽 10px、磁吸胶囊按钮 999px。

## 动效语言
- 真实 60fps 弹簧-质量-阻尼物理模拟，全局调整刚度（Stiffness）、阻尼（Damping）或质量（Mass）时即时生效。
- 重力流体进度条呈现液面晃动谐波，拉丝金属卡片随指针呈现顺滑的 3D 透视倾角。
- 卡片堆叠、棘轮滚轮与惯性轮播均支持点击甩动与惯性滑行。

## 视觉与图像风格
100% 程序化生成的 CSS 工业硬件表面质感、SVG 脉冲响应曲线、拉丝金属渐变与 Lucide 图标。

## 品牌语气
博朗（Braun）式触感硬件温度：哑光陶瓷展台、安全橙点缀、听得见的机械精密感，绝无冗余修饰。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/tactile-physics-ui-playground · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
