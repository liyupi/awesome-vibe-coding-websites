---
name: "移动端可展开物流进度时间轴卡片"
name_en: "Mobile Expandable Order Timeline Card"
rounded: "full"
colors:
  daylight_studio: "#F5F6F8"
  porcelain_card: "#FFFFFF"
  calm_mist_well: "#F1F4F8"
  precision_hairline: "#E2E7EF"
  transit_teal: "#0D9488"
  verified_emerald: "#10B981"
  horizon_indigo: "#4F46E5"
  deep_slate_ink: "#0F172A"
  calm_pewter: "#64748B"
typography:
  transit_status_checkpoint_titles_action_controls: { family: "Plus Jakarta Sans Variable", weights: [400, 500, 600, 700] }
  tracking_id_pill_relative_etas_code_snippet_drawer: { family: "JetBrains Mono Variable", weights: [400, 500, 600] }
spacing: "全视口居中弹性陈列舞台（min-h-[100dvh]，390px 移动端 px-4 py-6，1440px 桌面端 p-8），严格 0px 水平溢出。独立追踪卡片限宽 max-w-[404px] w-full，内边距 20px，里程碑行距 14px，折叠顶栏按钮、运单复制胶囊与推进模拟 CTA 触控热区均不小于 44px。"
radius: "追踪卡片外框 28px（rounded-[28px]），内部路线/进度面板 18px，运单号复制胶囊全胶囊圆角（9999px），状态徽标全胶囊圆角（9999px），操作按钮 14px，角落 Controls/Code 胶囊全胶囊圆角（9999px）。"
---

# 移动端可展开物流进度时间轴卡片 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **柔雾日光舞台** `#F5F6F8` — 纯净零装饰清爽浅色陈列舞台背景
- **瓷白卡片表面** `#FFFFFF` — 独立可展开追踪卡片底面，配克制多层浮雕投影
- **静雾浅灰槽** `#F1F4F8` — 运单号复制胶囊、路线条底托与未激活轨道凹槽
- **精密细描边** `#E2E7EF` — 分隔卡片顶栏、时间轴节点行与底部操作栏的 1px 建筑感细线
- **在途青碧** `#0D9488` — 发光激活态横向与竖向进度轨、实时站点信标与已完成节点
- **送达翡翠绿** `#10B981` — 签收完成状态徽标、终极对勾微光与复制成功确认高亮
- **地平靛蓝** `#4F46E5` — 次级宁静工作区强调色，用于始发路线标识与推进下一站主按钮
- **深岩墨黑** `#0F172A` — 核心状态标题、商品名称与已完成里程碑主文案
- **宁静锡灰** `#64748B` — 相对经过时长、待到达里程碑副文与次级说明文字

## 字体排版
- **在途状态、里程碑标题与操作按钮** — Plus Jakarta Sans Variable（OFL），字重 400/500/600/700。请自托管字体文件。
- **运单编号胶囊、相对预计到达时长与代码抽屉** — JetBrains Mono Variable（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：全视口居中弹性陈列舞台（min-h-[100dvh]，390px 移动端 px-4 py-6，1440px 桌面端 p-8），严格 0px 水平溢出。独立追踪卡片限宽 max-w-[404px] w-full，内边距 20px，里程碑行距 14px，折叠顶栏按钮、运单复制胶囊与推进模拟 CTA 触控热区均不小于 44px。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码绘制的宁静工作区卡片结构，包含发光 CSS/SVG 进度轨道、精密虚线待到达路径、动态矢量对勾与锐利 Lucide 图标。零位图与零外部文件。

## 形状与圆角
- 圆角规范：追踪卡片外框 28px（rounded-[28px]），内部路线/进度面板 18px，运单号复制胶囊全胶囊圆角（9999px），状态徽标全胶囊圆角（9999px），操作按钮 14px，角落 Controls/Code 胶囊全胶囊圆角（9999px）。（规范档位：`full`）

## 动效语言
- 点击摘要顶栏时，通过 Motion 弹簧高度与透明度动画（stiffness 340、damping 32、mass 0.85）丝滑折叠或展开 5 节点竖向时间轴，同步驱动箭头图标 180deg 翻转
- 顶部横向进度轨道沿 5 个里程碑平滑插值宽度（15% -> 35% -> 55% -> 78% -> 100%），并在已填充段上持续掠过柔和青碧微光流
- 竖向时间轴连接线平滑向下延伸至当前活跃站点，新完成的节点绘制 SVG 对勾描边（260ms ease-out），当前活跃节点散发 2.2s 柔和呼吸光环脉冲
- 点击运单号胶囊后，复制图标即时形变为翡翠绿对勾并显示「已复制」确认标签，维持 1.8 秒后平滑恢复原状
- 全部动效严格遵循 prefers-reduced-motion，在减弱动效偏好下关闭持续脉冲与弹簧高度位移动画，改用干脆利落的即时状态切换

## 品牌语气
沉静克制、结构清晰、可靠安心、利落易扫读。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/mobile-expandable-order-timeline-card · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
