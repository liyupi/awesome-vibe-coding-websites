---
name: "美甲美睫工作室预约小程序"
name_en: "Nail & Lash Beauty Salon Mini-App"
rounded: "full"
colors:
  alabaster_silk: "#FAF7F4"
  frosted_pearl_glass: "#FFFFFF"
  rose_quartz_veil: "#F2E4E4"
  deep_espresso_velvet: "#241B1D"
  warm_taupe_ash: "#6E5F62"
  glazed_rosewood: "#A64B63"
  champagne_gold: "#B88E5A"
  botanical_sage: "#3B7A62"
typography:
  editorial_view_headings_finish_names_artist_names_and_digital_pass_header: { family: "Cormorant Garamond", weights: [500, 600, 700] }
  navigation_tabs_finish_filter_chips_add_on_descriptions_and_cta_buttons: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  appointment_slot_times_session_durations_prices_member_discounts_and_pass_ids: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "390px 移动视口内保持通透优雅的 4px 精品间距体系：屏幕左右留白 16px，双列图鉴网格间距 12px，磨砂卡片内边距 14px，每个质感筛选胶囊、甲型切换按钮、时段格子与底部导航热区均 >=44px。桌面端（>640px）采用 40px 舒展舞台留白，将 410px 杂志总览侧栏与 390px 极简移动展台以 52px 间距居中并排。"
radius: "主磨砂图鉴与凭证卡 22px，技师档位卡与预约明细面板 16px，时段矩阵单元格 12px，质感筛选胶囊、甲型开关与订金确认按钮 9999px，桌面建筑风视口外壳圆角 36px。"
---

# 美甲美睫工作室预约小程序 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **柔瓷雪花白** `#FAF7F4` — 移动画布与桌面展示台的温润雪花石膏瓷底色
- **磨砂珍珠玻璃** `#FFFFFF` — 半透明磨砂玻璃图鉴卡片、技师档位卡、预约抽屉与底栏（84-94% 不透明度配柔和模糊）
- **蔷薇晶纱** `#F2E4E4` — 柔和杂志感腮红过渡底色，用于选中款式高亮、首屏微光与会员礼遇横幅
- **浓缩丝绒褐** `#241B1D` — 衬线主标题、技师姓名、等宽金额与 WCAG AA 高对比度正文墨色
- **暖灰褐影** `#6E5F62` — 次级质感说明、耗时标签、街区副标与未选中导航图标
- **釉面玫瑰木** `#A64B63` — 核心主操作按钮、激活筛选胶囊、已选预约时段及订金确认强调色
- **香槟流金** `#B88E5A` — 首席艺术总监徽环、珠光高光点缀与会员身份勋章
- **植萃鼠尾草** `#3B7A62` — 实时可约时段指示点、已付订金凭证核验徽章与沙龙洁净提示

## 字体排版
- **杂志感视图标题、款式名称、技师姓名与电子预约卡抬头** — Cormorant Garamond（OFL），字重 500/600/700。请自托管字体文件。
- **导航标签、质感筛选胶囊、加项护理说明与操作按钮** — Plus Jakarta Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **预约时段、服务时长、价格金额、会员折扣与凭证编号** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：390px 移动视口内保持通透优雅的 4px 精品间距体系：屏幕左右留白 16px，双列图鉴网格间距 12px，磨砂卡片内边距 14px，每个质感筛选胶囊、甲型切换按钮、时段格子与底部导航热区均 >=44px。桌面端（>640px）采用 40px 舒展舞台留白，将 410px 杂志总览侧栏与 390px 极简移动展台以 52px 间距居中并排。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 原创纯代码绘制的杂志风 SVG 矢量艺术与 Lucide 图标，零外部图片请求。包含 [BRAND] 新月珍珠几何 SVG 徽标、6 款多层精细绘制的美甲质感与美睫图鉴 SVG 插画（3 枚立体甲片随选中甲型实时切换，呈现多层珠光釉面、丝绒猫眼磁吸光带、清透腮红果冻渐变、香槟镜面极光与法式细边工艺）、3 枚温润极简几何风技师人像徽章，以及清晰的确定性几何 SVG 核销二维码。

## 形状与圆角
- 圆角规范：主磨砂图鉴与凭证卡 22px，技师档位卡与预约明细面板 16px，时段矩阵单元格 12px，质感筛选胶囊、甲型开关与订金确认按钮 9999px，桌面建筑风视口外壳圆角 36px。（规范档位：`full`）

## 动效语言
- 切换甲型（杏仁甲、椭圆甲、梯形芭蕾甲、方圆甲）时，图鉴网格内所有 SVG 甲片轮廓路径在 240ms ease-out 内平滑变形。
- 悬停或点击款式色卡时，一道细腻半透明珠光高光在 320ms 内斜向掠过 SVG 甲片表面。
- 切换技师档位或开启会员礼遇时，底部悬浮预约摘要条与明细订金数值泛起 180ms 蔷薇晶纱微闪。
- 底部导航激活光晕以 220ms cubic-bezier(0.22, 1, 0.36, 1) 顺滑滑动，视图切换 160ms 柔和淡入。
- 所有光泽扫光、过渡与底部抽屉动效均严格遵循 prefers-reduced-motion: reduce。

## 品牌语气
通透温润、从容优雅、杂志感画册美学与细腻触感并重，呈现精品沙龙高级感而绝无杂乱与催单压迫感。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/nail-lash-beauty-salon-mini-app · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
