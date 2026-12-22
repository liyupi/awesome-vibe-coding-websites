---
name: "系统架构图工作室"
name_en: "System Architecture Diagram Studio"
colors:
  proofing_desk_gray: "#F3F4F6"
  control_panel_white: "#FFFFFF"
  systems_slate_ink: "#0F172A"
  blueprint_cobalt: "#2563EB"
  latency_emerald: "#059669"
  studio_hairline: "#E5E7EB"
typography:
  studio_controls_crisp_node_component_titles: { family: "Inter", weights: [400, 500, 600, 700] }
  protocol_labels_grpc_p99_12ms_mermaid_code_px_specs: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "主视觉优先的实时校样画布（8 列）+ 结构化节点检查器（4 列），在 1440x900 桌面端利落贴合；在 390x844 移动端切换为清爽的纵向流。"
radius: "利落的 8px 工作室面板与 6px 架构层级卡片。"
---

# 系统架构图工作室 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **校样台灰** `#F3F4F6` — 中性工作室工作台背景
- **控制面板纯白** `#FFFFFF` — 右侧检查器栏、顶部工具栏与已保存架构图栏
- **系统石板墨** `#0F172A` — 利落的标签、工具栏标题与瑞士主题线条
- **蓝图钴蓝** `#2563EB` — 主「导出 2x PNG」行动按钮、当前选中节点外环与蓝图主题色
- **延迟翠绿** `#059669` — 快速路径延迟徽章与 Mermaid 复制成功提示
- **工作室细线** `#E5E7EB` — 利落的 1px 检查器面板边框

## 字体排版
- **工作室控件与清晰的节点组件标题** — Inter（OFL），字重 400/500/600/700。请自托管字体文件。
- **协议标签 `gRPC`、`p99 12ms`、Mermaid 代码与像素规格** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：主视觉优先的实时校样画布（8 列）+ 结构化节点检查器（4 列），在 1440x900 桌面端利落贴合；在 390x844 移动端切换为清爽的纵向流。
- 圆角：利落的 8px 工作室面板与 6px 架构层级卡片。

## 动效语言
- 开关可选节点、编辑延迟徽章或切换画幅预设时，实现 60fps 即时正交重排
- 导出完成后弹出利落的确认提示，汇报精确的导出像素分辨率（`已保存 3200 × 1800 px @ 2x PNG`）

## 视觉与图像风格
100% 锐利的程序化正交 SVG/Canvas 工程架构图与简洁几何图标。

## 品牌语气
瑞士工程蓝图般的清晰秩序——精准的正交连线、等宽协议标签、零干扰的校样画布，以及即点即得的导出体验。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/system-architecture-diagram-studio · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
