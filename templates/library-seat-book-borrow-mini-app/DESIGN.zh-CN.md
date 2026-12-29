---
name: "城市图书馆座位预约与借书小程序"
name_en: "Library Seat & Book Borrow Mini-App"
rounded: "full"
colors:
  archival_linen_paper: "#F6F2E9"
  ivory_index_card: "#FDFBF7"
  bookcloth_indigo: "#1C2A39"
  quiet_folio_slate: "#5E676E"
  reading_room_sage: "#2D6A5B"
  brass_lamp_ochre: "#C98A2C"
  sunlit_window_sky: "#4B7F9E"
  archive_terracotta: "#B8533C"
typography:
  literary_display_headings_room_names_and_book_titles: { family: "Newsreader", weights: [500, 600, 700] }
  navigation_tabs_amenity_filters_and_clean_ui_copy: { family: "Inter", weights: [400, 500, 600] }
  desk_codes_focus_countdown_call_numbers_isbns_and_barcode_ids: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "390px 移动外壳内采用沉静 4px 网格：左右 16px 边距、12px 卡片间距、16px 卡片内边距，楼层切换、设施筛选、平面图座位、计时按钮与底部导航均满足 >=44px 触控热区。桌面端（>640px）保留 48px 舞台留白，居中排布 420px 静谧自习控制栏与 390px 建筑感移动视口外壳，栏距 56px。"
radius: "象牙档案卡片与读者证 16px、座位平面图块与微缩书封 12px、设施筛选胶囊与归还倒计时徽标 9999px、桌面端移动视口外壳圆角 34px。"
---

# 城市图书馆座位预约与借书小程序 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **档案亚麻纸** `#F6F2E9` — 移动外壳主暖纸底色与静谧阅读空间画布
- **象牙索引卡** `#FDFBF7` — 抬升态座位检视卡、在借图书卡与清爽档案面板
- **精装布面靛蓝** `#1C2A39` — 文学衬线主标题、数字读者证卡片底色与清晰正文墨色
- **静页岩灰** `#5E676E` — 索书号、次级楼层注记、未选中标签与静音分贝读数
- **阅览室鼠尾草绿** `#2D6A5B` — 主操作按钮、空闲座位填充色、健康借期条与激活标签高亮
- **黄铜台灯赭金** `#C98A2C` — 电源插座徽标、已入座书桌光环、环形专注计时弧与扫描光束
- **晴窗天蓝** `#4B7F9E` — 靠窗采光筛选胶囊与平面图北侧日光窗带强调色
- **典藏陶红** `#B8533C` — 已占用座位标识与剩余 2 天临期还书警示徽标

## 字体排版
- **文学展示标题、阅览区名称与图书书名** — Newsreader（OFL），字重 500/600/700。请自托管字体文件。
- **底部导航、设施筛选与界面正文** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **座位编号、专注倒计时、索书号、ISBN 与条码卡号** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：390px 移动外壳内采用沉静 4px 网格：左右 16px 边距、12px 卡片间距、16px 卡片内边距，楼层切换、设施筛选、平面图座位、计时按钮与底部导航均满足 >=44px 触控热区。桌面端（>640px）保留 48px 舞台留白，居中排布 420px 静谧自习控制栏与 390px 建筑感移动视口外壳，栏距 56px。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 定制纯代码绘制的档案感矢量图形，零外部图片请求。阅览室平面图为建筑 SVG 蓝图，含 2 层楼 14 个可点击座位、北向采光墙与静音分区；自助扫码器采用矢量取景框；每本虚构图书配极简排版微缩 SVG 书封；数字读者证呈现确定性 SVG Code-128 风格条形码。

## 形状与圆角
- 圆角规范：象牙档案卡片与读者证 16px、座位平面图块与微缩书封 12px、设施筛选胶囊与归还倒计时徽标 9999px、桌面端移动视口外壳圆角 34px。（规范档位：`full`）

## 动效语言
- 点击 SVG 平面图空闲书桌时，220ms 平滑展开黄铜台灯赭金光环并更新下方座位卡。
- 运行专注打卡计时器时，SVG 环形黄铜倒计时弧每秒平滑插值递减，零布局抖动。
- 自助借书扫码取景框扫过柔和黄铜水平光束（遵循 prefers-reduced-motion）并在扫码时闪现鼠尾草绿确认徽章。
- 点击在借图书续借时，倒计时进度条 260ms 顺滑伸展并从赭金/陶红过渡为阅览室鼠尾草绿。
- 底部 4 项导航激活胶囊以 200ms cubic-bezier(0.22, 1, 0.36, 1) 优雅滑动。

## 品牌语气
静谧、学院书卷气、从容温润的档案纸质感，兼具清晰实用性与零视觉杂音。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/library-seat-book-borrow-mini-app · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
