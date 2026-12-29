---
name: "抱石攀岩馆日卡与线路打卡小程序"
name_en: "Bouldering Climbing Gym Pass Mini-App"
rounded: "full"
colors:
  warm_chalk_paper: "#F4EFE6"
  plywood_sand_card: "#FBF8F2"
  iron_charcoal_ink: "#1D1B18"
  gravel_slate: "#625C53"
  blaze_hold_orange: "#E8541E"
  pine_slab_green: "#1F7A4D"
  cobalt_cave_blue: "#2457C5"
  ochre_tape_amber: "#C88A16"
typography:
  industrial_warehouse_wordmark_wall_sector_headers_climb_names_and_primary_ctas: { family: "Space Grotesk", weights: [500, 600, 700] }
  route_beta_notes_gear_rental_specs_reset_notices_and_helper_text: { family: "Inter", weights: [400, 500, 600] }
  v0_v10_grade_stamps_wall_overhang_degrees_problem_ids_eu_shoe_sizes_session_points_and_qr_pass_codes: { family: "JetBrains Mono", weights: [500, 600, 700] }
spacing: "390px 移动视口遵循精密 4px 战术栅格：16px 左右边距、10px–12px 卡片堆叠、14px 卡片内边距、利落 1.5px 结构描边（`#1D1B18/14`），所有 V 级筛选胶囊、岩壁多边形热区、Flash/Send 打卡键、EU 鞋码网格瓦片与底部导航项均保证不小于 44px 触控尺寸。桌面端（>640px）保留 36px 均衡边距，居中并排呈现 410px 同步攀岩遥测侧栏与 390px 极简建筑感移动视口壳层，两者间距 52px。"
radius: "工业线路卡、SVG 平面图面板与入场扫码卡 14px，EU 鞋码网格瓦片与 V 级戳记 10px，岩点筛选胶囊与 Flash/Send 状态徽章全胶囊圆角 9999px，自定义完攀录入抽屉顶部圆角 20px，桌面建筑感移动视口壳层外圆角 34px。"
---

# 抱石攀岩馆日卡与线路打卡小程序 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **暖镁原纸** `#F4EFE6` — 移动端暖纸主画布与粗粝仓房野外记录本桌面展示底色
- **胶合板沙卡** `#FBF8F2` — 带利落工业描边的线路票卡、平面图画框、装备租借块与入场通行卡表面
- **铸铁炭墨** `#1D1B18` — 主技术标题、V 级印章、岩区坐标编号与高对比度正文墨色
- **砂砾板岩灰** `#625C53` — 次级岩壁仰角度数、岩点纹理标签、定线员署名与未激活底栏文字
- **炽焰岩点橙** `#E8541E` — 标志性高饱和树脂岩点主强调色，用于新线徽章、Flash 闪电标、选中岩壁高亮与主按钮
- **松木平衡绿** `#1F7A4D` — V0–V3 入门岩点色带、已确认完攀戳记、场内舒适人流指示灯与免责协议已签徽章
- **洞穴钴蓝** `#2457C5` — V4–V6 进阶岩点色带、选中攀岩鞋码胶囊与活跃通行卡点缀色
- **赭石胶带琥珀** `#C88A16` — V7–V10 高难岩点标识、在攻项目书签与即将换线提示标记

## 字体排版
- **工业仓房字标、岩壁分区标题、抱石线路名与主按钮** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **线路动作 Beta 笔记、装备租赁说明、换线通知与提示文字** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **V0–V10 难度戳记、岩壁仰角度数、线路编号、EU 鞋码、本场积分与入场二维码编号** — JetBrains Mono（OFL），字重 500/600/700。请自托管字体文件。

## 间距与布局
- 间距系统：390px 移动视口遵循精密 4px 战术栅格：16px 左右边距、10px–12px 卡片堆叠、14px 卡片内边距、利落 1.5px 结构描边（`#1D1B18/14`），所有 V 级筛选胶囊、岩壁多边形热区、Flash/Send 打卡键、EU 鞋码网格瓦片与底部导航项均保证不小于 44px 触控尺寸。桌面端（>640px）保留 36px 均衡边距，居中并排呈现 410px 同步攀岩遥测侧栏与 390px 极简建筑感移动视口壳层，两者间距 52px。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码绘制的工业矢量 SVG 图形与 Lucide 图标，零外部图片请求。包含几何岩点网格 [BRAND] 徽标、带海绵垫斜线阴影/仰角标注与新线角标的 5 分区俯视抱石仓房交互 SVG 平面图、每条线路专属多边形岩点色块、实时更新的水平 V0–V10 完攀金字塔 SVG 图表，以及带四角定位准星的确定性战术 SVG 入场二维码通行证。

## 形状与圆角
- 圆角规范：工业线路卡、SVG 平面图面板与入场扫码卡 14px，EU 鞋码网格瓦片与 V 级戳记 10px，岩点筛选胶囊与 Flash/Send 状态徽章全胶囊圆角 9999px，自定义完攀录入抽屉顶部圆角 20px，桌面建筑感移动视口壳层外圆角 34px。（规范档位：`full`）

## 动效语言
- 点击俯视 SVG 岩馆平面图中的任意折面胶合板岩区时，炽焰岩点橙描边与四角坐标准星在 180ms cubic-bezier(0.22, 1, 0.36, 1) 内利落吸附，并平滑过滤下方线路卡。
- 将线路打卡为 Flash 或 Send 时，徽章触发干脆的 160ms 机械印章回弹并平滑递增本场积分计数。
- 切入 #/log 视图时，SVG V0–V10 水平难度金字塔各档柱条在 240ms 内平滑伸展以匹配当前已完攀数据。
- 切换 EU 攀岩鞋码与镁粉加购时，分项工业小票总价在 180ms 内平滑滚动刷新。
- 全部过渡、地图高亮与场内人流脉动均严格遵循 prefers-reduced-motion: reduce。

## 品牌语气
工业仓房实用主义、战术野外记录本清晰度、微带镁粉质感的暖纸触感、利落喷印坐标标号与鲜明岩点分色编码。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/bouldering-climbing-gym-pass-mini-app · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
