---
name: "弹性 Bento 客户评价跑马灯墙"
name_en: "Elastic Bento Testimonial Marquee Wall"
rounded: "full"
colors:
  lilac_porcelain_backdrop: "#F4F2FA"
  pure_studio_shell: "#FFFFFF"
  deep_plum_ink: "#1A1330"
  muted_violet_slate: "#5B5175"
  expressive_electric_violet: "#6D28D9"
  warm_tangerine_coral: "#EA580C"
  botanical_emerald: "#059669"
  tonal_card_pastels: "#F3EEFF"
typography:
  widget_header_highlight_metrics: { family: "Bricolage Grotesque", weights: [600, 700] }
  customer_quotes_author_details: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  impact_numbers_tsx_code_drawer: { family: "JetBrains Mono", weights: [500, 600] }
spacing: "居中影棚视口（min-h-screen flex items-center justify-center p-4 sm:p-8）。外层 Bento 跑马灯展示卡宽度限定为 max-w-[800px] w-full，内部留白 20px–24px，双行轨道间距 14px，卡片水平间距 14px。"
radius: "外层 Bento 主框 28px，单张评价 Bento 卡片 20px，筛选标签、成果指标徽章及右下角悬浮控制胶囊采用 9999px 全圆角。"
---

# 弹性 Bento 客户评价跑马灯墙 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **浅丁香瓷白画布** `#F4F2FA` — 居中组件背后的全视口纯色统一影棚舞台背景
- **纯白画廊外壳** `#FFFFFF` — 外层 Bento 主容器框架与悬浮聚光评价底色
- **深李子主墨** `#1A1330` — 主评价正文、作者姓名与选中筛选胶囊底色
- **柔和紫灰次字** `#5B5175` — 作者职位、虚构公司名与次级筛选文案（满足 WCAG AA 对比度）
- **表现力电光紫** `#6D28D9` — 主强调色、聚焦卡片光环、认证徽章与提速指标色调
- **暖橘珊瑚** `#EA580C` — 第二视觉强调色，用于体验指标胶囊与暖色 Bento 亮点卡片
- **植萃翠绿** `#059669` — 稳定指标胶囊强调色与认证状态点缀
- **色调卡片浅底** `#F3EEFF` — 交替铺陈于 Bento 卡片的柔和色调底色（#F3EEFF 薰衣草紫、#FFF2EA 暖杏色、#ECFDF5 薄荷雾、#EEF5FF 晴空蓝）

## 字体排版
- **组件顶栏与高亮指标** — Bricolage Grotesque（OFL），字重 600/700。请自托管字体文件。
- **客户引语与作者信息** — Plus Jakarta Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **量化数据与 TSX 代码抽屉** — JetBrains Mono（OFL），字重 500/600。请自托管字体文件。

## 间距与布局
- 间距系统：居中影棚视口（min-h-screen flex items-center justify-center p-4 sm:p-8）。外层 Bento 跑马灯展示卡宽度限定为 max-w-[800px] w-full，内部留白 20px–24px，双行轨道间距 14px，卡片水平间距 14px。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 代码绘制表现力视觉：10 枚独一无二的多几何图形双色内联 SVG 虚构头像徽章、Lucide 认证与星标图标以及层次分明的色调卡片表面，零外部图片链接。

## 形状与圆角
- 圆角规范：外层 Bento 主框 28px，单张评价 Bento 卡片 20px，筛选标签、成果指标徽章及右下角悬浮控制胶囊采用 9999px 全圆角。（规范档位：`full`）

## 动效语言
- 速度阻尼 RAF 反向滚动：第一行向左以 34 px/s 滑行，第二行向右以 28 px/s 滑行；指针悬停任一轨道时，约 350ms 内将速度平滑插值降至 4.5 px/s，绝不生硬卡顿
- 悬停弹性聚光抬升：聚焦卡片平滑放大至 1.025 并上浮 -4px，点亮清晰的 2px #6D28D9/40 紫色光环与柔和投影，其余相邻卡片柔化至 0.78 不透明度
- 筛选标签高亮反馈：切换至提速、稳定或体验时，非匹配卡片柔和退暗至 0.48 不透明度，匹配卡片同步强化色调描边与指标徽章
- 点击任意评价卡片时，卡片底部内嵌的固定聚光预览栏以弹簧缓动（260ms cubic-bezier(0.22, 1, 0.36, 1)）流畅展开
- 完整响应 prefers-reduced-motion：停止自动跑马灯位移，同时保留横向滑动查看、分类筛选、悬停聚光与点击置顶功能完全可用

## 品牌语气
温润自信、色调饱满、富有触感与编辑级产品工艺。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/elastic-bento-testimonial-marquee-wall · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
