---
name: "房产搜索地图门户"
name_en: "Property Search Map Portal"
colors:
  white: "#FFFFFF"
  teal: "#0F4C5C"
  tealsoft: "#E3EEF0"
  coral: "#FF6F59"
  sand: "#F4E9D8"
  ink: "#14252B"
  muted: "#5A6B70"
  line: "#E3E8E6"
  park: "#DCE8D4"
  water: "#BFDCE2"
typography:
  display_headings_prices_and_the_wordmark: { family: "Source Serif 4 Variable", weights: [600, 700] }
  body_ui: { family: "Public Sans Variable", weights: [400, 500, 600] }
  mono_measurements_counts_monthly_estimates: { family: "DM Mono", weights: [400, 500] }
spacing: "列表卡片 p-4、圆角 12px；区块上下内边距 py-16；房源详情页容器 max-w-[1160px] px-6；遵循 8px 节奏。"
radius: "卡片与照片 12px；按钮 8px；标签胶囊 rounded-full；输入框 8px。"
---

# 房产搜索地图门户 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **纯白** `#FFFFFF` — 页面底色与卡片背景
- **深青绿** `#0F4C5C` — 页眉、价格文字、白字主按钮
- **柔青浅底** `#E3EEF0` — 柔和面板与标签胶囊
- **珊瑚橙** `#FF6F59` — 地图图钉与聚合点、当前筛选、高亮标识；底色上使用深青绿文字
- **暖沙色** `#F4E9D8` — 地图底色与次级面板
- **深墨蓝** `#14252B` — 主文本
- **灰青** `#5A6B70` — 次要文本
- **细线灰** `#E3E8E6` — 边框与分隔线
- **公园浅绿** `#DCE8D4` — 地图上的公园区块
- **河湾淡蓝** `#BFDCE2` — 地图上的河流带

## 字体排版
- **展示 / 标题、价格与品牌字标** — Source Serif 4 Variable（OFL），字重 600/700。请自托管字体文件。
- **正文 / 界面文字** — Public Sans Variable（OFL），字重 400/500/600。请自托管字体文件。
- **等宽 / 尺寸、数量与月供估算** — DM Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：列表卡片 p-4、圆角 12px；区块上下内边距 py-16；房源详情页容器 max-w-[1160px] px-6；遵循 8px 节奏。
- 圆角：卡片与照片 12px；按钮 8px；标签胶囊 rounded-full；输入框 8px。

## 动效语言
- 地图缩放过渡 250ms；悬停或选中的图钉放大至 1.15 并上浮；点击聚合点自动放大定位。
- 列表筛选结果变化时卡片在 200ms 内淡入，列表滚动位置重置至顶部。
- 图库主图以 250ms 交叉淡变切换。
- 月供估算滑块拖动时数字实时刷新，总计金额变色提示 300ms。
- 房源详情页滚动入场时各区块在 350ms 内向上淡入 16px，仅触发一次；内容默认可见。
- 在 prefers-reduced-motion 下，缩放、淡变与滚动入场均为即时完成；图钉悬停反馈保留。

## 视觉与图像风格
同一组实景拍摄的明亮通透地产摄影：自然光下的广角室内外画面，暖木、白墙、亚麻与绿植，无人物、无门牌号、无标牌、无文字。每套房源在其图库中从六张照片里选用四张并配独立封面。

## 品牌语气
冷静、务实，如同专业经纪人写来的一封邮件：呈现价格、面积与通勤分钟数，绝不使用夸张的地产营销感叹语。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/property-search-map-portal · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
