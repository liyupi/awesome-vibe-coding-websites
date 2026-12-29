---
name: "精品影院选座与影厅小食小程序"
name_en: "Boutique Cinema Snack & Seat Mini-App"
rounded: "full"
colors:
  obsidian_hall: "#08090D"
  velvet_slate: "#11131A"
  auditorium_charcoal: "#1A1D27"
  projection_amber: "#F5A623"
  sightline_cyan: "#38E8C6"
  velvet_crimson: "#FF4D6D"
  silver_screen_ivory: "#F3F1EA"
  projection_muted: "#8E95A8"
typography:
  editorial_display_and_film_titles: { family: "Cormorant Garamond", weights: [500, 600, 700] }
  interface_body_and_concession_copy: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  seat_coordinates_showtimes_telemetry_prices: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "桌面展示框架内保持 402px 紧凑移动端节奏（<=640px 下 100vw 贴边全幅）：水平内边距 16px、卡片间距 12px、底部导航项与步进器触控区 >=44px、影厅座位网格间距 6px。"
radius: "桌面端展示外框 28px、编辑感影片与票根卡片 18px、小食卡片与行动按钮 12px、带弧形椅背轮廓的座位图标 8px、状态与制式胶囊 999px。"
---

# 精品影院选座与影厅小食小程序 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **黑曜影厅** `#08090D` — 主暗色画布与桌面端展示台背景
- **天鹅绒石板** `#11131A` — 移动端应用外壳表面与主层级卡片
- **影厅深炭** `#1A1D27` — 凹陷座位底槽、筛选胶囊与底部抽屉托盘
- **放映琥珀** `#F5A623` — 品牌主强调色、已选座位、主行动按钮与票根高光
- **视线青光** `#38E8C6` — 战术座位遥测、黄金声场视野区框线与已核验状态
- **丝绒绯红** `#FF4D6D` — VIP 双人沙发座点缀、套餐立减徽章与已占座位标记
- **银幕象牙** `#F3F1EA` — 主文字与高对比度标签
- **放映灰蓝** `#8E95A8` — 次级元信息、排座坐标与片长规格

## 字体排版
- **编辑感展示标题与影片片名** — Cormorant Garamond（OFL），字重 500/600/700。请自托管字体文件。
- **界面正文与小食文案** — Plus Jakarta Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **座位坐标、场次时间、遥测指标与价格** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：桌面展示框架内保持 402px 紧凑移动端节奏（<=640px 下 100vw 贴边全幅）：水平内边距 16px、卡片间距 12px、底部导航项与步进器触控区 >=44px、影厅座位网格间距 6px。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 原创代码绘制 SVG 与 Canvas 视觉，零外部图片请求：4 张风格迥异的包豪斯暗调几何 SVG 电影海报、带声场光锥渐变的发光弧形影厅银幕图示、6 张极简矢量手作小食插画（松露海盐爆米花桶、竖纹柑橘汽水瓶、温热豆蔻椒盐卷饼、浓缩黑巧脆片、烟熏迷迭香橄榄、血橙气泡饮），以及确定性生成 SVG 条形码与几何 QR 通行矩阵。

## 形状与圆角
- 圆角规范：桌面端展示外框 28px、编辑感影片与票根卡片 18px、小食卡片与行动按钮 12px、带弧形椅背轮廓的座位图标 8px、状态与制式胶囊 999px。（规范档位：`full`）

## 动效语言
- 选中或取消影厅座位时触发 180ms cubic-bezier(0.22, 1, 0.36, 1) 触觉缩放阻尼反馈（0.94 -> 1.06 -> 1）
- 在选座、排片、小食与票根四个标签页之间切换时应用 280ms 弹性滑动过渡
- 弧形 SVG 影厅银幕边缘散发柔和环境光脉动（在 prefers-reduced-motion 下暂停）
- 可拖拽或点击沿齿孔线撕开电子票根，伴随平滑下移（18px 下落 + 2deg 倾斜）与翡翠青入场核验辉光
- 影片切换与快速结算确认采用 240ms ease-out 底部抽屉平滑滑出动画

## 品牌语气
暗夜编辑风影院气质结合克制的战术仪表盘感——私密、从容、精准且富有触觉反馈。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/boutique-cinema-snack-seat-mini-app · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
