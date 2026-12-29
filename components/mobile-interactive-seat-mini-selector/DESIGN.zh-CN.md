---
name: "移动端交互式迷你选座矩阵"
name_en: "Mobile Interactive Seat Mini Selector"
rounded: "full"
colors:
  obsidian_stage: "#090A0E"
  matte_charcoal_card: "#11131A"
  seat_well_slate: "#1A1E2B"
  hairline_graphite: "#272C3D"
  electric_cobalt: "#3B82F6"
  amber_lounge: "#F59E0B"
  emerald_hold: "#10B981"
  pure_porcelain_ink: "#F8FAFC"
  cool_pewter: "#8892A6"
typography:
  component_headers_labels_cta: { family: "Inter Variable", weights: [500, 600, 700] }
  seat_codes_prices_row_indices_code_drawer: { family: "JetBrains Mono Variable", weights: [400, 500, 600] }
spacing: "视口居中单舞台弹性画布（min-h-[100dvh]，390px 移动端 px-4 py-6，1440px 桌面端 p-8），严格 0px 水平溢出。组件卡片限宽 max-w-[408px] w-full，内边距 20px，紧凑座位按钮 32px–36px 见方，行距 8px，中央预留清晰 18px 过道分隔。"
radius: "选座卡片外框 28px（rounded-[28px]），定制座位图形上圆角 8px / 下圆角 4px 勾勒影院靠背轮廓，图例胶囊全圆角（9999px），已选座位编码芯片 10px，底部主总价行动栏 18px，角落 Controls/Code 胶囊全圆角（9999px）。"
---

# 移动端交互式迷你选座矩阵 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **曜石舞台黑** `#090A0E` — 纯净零装饰暗黑陈列舞台背景
- **哑光炭黑卡片** `#11131A` — 独立选座卡片主体底色，带发丝级层次对比
- **岩灰可选座** `#1A1E2B` — 可选普通座底面，顶部带微弱靠背斜面高光
- **细线石墨灰** `#272C3D` — 1px 精密卡片边框、分隔线与已售座位底色
- **电光钴蓝** `#3B82F6` — 发光弧形银幕线、已选座位高亮填充、发光外环与主确认按钮
- **琥珀尊享金** `#F59E0B` — VIP 尊享排描边强调、图例标识与 VIP 标签着色
- **翠绿锁座绿** `#10B981` — 已锁座确认徽标与核验对勾图标强调色
- **瓷白主文字** `#F8FAFC` — 主标题、座位编号与实时总价读数
- **冷锡次灰** `#8892A6` — 排号字母（A–F）、图例说明与柔和场次元数据

## 字体排版
- **组件标题、标签与行动按钮** — Inter Variable（OFL），字重 500/600/700。请自托管字体文件。
- **座位编号、价格、排号索引与代码抽屉** — JetBrains Mono Variable（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：视口居中单舞台弹性画布（min-h-[100dvh]，390px 移动端 px-4 py-6，1440px 桌面端 p-8），严格 0px 水平溢出。组件卡片限宽 max-w-[408px] w-full，内边距 20px，紧凑座位按钮 32px–36px 见方，行距 8px，中央预留清晰 18px 过道分隔。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码绘制的 SVG 弧形银幕投影弧线与羽化钴蓝径向辉光、带微缩靠背与扶手轮廓的几何座位图形、锐利 Lucide 图标，零位图与零外部链接。

## 形状与圆角
- 圆角规范：选座卡片外框 28px（rounded-[28px]），定制座位图形上圆角 8px / 下圆角 4px 勾勒影院靠背轮廓，图例胶囊全圆角（9999px），已选座位编码芯片 10px，底部主总价行动栏 18px，角落 Controls/Code 胶囊全圆角（9999px）。（规范档位：`full`）

## 动效语言
- 点击或轻触可选座位时触发 200ms 触感弹簧轻弹（scale 0.86 -> 1.1 -> 1.0，stiffness 520、damping 26）并点亮电光钴蓝（#3B82F6）外发光环
- 已选座位编号芯片通过 Motion AnimatePresence 弹簧弹入/弹出实时汇总栏（scale 0.78 -> 1.0，opacity 0 -> 1，stiffness 480、damping 30）
- 点击已售座位或超出单次最大选座上限时，触发 260ms 轻柔微抖（0、-4、4、-2、0 px）并伴随柔和提示脉冲
- 总价数字随所选座位数实时平滑更新，点击「锁定座位」后底部行动栏以 240ms 弹簧流畅形变为翠绿锁座（#10B981）确认凭证态
- 全部动效严格遵循 prefers-reduced-motion，在减弱动效偏好下自动切换为利落的瞬时透明度与描边状态变换

## 品牌语气
建筑感、利落、富有触感、极简克制、高度聚焦。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/mobile-interactive-seat-mini-selector · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
