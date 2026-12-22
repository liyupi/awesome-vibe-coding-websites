---
name: "活动座位图平面布置工作室"
name_en: "Event Seating Chart Floorplan Studio"
colors:
  warm_linen_paper: "#F6F2EA"
  alabaster_card: "#FDFBF7"
  espresso_ink: "#1E1B18"
  botanical_olive: "#2E5241"
  warm_terracotta: "#C45D3B"
  champagne_sand: "#DDD4C4"
typography:
  brand_wordmark_event_title_print_escort_card_headings: { family: "Cormorant Garamond", weights: [500, 600, 700] }
  guest_directory_rows_controls_dietary_badges: { family: "Plus Jakarta Sans", weights: [400, 500, 600] }
  table_numbers_seat_indices_meter_clearances_meal_tallies: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "1440x900 沉静三栏款待工作台：顶部 54px 顶栏（品牌、活动预设选择器、视图切换「平面布置」/「后厨与饮食」/「迎宾席位索引」、「智能自动排座」按钮、导出平面图/打印清单），左侧 290px 可搜索宾客名录与待排座队列，中央按比例缩放的 SVG 场地平面画布（配备悬浮添加设施与着色方式工具栏），右侧 275px 当前选中餐桌/座位检视器 + 实时冲突与容量遥测面板。移动端（390x844）顶部展示 44vh 交互式场地平面视口，下方提供清爽的宾客、餐桌、后厨统计与打印标签页。"
radius: "温润款待仪态：卡片与胶囊 6px、画布悬浮控制坞 10px、圆形座椅与饮食徽标 999px。"
---

# 活动座位图平面布置工作室 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **暖亚麻纸白** `#F6F2EA` — 主场地平面图画布与日光绘图底面
- **雪花石卡片白** `#FDFBF7` — 宾客名录栏、桌位检视器与打印卡片底色
- **意式浓缩墨** `#1E1B18` — 杂志感衬线标题、宾客姓名与餐桌轮廓线
- **植物深橄榄** `#2E5241` — 主落座状态指示、「智能自动排座」主按钮与贵宾强调色
- **温暖陶土红** `#C45D3B` — 座位冲突告警、过敏原警示与当前选中高亮环
- **香槟沙金** `#DDD4C4` — 1px 建筑墙体、网格刻度与细腻边框

## 字体排版
- **品牌字标、活动标题与打印迎宾席位卡标题** — Cormorant Garamond（OFL），字重 500/600/700。请自托管字体文件。
- **宾客名录条目、操作控件与饮食徽章** — Plus Jakarta Sans（OFL），字重 400/500/600。请自托管字体文件。
- **桌号、座号索引、米制通道净宽与餐食计数** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：1440x900 沉静三栏款待工作台：顶部 54px 顶栏（品牌、活动预设选择器、视图切换「平面布置」/「后厨与饮食」/「迎宾席位索引」、「智能自动排座」按钮、导出平面图/打印清单），左侧 290px 可搜索宾客名录与待排座队列，中央按比例缩放的 SVG 场地平面画布（配备悬浮添加设施与着色方式工具栏），右侧 275px 当前选中餐桌/座位检视器 + 实时冲突与容量遥测面板。移动端（390x844）顶部展示 44vh 交互式场地平面视口，下方提供清爽的宾客、餐桌、后厨统计与打印标签页。
- 圆角：温润款待仪态：卡片与胶囊 6px、画布悬浮控制坞 10px、圆形座椅与饮食徽标 999px。

## 动效语言
- 顺滑的指针拖拽交互，用于调整餐桌位置及将宾客指派至特定编号座椅。
- 切换着色模式（「分组」↔「饮食餐食」↔「冲突检查」）时，全部 96 张座椅即时重绘配色。
- 触发「智能自动排座」时播放优雅的座位分配高亮波纹（在 prefers-reduced-motion 模式下瞬时呈现）。

## 视觉与图像风格
100% 定制绘制的建筑感 SVG 场地平面图、等比例宴会桌、编号座椅圆环、通道净宽指示环与饮食图例徽章。

## 品牌语气
精品款待业的优雅气质、利落的建筑平面图清晰度、从容不迫的运营掌控感。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/event-seating-chart-floorplan-studio · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
