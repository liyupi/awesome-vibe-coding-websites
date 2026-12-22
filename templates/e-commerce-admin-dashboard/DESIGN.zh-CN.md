---
name: "电商后台仪表盘"
name_en: "E-commerce Admin Dashboard"
colors:
  ground: "#F4F5F7"
  panel: "#FFFFFF"
  panel_2: "#F7F8FA"
  line: "#E3E5EA"
  ink: "#171A20"
  soft_ink: "#5F6570"
  indigo: "#4F46E5"
  indigo_deep: "#3B34B8"
  indigo_mist: "#EEEDFC"
  mint: "#2F9E6E"
  amber: "#C77E1D"
  ruby: "#C24141"
  slate_ink: "#12131A"
  good: "#2F9E6E"
typography:
  text_and_display_headings_labels_table_text_instrument_sans_workaday_grotesque: { family: "Instrument Sans", weights: [400, 500, 600] }
  mono_money_skus_order_ids_axis_labels_tabular_everywhere: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "8px 基础单位。应用壳层：左侧固定侧边栏 232px（可点击按钮收折为 64px 图标窄栏，状态记住在 localStorage），主内容区最大宽 1480px，内边距 32px（宽度低于 900px 时为 20px）。面板：内边距 20px、10px 圆角、1px Line 边框。视图标题行高 48px。表格行高 52px、单元格内边距 12px、等宽数字右对齐。字阶：视图标题 24px 600；KPI 数字 JetBrains 600 28px 等宽；表格与正文 14px / 1.5；说明文字 12.5px Soft Ink；侧边栏菜单项 14px 500、行高 36px。按钮：高 38px，Instrument 600 13.5px；主按钮 Indigo 填充白字，次按钮 1px Line 描边。输入框：高 38px，Panel 底、1px Line 边框，聚焦态 Indigo 边框加 2px 外偏环。全站焦点环：2px Indigo 轮廓，外偏 3px。"
radius: "面板与抽屉 10px；按钮、输入框、普通芯片 8px；状态芯片与 toast 为 999px。"
---

# 电商后台仪表盘 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **画布灰** `#F4F5F7` — 应用整体背景色。
- **面板白** `#FFFFFF` — 卡片、表格、抽屉、侧边栏底色。
- **浅灰面** `#F7F8FA` — 表头行、悬停底色、侧边栏底部。
- **细线灰** `#E3E5EA` — 1px 细线：边框、表格行线、分隔线。
- **主墨色** `#171A20` — 标题、正文、图标。
- **次墨灰** `#5F6570` — 辅助文字、图注、坐标轴标签。
- **靛蓝** `#4F46E5` — 全站唯一主点缀色：激活导航、链接、主按钮、图表曲线、焦点环、选中行。
- **深靛蓝** `#3B34B8` — 主按钮悬停与按压态。
- **雾靛蓝** `#EEEDFC` — 选中填充、标签芯片底色、图表渐变基底。
- **薄荷绿** `#2F9E6E` — 正向涨幅、已付款/已打包/已发货状态芯片、成功 toast。
- **琥珀黄** `#C77E1D` — 待处理芯片、低库存补货提醒。
- **宝石红** `#C24141` — 已退款芯片、表单校验错误、缺货/逾期告警。
- **岩板深墨** `#12131A` — 浅靛蓝填充上的深色文字。
- **成功绿** `#2F9E6E` — 保留用于成功语义的别名色。

## 字体排版
- **正文与展示：标题、标签、表格文字 — Instrument Sans，务实干练的无衬线体** — Instrument Sans（OFL），字重 400/500/600。请自托管字体文件。
- **等宽字体：金额、SKU、订单号、坐标轴标签 — 全站等宽数字（tabular）** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：8px 基础单位。应用壳层：左侧固定侧边栏 232px（可点击按钮收折为 64px 图标窄栏，状态记住在 localStorage），主内容区最大宽 1480px，内边距 32px（宽度低于 900px 时为 20px）。面板：内边距 20px、10px 圆角、1px Line 边框。视图标题行高 48px。表格行高 52px、单元格内边距 12px、等宽数字右对齐。字阶：视图标题 24px 600；KPI 数字 JetBrains 600 28px 等宽；表格与正文 14px / 1.5；说明文字 12.5px Soft Ink；侧边栏菜单项 14px 500、行高 36px。按钮：高 38px，Instrument 600 13.5px；主按钮 Indigo 填充白字，次按钮 1px Line 描边。输入框：高 38px，Panel 底、1px Line 边框，聚焦态 Indigo 边框加 2px 外偏环。全站焦点环：2px Indigo 轮廓，外偏 3px。
- 圆角：面板与抽屉 10px；按钮、输入框、普通芯片 8px；状态芯片与 toast 为 999px。

## 动效语言
- 缓动曲线：抽屉使用 --ease-io cubic-bezier(0.65, 0, 0.35, 1)；其余使用 --ease-out cubic-bezier(0.22, 0.61, 0.36, 1)。办公效率节奏：常规动效均不超过 320ms。
- 视图切换：面板在 240ms 内淡入并上移 6px；侧边栏激活项的 2px Indigo 竖条即时切换。
- KPI 涨跌幅：箭头与正负色即时呈现；首次进入总览页时指标数字在 500ms 内计数递增到位。
- RevenueChart：面积路径在入屏时绘制一次（clip-path 展开 700ms）；十字准星浮泡无缓动延迟直接跟随指针。
- 订单表：筛选变更时表格行在 140ms 内淡入重排（不做 layout 动画）；当前选中行保持 Indigo Mist 底色。
- OrderDrawer / 编辑面板：以 320ms --ease-io 滑入，左带 Line 边框与柔和阴影；遮罩层为 24% Ink。
- Toast 提示：在 180ms 内淡入上浮 8px，带细进度条 2.8s 后自动消失，退出淡出 160ms。
- 补货步进器：数量变更时数字轻弹 1→1.15→1（120ms）；库存单元格闪烁一次 Mint 绿。
- prefers-reduced-motion: reduce — 关闭数字滚动、关闭图表展开动画（直接呈最终态）、关闭行淡入；抽屉作为导航容器仍可滑动（上限 150ms）或按浏览器偏好改为淡入。同时在 index.css 中使用 CSS @media 并在组件中配合 Motion 的 useReducedMotion。

## 视觉与图像风格
无照片、无商标、无头像：商品以 MonogramTile（Indigo Mist 底配 Ink 双字母徽标砖）呈现，订单配客户首字母圆点，所有图表均为内联 SVG。图标仅用 lucide-react，线宽 1.75。favicon 为纯代码 SVG。

## 品牌语气
沉着冷静的后台气质：数字精准、标签简短、绝无鸡汤标语。只在空状态行藏一句克制的冷幽默。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/e-commerce-admin-dashboard · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
