---
name: "同城搬家货运与储物柜小程序"
name_en: "Storage Locker Moving Van Mini-App"
rounded: "full"
colors:
  drafting_daylight_gray: "#F2F4F7"
  frosted_steel_sheet: "#FFFFFF"
  swiss_charcoal_ink: "#14171D"
  industrial_slate: "#586272"
  blueprint_hairline: "#D5DBE5"
  safety_signal_orange: "#FF5416"
  corridor_signal_blue: "#1D5CE5"
  dispatch_clear_emerald: "#109662"
typography:
  brand_wordmark_vehicle_class_headers_section_titles_and_primary_cta_buttons: { family: "Space Grotesk", weights: [500, 600, 700] }
  building_access_rules_helper_descriptions_gear_checklists_and_dispatch_notes: { family: "Inter", weights: [400, 500, 600] }
  cargo_dimensions_3_4m_x_1_9m_payload_kg_distance_km_floor_levels_and_itemized_fare_math: { family: "JetBrains Mono", weights: [500, 600, 700] }
spacing: "390px 视口严格采用瑞士 4px 栅格：16px 左右页面边距、12px 纵向卡片间距、14px 卡片内边距，通篇 1px 精密细描边，且每个车型卡、电梯/步梯开关、帮手步进键、路线预设与底栏标签均不小于 44px 触控高度。桌面端（>640px）保留 40px 舒展边距，居中并排呈现 410px 同步调度侧栏与 390px 极简移动视口壳层，间距 52px。"
radius: "主工业磨砂卡片与车型蓝图卡 16px，尺寸标尺块、楼层芯片与加购开关 10px，状态徽章与里程胶囊全胶囊圆角 9999px，桌面建筑感展示壳层外圆角 32px。"
---

# 同城搬家货运与储物柜小程序 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **制图日光灰** `#F2F4F7` — 移动端画布与桌面陈列舞台的瑞士工业磨砂日光底色
- **磨砂冷钢白** `#FFFFFF` — 清爽磨砂日光卡片、计价明细表与车型蓝图框底面（92–96% 不透明度）
- **瑞士炭墨黑** `#14171D` — 主标题、货厢尺寸标注、逐项合计总价与高对比度正文色
- **工业岩灰** `#586272` — 载重副标、里程注解、街道名称与未激活底栏图标色
- **蓝图细格线** `#D5DBE5` — 1px 建筑制图网格线、尺寸标尺与表格计价分隔线
- **高显安全橙** `#FF5416` — 高可视工业主操作按钮、动态货厢装载槽、步梯加价标签与实时到达信标
- **干道信号蓝** `#1D5CE5` — 城市矢量路线折线、货梯免附加费激活态与公里数遥测胶囊
- **调度畅通绿** `#109662` — 确认派单印章、空车就绪圆点与自助储物柜密码徽章

## 字体排版
- **品牌字标、车型级别标题、视图头与主操作按钮** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **入户规则说明、帮手服务详情、装备清单与调度备注** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **货厢尺寸（3.4m x 1.9m）、载重 kg、里程 km、楼层数与逐项金额计算** — JetBrains Mono（OFL），字重 500/600/700。请自托管字体文件。

## 间距与布局
- 间距系统：390px 视口严格采用瑞士 4px 栅格：16px 左右页面边距、12px 纵向卡片间距、14px 卡片内边距，通篇 1px 精密细描边，且每个车型卡、电梯/步梯开关、帮手步进键、路线预设与底栏标签均不小于 44px 触控高度。桌面端（>640px）保留 40px 舒展边距，居中并排呈现 410px 同步调度侧栏与 390px 极简移动视口壳层，间距 52px。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码绘制的瑞士工业工程感 SVG 图形与 Lucide 图标，零外部图片。包含为 [BRAND] 定制的几何折线货箱徽标、3 款带实时公制尺寸标尺与橙色装载容量表的侧面建筑蓝图 SVG 货车图示（紧凑厢车、中型厢货、加长特大货车）、搬运帮手剪影徽章、带装卸点信标与动态虚线路径的瑞士制图网格 SVG 城配路线图，以及确定性 SVG 货运清单条形码。

## 形状与圆角
- 圆角规范：主工业磨砂卡片与车型蓝图卡 16px，尺寸标尺块、楼层芯片与加购开关 10px，状态徽章与里程胶囊全胶囊圆角 9999px，桌面建筑感展示壳层外圆角 32px。（规范档位：`full`）

## 动效语言
- 在紧凑厢车、中型厢式货车与加长特大货车之间切换时，SVG 货厢蓝图轮廓、尺寸标注与橙色装载进度条在 240ms cubic-bezier(0.22, 1, 0.36, 1) 内顺滑形变。
- 切换至「无电梯步梯」时，内联楼层选择器（2F–5F+）在 200ms 内平滑展开并脉冲提示重新计算后的实时总价。
- 拖动实时路线公里数滑块或点击同城干道预设时，SVG 路线高亮段、预计车程分钟数与里程计价明细即时联动更新。
- 推进实时派车状态追踪条时，横向进度轨在 260ms 内依次平滑走过「已派车组」「途中抵达」与「装卸区就位」。
- 全部路线信标脉冲与状态过渡严格遵循 prefers-reduced-motion: reduce。

## 品牌语气
瑞士工业级严谨精密、磨砂日光通透感、实用主义坦诚透明、利落等宽表格数据与高可视安全橙调度自信。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/storage-locker-moving-van-mini-app · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
