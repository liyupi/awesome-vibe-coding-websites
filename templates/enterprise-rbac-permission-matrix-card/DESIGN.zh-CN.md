---
name: "企业级 RBAC 权限矩阵卡片"
name_en: "Enterprise RBAC Permission Matrix Card"
rounded: "full"
colors:
  warm_parchment: "#F6F2EB"
  soft_linen: "#FFFDF9"
  sand_tint: "#F2ECE1"
  espresso_ink: "#231B15"
  warm_umber: "#66584B"
  stone_divider: "#E5DCCD"
  terracotta_amber: "#C85A2B"
  forest_moss: "#2D6A4F"
  ochre_gold: "#B87D14"
  deep_espresso_stage: "#1A1512"
typography:
  card_display_heading: { family: "Fraunces", weights: [500, 600] }
  ui_controls_permission_copy: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  scope_keys_counters_tsx_code: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "工作室画布桌面端内边距 24px、移动端 16px；居中 RBAC 卡片最大宽度 740px，卡片头尾内边距 24px，分组纵向节奏 14px–16px，紧凑行距 10px，使默认展开态矩阵在 1440x900 视口内留有充裕的暖羊皮纸呼吸空间。"
radius: "卡片外框 20px，内部预设分段栏与差异提示条 12px，触感开关轨道与角色计数胶囊 9999px，操作按钮 10px，代码抽屉面板 16px。"
---

# 企业级 RBAC 权限矩阵卡片 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **暖羊皮纸** `#F6F2EB` — 围绕居中 RBAC 卡片的纯色零干扰工作室画布背景
- **柔亚麻白** `#FFFDF9` — 主独立卡片表面及浮层代码抽屉背景
- **浅沙底色** `#F2ECE1` — 权限分组标题条、关闭态开关轨道、预设分段槽及悬停行底色
- **深焙墨黑** `#231B15` — 主衬线标题、权限项名称、角色列标题及深色主按钮
- **暖棕灰** `#66584B` — 次级权限说明、等宽权限键名与辅助元信息标签
- **石灰细线** `#E5DCCD` — 卡片外框、矩阵行分隔及控制胶囊的 1px 精致描边
- **陶土琥珀** `#C85A2B` — 管理员与编辑角色开启态开关轨道、主保存策略按钮及激活焦点环
- **森苔绿** `#2D6A4F` — 观察者开启态开关轨道、已保存确认胶囊及覆盖校验指示
- **赭石金** `#B87D14` — 分组半选态总开关填充、未保存差异指示圆点及待保存变更徽章
- **深焙暗室** `#1A1512` — 仅通过右下角预览工具胶囊切换的可选深色画布模式

## 字体排版
- **卡片展示标题** — Fraunces（OFL），字重 500/600。请自托管字体文件。
- **界面控件与权限文案** — Plus Jakarta Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **权限键名、计数与 TSX 代码** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与布局
- 间距系统：工作室画布桌面端内边距 24px、移动端 16px；居中 RBAC 卡片最大宽度 740px，卡片头尾内边距 24px，分组纵向节奏 14px–16px，紧凑行距 10px，使默认展开态矩阵在 1440x900 视口内留有充裕的暖羊皮纸呼吸空间。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：纯代码绘制的精细 UI 组件工艺，采用 Lucide 图标（ShieldCheck、PenLine、Eye、ChevronDown、RotateCcw、Check、SlidersHorizontal、Volume2、VolumeX、Code2、Copy、Sun、Moon）搭配自定义 SVG 半选横杠与柔和纸质感层次，零外部照片或位图依赖。

## 形状与圆角
- 圆角规范：卡片外框 20px，内部预设分段栏与差异提示条 12px，触感开关轨道与角色计数胶囊 9999px，操作按钮 10px，代码抽屉面板 16px。（规范档位：`full`）

## 动效语言
- 开关滑块位移采用清脆的物理弹簧参数（stiffness: 520, damping: 32, mass: 0.7），并在按下瞬间叠加 90ms 滑块横向微拉伸按压段落感。
- 点击分组级联总开关时，该角色列下的子权限开关以 28ms 错峰涟漪依次切换。
- 可折叠权限分组采用 220ms cubic-bezier(0.22, 1, 0.36, 1) 平滑过渡高度与透明度，并联动箭头旋转。
- 底部未保存差异操作栏在平静审计摘要、赭石金待保存变更栏（数字徽章平滑滚动）与持续 1800ms 的森苔绿保存确认态之间无缝形变。
- 全部动效严格遵循 prefers-reduced-motion，开启减少动态效果时干净切换为即时状态。

## 品牌语气
温润、专业、具触感且克制考究——将人文编辑排版清晰度与企业级安全控制精度融为一体。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/enterprise-rbac-permission-matrix-card · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
