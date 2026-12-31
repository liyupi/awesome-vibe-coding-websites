---
name: "普拉提核心床约课小程序"
name_en: "Pilates Reformer Class Booking Mini-App"
rounded: "full"
colors:
  warm_paper_linen: "#F6F2EB"
  alabaster_card: "#FCFBF8"
  honed_travertine: "#ECE5D8"
  botanical_sage: "#4A6352"
  deep_moss: "#394E40"
  fired_terracotta: "#B96446"
  soft_clay_tint: "#F4E4DC"
  espresso_ink: "#1F1B18"
  warm_stone_ink: "#635B53"
  sand_hairline: "#DFD7C8"
typography:
  editorial_display_headlines_studio_titles_posture_score: { family: "Newsreader", weights: [400, 500, 600] }
  body_copy_class_titles_filter_pills_buttons: { family: "DM Sans", weights: [400, 500, 600, 700] }
  class_times_reformer_ids_credit_counts_alignment_metrics: { family: "IBM Plex Mono", weights: [400, 500] }
spacing: "全视口铺满的响应式应用外壳，零假手机边框。移动端（<768px）：16px 左右边距、12px 纵向间距、底部 76px 留白避让固定底栏，所有星期胶囊、课程操作与核心床席位不小于 44px 触控热区。平板与桌面端（>=768px）：248px 固定左侧导航栏（768px–1023px 收拢为 84px 窄栏）、24px–32px 流式主工作区留白，>=1120px 时右侧设 340px 吸顶实时预约与次卡汇总栏。"
radius: "摄影首屏与互动场馆平面图舞台采用 18px 建筑圆角；课表行卡片、导师卡与课包卡采用 14px 圆角；核心床滑车席位采用 10px 圆角；星期胶囊、课程筛选与状态徽章采用 9999px 全圆角。"
---

# 普拉提核心床约课小程序 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **暖纸亚麻底** `#F6F2EB` — 全视口晨光杂志风主背景画布
- **雪花石卡片白** `#FCFBF8` — 课表卡片、互动核心床平面图容器与体态评估面板
- **哑光洞石米** `#ECE5D8` — 嵌套胶囊底槽、未选中星期芯片与柔和层级表面
- **植物鼠尾草绿** `#4A6352` — 主转化 CTA 按钮、选中核心床席位、导航激活标识与可约席位强调
- **深苔藓按压绿** `#394E40` — 主鼠尾草绿按钮悬停/按压态与平面图激活光环
- **窑烧赤陶橘** `#B96446` — 暖调辅助强调色，用于首屏标签、候补开关、体态基准线与热门课包角标
- **柔陶浅霞底** `#F4E4DC` — 候补状态徽章、孕产/塔架标签与体态聚焦建议的轻柔底色
- **浓缩咖啡墨** `#1F1B18` — 高对比度杂志风主标题与正文文本
- **暖岩灰文字** `#635B53` — 次级元数据、导师说明、课程时长与细小注释
- **细沙分割线** `#DFD7C8` — 1px 建筑分割线、卡片边框与平面图墙体轮廓

## 字体排版
- **杂志展示大标题、工作室名称与体态指数** — Newsreader（OFL），字重 400/500/600。请自托管字体文件。
- **正文文案、课程名、筛选胶囊与操作按钮** — DM Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **课程时刻、核心床编号、次卡余额与体态数据** — IBM Plex Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与布局
- 间距系统：全视口铺满的响应式应用外壳，零假手机边框。移动端（<768px）：16px 左右边距、12px 纵向间距、底部 76px 留白避让固定底栏，所有星期胶囊、课程操作与核心床席位不小于 44px 触控热区。平板与桌面端（>=768px）：248px 固定左侧导航栏（768px–1023px 收拢为 84px 窄栏）、24px–32px 流式主工作区留白，>=1120px 时右侧设 340px 吸顶实时预约与次卡汇总栏。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：三张统一晨光暖纸调性的建筑实景摄影图（public/images/studio-floor.webp、public/images/tower-alcove.webp、public/images/sanctuary-lounge.webp），叠加柔和底部暗角渐变确保文字清晰可读；互动 8 台核心床平面图与 5 轴体态雷达图采用清晰可缩放的内联 React SVG 建筑图绘制。

## 形状与圆角
- 圆角规范：摄影首屏与互动场馆平面图舞台采用 18px 建筑圆角；课表行卡片、导师卡与课包卡采用 14px 圆角；核心床滑车席位采用 10px 圆角；星期胶囊、课程筛选与状态徽章采用 9999px 全圆角。（规范档位：`full`）

## 动效语言
- 课表、选床图、体态实验室与次卡视图切换采用轻柔 180ms 透明度加 5px 纵向缓出落位，零 opacity-0 滚动门槛。
- 平面图核心床席位点选具备 130ms scale(0.97) 物理微压回弹并平滑填充植物鼠尾草绿（#4A6352）。
- 拖动五个体态对齐滑块时，SVG 体态雷达图顶点在 220ms cubic-bezier(0.22, 1, 0.36, 1) 内平滑插值变形。
- 移动端预约与快捷选床抽屉配合 220ms 暖色磨砂遮罩向上滑入，支持按 Escape 键与点击遮罩关闭。
- 所有过渡与滑块动画遵循 @media (prefers-reduced-motion: reduce)，自动降级为瞬时状态更新。

## 品牌语气
静谧、具建筑感、克制沉稳的杂志风身心美学——温和专业的动作提示，零喧闹健身营销感。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/pilates-reformer-class-booking-mini-app · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
