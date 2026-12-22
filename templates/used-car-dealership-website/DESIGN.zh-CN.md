---
name: "二手车行网站"
name_en: "Used Car Dealership Website"
colors:
  graphite: "#16181D"
  graphite_deep: "#101216"
  signal_yellow: "#FFD400"
  yellow_tint: "#FFF8DB"
  white: "#FFFFFF"
  cool_grey: "#F4F5F7"
  ink: "#17191E"
  steel: "#5A6069"
  hairline: "#E2E4E8"
typography:
  display_headlines_prices_monthly_payment_stats: { family: "Space Grotesk", weights: [500, 700] }
  body_paragraphs_filters_spec_tables_tabular_numbers: { family: "Inter", weights: [400, 500, 600, 700] }
spacing: "桌面端区块间距 88px / 移动端 60px；区块头部由 13px 加宽字距钢灰眉标配 clamp(28px, 3.2vw, 44px) 的 Space Grotesk 700 标题组成；卡片内边距 24px，网格间距 20px；车源列表网格间距 20px。"
radius: "利落展厅切角：卡片与图片 8px，标签 6px，胶囊形主 CTA；除胶囊按钮外圆角不超过 8px。"
---

# 二手车行网站 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **石墨深灰** `#16181D` — 深色基底、顶栏、页脚与底部对比托盘
- **极深石墨** `#101216` — 页脚底层与深色面板
- **信号黄** `#FFD400` — 全站唯一高饱和强调色：价格、激活筛选、主 CTA、对比差异高亮
- **淡黄底晕** `#FFF8DB` — 浅底上的已选标签与高亮提示
- **纯白** `#FFFFFF` — 卡片与信息面板
- **冷灰** `#F4F5F7` — 浅色区块色带与页面主体底色
- **深墨** `#17191E` — 浅色背景上的标题与正文
- **钢灰** `#5A6069` — 浅色背景上的辅助文字；深色背景上使用 #9BA1AB
- **细线灰** `#E2E4E8` — 细分隔线与卡片边框

## 字体排版
- **展示字体：大标题、价格、月供与核心数据** — Space Grotesk（OFL），字重 500/700。请自托管字体文件。
- **正文：段落、筛选控件、规格参数表（等宽对齐数字）** — Inter（OFL），字重 400/500/600/700。请自托管字体文件。

## 间距与圆角
- 间距：桌面端区块间距 88px / 移动端 60px；区块头部由 13px 加宽字距钢灰眉标配 clamp(28px, 3.2vw, 44px) 的 Space Grotesk 700 标题组成；卡片内边距 24px，网格间距 20px；车源列表网格间距 20px。
- 圆角：利落展厅切角：卡片与图片 8px，标签 6px，胶囊形主 CTA；除胶囊按钮外圆角不超过 8px。

## 动效语言
- 通过 AnimatePresence 实现 180ms 淡入淡出加 12px 上浮的路由切换；每次视图切换自动滚回顶部。
- 车源卡片以 40ms 错峰上浮 12px 显现；筛选变化时以 160ms 淡入重新排布网格。
- 对比托盘以 240ms 向上滑出；收藏与对比按钮点击时在 150ms 内弹跳至 1.15×；月供计算器数值变动时在 180ms 内平滑补间。
- 在 prefers-reduced-motion 下所有动画立即禁用；严禁视差、滚动劫持或自动播放媒体。

## 视觉与图像风格
出自同一组拍摄的明亮展厅棚拍照片——无车标的现代通用车型（轿车、SUV、两厢车、皮卡）在浅色抛光水泥地与柔和顶光下以四分之三角度拍摄，外加一张简洁现代的中控内饰图；画面中无品牌 Logo、无牌照、无可读文字、无人物。

## 品牌语气
沉稳、具体、零压迫感——规格表般利落的文字搭配等宽对齐数字。绝不使用倒计时、全大写催促标语或「今日特价」话术。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/used-car-dealership-website · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
