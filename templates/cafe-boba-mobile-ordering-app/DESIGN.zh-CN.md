---
name: "咖啡与波霸茶饮移动点单应用"
name_en: "Cafe Boba Mobile Ordering App"
colors:
  oat_cream_canvas: "#FAF6EE"
  warm_alabaster_card: "#FFFFFF"
  ceremonial_matcha: "#2F6F4E"
  espresso_ink: "#241C18"
  toasted_caramel: "#D97706"
  soft_latte_tint: "#F1E9DC"
  warm_linen_hairline: "#E5DCCB"
typography:
  cafe_mark_drink_titles_section_headings_and_queue_ticket_number: { family: "Plus Jakarta Sans", weights: [600, 700, 800] }
  drink_tasting_notes_customization_labels_and_descriptions: { family: "Inter", weights: [400, 500, 600] }
  prices_6_25_sweetness_order_numbers_a_204_and_prep_countdown: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "真正的全宽响应式 PWA（绝无虚假手机外框！）。桌面端 1440x900：简洁的纯不透明 60px 顶栏 + 8 栏可滚动菜单工作区（紧凑当季主推横幅 + 分类胶囊 + 工整对称的 3x2 六卡菜单网格，6 张独立实拍图排布均衡无残缺！）+ 4 栏粘性购物袋与实时取餐状态侧边栏。移动端 390x844：清爽紧凑的纯不透明头部（含分类滚动条总高度 <= 104px，分类条右边缘带柔和燕麦奶渐变淡出遮罩！）、双列/堆叠质感菜单卡片，以及原生感 64px 4 标签底栏（点单、积分礼遇、订单、我的），基线齐平对齐。"
radius: "温暖的待客空间几何语言：饮品卡片与取餐号牌采用 18px，客制化选项芯片与购物袋条目采用 12px，分类跳转胶囊与加入按钮采用 999px。"
---

# 咖啡与波霸茶饮移动点单应用 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **燕麦奶油画布** `#FAF6EE` — 温暖的全宽主背景色
- **暖雪花石膏卡面** `#FFFFFF` — 菜单卡片、客制化抽屉与粘性购物袋面板
- **仪式感抹茶绿** `#2F6F4E` — 主「点单/加入购物袋」按钮、激活分类胶囊、集点印章与实时制作进度
- **浓缩咖啡墨黑** `#241C18` — 主标题、菜单价格与底部导航激活态图标
- **焦糖琥珀** `#D97706` — 当季限定徽章、波霸小料标签与积分等级高亮
- **柔和拿铁浅底** `#F1E9DC` — 纯不透明吸顶栏胶囊、客制化选项底色与柔和徽章
- **暖亚麻细线** `#E5DCCB` — 利落的 1px 边框与小票分隔线

## 字体排版
- **品牌标识、饮品名称、区块标题与排队取餐号** — Plus Jakarta Sans（OFL），字重 600/700/800。请自托管字体文件。
- **饮品风味笔记、客制化标签与描述** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **价格（¥32.00 / $6.25）、甜度百分比、取餐编号（#A-204）与出杯倒计时** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：真正的全宽响应式 PWA（绝无虚假手机外框！）。桌面端 1440x900：简洁的纯不透明 60px 顶栏 + 8 栏可滚动菜单工作区（紧凑当季主推横幅 + 分类胶囊 + 工整对称的 3x2 六卡菜单网格，6 张独立实拍图排布均衡无残缺！）+ 4 栏粘性购物袋与实时取餐状态侧边栏。移动端 390x844：清爽紧凑的纯不透明头部（含分类滚动条总高度 <= 104px，分类条右边缘带柔和燕麦奶渐变淡出遮罩！）、双列/堆叠质感菜单卡片，以及原生感 64px 4 标签底栏（点单、积分礼遇、订单、我的），基线齐平对齐。
- 圆角：温暖的待客空间几何语言：饮品卡片与取餐号牌采用 18px，客制化选项芯片与购物袋条目采用 12px，分类跳转胶囊与加入按钮采用 999px。

## 动效语言
- 移动端采用顺滑上滑的客制化底部抽屉（桌面端为居中弹窗），选项切换时价格实时动态汇总。
- 流畅的取餐排队步骤推进动画（「订单已确认」->「现萃手打中」->「吧台待取餐」），在 prefers-reduced-motion 下回退为清晰静态状态。

## 视觉与图像风格
6 张色系统一、令人垂涎的影棚级饮品与烘焙实拍照片，均拍摄于契合的燕麦奶油色背景上（matcha-cloud、brown-sugar-boba、espresso-tonic、hojicha-latte、yuzu-coldbrew、black-sesame-pastry）。这 6 张照片各自专属对应一张招牌菜单卡片，整张菜单网格绝无任何重复图片！个人资料与咖啡师手记使用温润的定制 SVG 编辑风人像插画（绝不使用单调纯字母圆圈）。

## 品牌语气
温暖的匠心咖啡馆待客之道、利落清透的现代秩序、令人食欲大开的影棚精修质感。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/cafe-boba-mobile-ordering-app · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
