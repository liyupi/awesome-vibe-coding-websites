---
name: "移动端实时配送骑手追踪卡片组件"
name_en: "Mobile Live Delivery Rider Tracker Card"
rounded: "full"
colors:
  cool_daylight_stage: "#F5F7FA"
  pure_glass_card: "#FFFFFF"
  cartographic_block_tint: "#EAF0F6"
  hairline_mist_border: "#E2E8F0"
  route_emerald: "#10B981"
  emerald_soft_wash: "#ECFDF5"
  slate_ink_primary: "#0F172A"
  calm_slate_muted: "#64748B"
  origin_amber_dot: "#F59E0B"
typography:
  status_headlines_milestones_courier_strip: { family: "Plus Jakarta Sans Variable", weights: [500, 600, 700] }
  eta_countdown_distance_order_tag_code_drawer: { family: "JetBrains Mono", weights: [500, 600] }
spacing: "视口占满 100svh 并铺满纯色 #F5F7FA 画布，采用居中弹性布局与 12px 水平安全内边距（px-3），确保最大宽度 max-w-[392px] 的追踪卡片在 390px 移动端下严格 0px 水平溢出。矢量地图页头高 208px；卡片主体内边距为左右 20px、上下 18px，状态标题、4 步里程碑轨道、骑手信息条与底部实时拖曳条之间保持 16px 垂直节奏。"
radius: "外层追踪卡片 28px（rounded-[28px]），地图悬浮 ETA 药丸 9999px，骑手信息内嵌卡片 18px（rounded-[18px]），通话/消息微交互按钮 9999px，快捷回复芯片 9999px，右下角 Controls 与 Code 胶囊 9999px，可折叠面板 20px。"
---

# 移动端实时配送骑手追踪卡片组件 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **冷调日光舞台** `#F5F7FA` — 铺满全视口的纯净零装饰清透日光工作台底色
- **纯白磨砂卡片** `#FFFFFF` — 悬浮追踪主卡片表面与地图悬浮磨砂徽章填充，配细腻高光描边
- **制图街区浅灰** `#EAF0F6` — 柔和的建筑矢量城市街区块、公园轮廓与沉静的骑手信息内嵌底色
- **极细雾灰描边** `#E2E8F0` — 1px 利落结构分割线、卡片外轮廓描边与未行驶路段轨道色
- **轨迹翡翠绿** `#10B981` — 核心实时已行驶路线弧、已达里程碑填充、ETA 脉冲指示点与送达确认徽章
- **翡翠柔光浅底** `#ECFDF5` — 实时 ETA 状态标签底色、骑手定位柔光晕与已送达确认芯片底色
- **深岩板主墨色** `#0F172A` — 核心状态大标题、骑手姓名、实时 ETA 分钟数与深色矢量骑手徽章主体
- **沉静岩灰次文字** `#64748B` — 次级订单摘要、载具备注、未激活里程碑标签与剩余距离说明
- **起点琥珀暖点** `#F59E0B` — 暖色出餐商家起点坐标针与备餐阶段高亮提示

## 字体排版
- **状态标题、里程碑节点与骑手信息条** — Plus Jakarta Sans Variable（OFL），字重 500/600/700。请自托管字体文件。
- **ETA 倒计时、距离数值、订单编号与代码抽屉** — JetBrains Mono（OFL），字重 500/600。请自托管字体文件。

## 间距与布局
- 间距系统：视口占满 100svh 并铺满纯色 #F5F7FA 画布，采用居中弹性布局与 12px 水平安全内边距（px-3），确保最大宽度 max-w-[392px] 的追踪卡片在 390px 移动端下严格 0px 水平溢出。矢量地图页头高 208px；卡片主体内边距为左右 20px、上下 18px，状态标题、4 步里程碑轨道、骑手信息条与底部实时拖曳条之间保持 16px 垂直节奏。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 原创代码绘制的浅色建筑制图感 SVG 街道地图（圆角城市街区、主干道网、柔和浅绿公园地块、拐角河湾、商家起点节点、目的地住宅信标及原创几何骑手徽章头像）。零照片、零远程地图瓦片、零虚假手机边框。

## 形状与圆角
- 圆角规范：外层追踪卡片 28px（rounded-[28px]），地图悬浮 ETA 药丸 9999px，骑手信息内嵌卡片 18px（rounded-[18px]），通话/消息微交互按钮 9999px，快捷回复芯片 9999px，右下角 Controls 与 Code 胶囊 9999px，可折叠面板 20px。（规范档位：`full`）

## 动效语言
- 连续骑手路线滑行：通过 60fps requestAnimationFrame 平滑插值驱动圆形骑手标记沿 SVG 街道曲线行进，同步更新翡翠绿 stroke-dashoffset 轨迹尾迹、细微航向旋转与实时 ETA 分钟数。
- 实时信标与 ETA 脉冲：骑手标记周围持续扩散双层半透明翡翠绿同心圆脉冲波（2.2s ease-out infinite），悬浮 ETA 药丸实时圆点轻柔呼吸。
- 里程碑点击缓动：点击任意 4 个里程碑节点时，在 520ms cubic-bezier(0.22, 1, 0.36, 1) 内平滑缓动进度至对应检查点（10%、34%、68%、100%）并滑移连接进度条。
- 内联微交互托盘展开：点击消息或通话按钮以 240ms 高度/透明度弹簧过渡展开下方紧凑磨砂托盘，呈现律动通话声波条或即时快捷回复回执。
- 在 prefers-reduced-motion: reduce 模式下，持续信标脉冲与自动插值优雅降级为利落的即时节点跳转与高对比度静态指示。

## 品牌语气
清透日光磨砂质感、沉静工作台般的秩序精度、令人安心的翡翠绿物流遥测体验。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/mobile-live-delivery-rider-tracker-card · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
