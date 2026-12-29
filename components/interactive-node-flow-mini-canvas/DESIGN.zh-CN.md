---
name: "交互式节点流迷你画布"
name_en: "Interactive Node Flow Mini Canvas"
rounded: "full"
colors:
  studio_obsidian: "#0A0B0F"
  frame_graphite: "#0E1118"
  node_slate: "#141923"
  metallic_edge: "#242C3D"
  pulse_emerald: "#10B981"
  telemetry_cyan: "#22D3EE"
  signal_amber: "#F59E0B"
  ink_primary: "#F1F5F9"
  ink_muted: "#94A3B8"
typography:
  component_node_headings: { family: "Space Grotesk", weights: [500, 600, 700] }
  ui_controls_status_badges: { family: "Inter", weights: [400, 500, 600] }
  endpoints_latencies_json_inspector_code_drawer: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "全视口 Flex 居中舞台（min-h-screen w-full p-4 md:p-8），无页面页眉或页脚。桌面端画布外框尺寸为 min(94vw, 1080px) 宽 × min(82vh, 650px) 高；内置工具栏高度 48px；交互图谱区高度约 440px 并铺设 20px 点阵；底部停靠载荷检视条高度 156px（可折叠）。移动端（< 768px）切换为单栏自适应画框（w-full max-w-[366px]，零横向溢出），节点垂直排列间距 52px。"
radius: "外层画布框 20px，可拖拽节点卡片 14px，底部停靠检视器容器 12px，工具栏按钮与状态胶囊 9999px（全圆角），端口插座 9999px（10px 圆形）。"
---

# 交互式节点流迷你画布 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **舞台黑曜石** `#0A0B0F` — 全视口零外框工作室舞台背景与建筑感点阵底纹
- **画框石墨灰** `#0E1118` — 主迷你画布容器表面底色，辅以柔和中心径向微光
- **节点深岩蓝** `#141923` — 可拖拽节点卡片表面与底部停靠载荷检视面板
- **金属细边** `#242C3D` — 锐利 1px 金属感节点边框、端口插座外环与静息态贝塞尔轨线
- **脉冲翡翠绿** `#10B981` — 主按钮「运行流水线」、完成态节点状态环与输出信号光束
- **遥测青光** `#22D3EE` — 发光数据包核心、选中态节点边缘辉光、激活态贝塞尔轨迹与 JSON 键名
- **信号琥珀** `#F59E0B` — 故障模拟徽章、JSON 数值高亮与告警指示状态
- **主墨色** `#F1F5F9` — 节点标题、主按钮高对比文字与工具栏核心文案
- **次级墨灰** `#94A3B8` — 等宽节点副标题、延迟单位与次级元数据

## 字体排版
- **组件与节点标题** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **界面控件与状态徽章** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **接口路径、延迟数值、JSON 检视器与代码抽屉** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与布局
- 间距系统：全视口 Flex 居中舞台（min-h-screen w-full p-4 md:p-8），无页面页眉或页脚。桌面端画布外框尺寸为 min(94vw, 1080px) 宽 × min(82vh, 650px) 高；内置工具栏高度 48px；交互图谱区高度约 440px 并铺设 20px 点阵；底部停靠载荷检视条高度 156px（可折叠）。移动端（< 768px）切换为单栏自适应画框（w-full max-w-[366px]，零横向溢出），节点垂直排列间距 52px。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 代码绘制矢量界面：锐利 1px 金属细边、带荧光渐变与微光滤镜的内联 SVG 三次贝塞尔连线、几何点阵背景及 Lucide 矢量图标，无任何外部图片或摄影素材。

## 形状与圆角
- 圆角规范：外层画布框 20px，可拖拽节点卡片 14px，底部停靠检视器容器 12px，工具栏按钮与状态胶囊 9999px（全圆角），端口插座 9999px（10px 圆形）。（规范档位：`full`）

## 动效语言
- 节点拖拽期间以 60fps 直接按实时坐标重算纯 SVG 三次贝塞尔连线，无过渡延迟。
- 发光数据包光球结合柔和径向滤镜与渐隐拖尾虚线，通过 requestAnimationFrame 沿三次贝塞尔方程持续行进（静息周期 3.0s，流水线执行期间加速为 0.45s 高亮脉冲）。
- 流水线顺序回放依次点燃节点 1 -> 2 -> 3 -> 4，运行中节点呈现旋转青绿锥形边框辉光，完成后以 220ms cubic-bezier(0.22, 1, 0.36, 1) 轻弹切换翡翠绿对勾并滚动显示毫秒耗时。
- 点击重置布局时以 360ms cubic-bezier(0.22, 1, 0.36, 1) 平滑插值将拖散的节点归位至标准错落坐标。
- 所有动效均尊重 prefers-reduced-motion，在减少动态偏好下停用常驻数据包动画，执行高亮改为干脆的即时状态切换。

## 品牌语气
精密技术仪器——锐利、具触觉反馈、在黑曜石底色上泛光、克制且高度可读。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/interactive-node-flow-mini-canvas · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
