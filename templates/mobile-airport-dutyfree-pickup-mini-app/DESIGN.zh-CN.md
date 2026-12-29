---
name: "机场免税预订与登机口提货小程序"
name_en: "Mobile Airport DutyFree Pickup Mini-App"
rounded: "full"
colors:
  gallery_alabaster_silk: "#F7F4EF"
  warm_ivory_pedestal: "#FFFFFF"
  travertine_linen_well: "#EDE7DE"
  espresso_obsidian_ink: "#1C1714"
  warm_taupe_ink: "#6B6058"
  atelier_rosewood_burgundy: "#7A283B"
  brushed_champagne_brass: "#B8935A"
  customs_clearance_sage: "#2E6F56"
  linen_hairline_rule: "#DFD7CC"
typography:
  runway_editorial_titles_house_names: { family: "Cormorant Garamond", weights: [500, 600, 700] }
  product_copy_notes_checkout_controls: { family: "Inter", weights: [400, 500, 600] }
  flight_cutoff_timers_tax_savings_order_codes: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "<=640px 移动端保留高定美妆呼吸留白，左右边距 16px、卡片网格间距 14px、触控目标 >=44px、雪花石膏底栏高 68px。>640px 桌面端居中排布双栏雪花石膏画廊展台（max-w-1160px，栏间距 48px），在 1440x900 视口内优雅平衡 396px x 812px 移动端框体与 420px 场景控制台。"
radius: "精致雕塑感几何：头图画册与礼盒主卡 18px、商品基座卡与底部抽屉 14px、省钱对比胶囊与分类标签 9999px、无品牌桌面展台视口 36px。"
---

# 机场免税预订与登机口提货小程序 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **画廊雪花石膏丝绸** `#F7F4EF` — 移动端主画布与日光美术馆展台底色
- **暖象牙基座白** `#FFFFFF` — 抬升画册单品卡、详情抽屉与光学提货二维码卡
- **洞石亚麻凹槽** `#EDE7DE` — 雕塑感瓶身陈列基座、海关额度条底槽与筛选胶囊
- **浓缩黑曜深咖** `#1C1714` — 高对比秀场衬线标题、主预订按钮与免税价格锚点
- **暖灰褐墨** `#6B6058` — 香调注释、专柜划线原价与柜台次级导览文案
- **工坊玫瑰木酒红** `#7A283B` — 标志性高定美妆强调色、礼盒丝带与旅途限定标签
- **拉丝香槟黄铜** `#B8935A` — 免税省钱对比胶囊、烫金字母刻印与激活状态指示
- **通关鼠尾草绿** `#2E6F56` — 免税核验勾选、STEB 防拆封签徽章与可提货就绪状态
- **亚麻细描边** `#DFD7CC` — 清晰 1px 杂志排版边框、分隔细线与视口框架边缘

## 字体排版
- **秀场杂志标题与世家名称** — Cormorant Garamond（OFL），字重 500/600/700。请自托管字体文件。
- **商品说明、香调与结账控件** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **截单倒计时、免税差额与取货单号** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：<=640px 移动端保留高定美妆呼吸留白，左右边距 16px、卡片网格间距 14px、触控目标 >=44px、雪花石膏底栏高 68px。>640px 桌面端居中排布双栏雪花石膏画廊展台（max-w-1160px，栏间距 48px），在 1440x900 视口内优雅平衡 396px x 812px 移动端框体与 420px 场景控制台。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 原创代码绘制雕塑感 SVG 艺术作品且零外部图片：6 款置身暖洞石基座上的博物馆级原创 SVG 瓶器（竖棱玻璃香水瓶、磨砂滴管精华瓶、双支便携香氛瓶、切面琥珀烈酒醒酒瓶、厚重瓷感面霜罐、哑光石感植物润手套装）、带缎面丝带与实时烫金字母的 SVG 礼盒预览、空侧登机口提货矢量地图 SVG、确定性光学 SVG 提货码与 Lucide 图标。

## 形状与圆角
- 圆角规范：精致雕塑感几何：头图画册与礼盒主卡 18px、商品基座卡与底部抽屉 14px、省钱对比胶囊与分类标签 9999px、无品牌桌面展台视口 36px。（规范档位：`full`）

## 动效语言
- 商品工坊详情抽屉与预订成功轻提示采用 240ms cubic-bezier(0.22, 1, 0.36, 1) 上滑过渡
- 编辑定制字母或查看省钱徽章时，细腻香槟黄铜流光平滑掠过礼盒烫金印记与价差胶囊
- 在极速购物袋中增减瓶数时，海关液态免税额度进度条平滑伸缩
- 模拟空侧柜台核销取货时，酒红激光扫描线利落扫过提货二维码凭证

## 品牌语气
温润、雕塑感、杂志格调、克制且富于触感——如同专为登机前从容提货打造的巴黎雪花石膏香氛画册。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/mobile-airport-dutyfree-pickup-mini-app · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
