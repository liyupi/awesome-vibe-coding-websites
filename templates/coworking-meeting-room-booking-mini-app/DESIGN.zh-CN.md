---
name: "共享办公会议室预约小程序"
name_en: "Coworking Meeting Room Booking Mini-App"
rounded: "full"
colors:
  architectural_stone_white: "#F7F6F2"
  gallery_paper_white: "#FFFFFF"
  warm_limestone: "#ECEAE2"
  slate_ink: "#182026"
  graphite_slate: "#53606B"
  swiss_grid_hairline: "#D8D6CC"
  sage_availability_green: "#2F7D57"
  deep_forest_pine: "#1F5A3E"
  warm_amber_ochre: "#C9821E"
  blueprint_cobalt: "#2457A7"
typography:
  swiss_display_architectural_room_headings: { family: "Archivo", weights: [600, 700] }
  body_amenity_chips_mini_app_controls: { family: "IBM Plex Sans", weights: [400, 500, 600, 700] }
  time_slots_room_codes_credits_wi_fi_keys: { family: "IBM Plex Mono", weights: [500, 600] }
spacing: "移动端内容左右内边距 16px，严谨的 8px/12px 瑞士节奏，1px 细线网格规则，底部固定导航栏高 64px，所有可交互点击热区不小于 44px x 44px。在桌面端（>=1024px）采用 1220px 居中建筑展台，左侧为 380px 办公场景控制栏，右侧并排呈现 402px x 820px 细边框移动视口，间距 40px。"
radius: "克制的瑞士建筑几何：桌面视口外框 22px，平面图画布与票券卡片 16px，时段块与筛选标签 10px，等宽房间编号标签 6px，状态圆点与 NFC 脉冲环为 999px 正圆。"
---

# 共享办公会议室预约小程序 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **建筑石材白** `#F7F6F2` — 移动端主画布与沉静石膏质感桌面展台底色
- **美术馆纸白** `#FFFFFF` — SVG 平面图画布、半小时排期卡、门禁面板与访客票券的浮层底色
- **温润石灰石** `#ECEAE2` — 建筑平面图走廊底色、不可选时段格与分段控件槽底色
- **岩板墨黑** `#182026` — 瑞士主标题、建筑墙体线条、核心按钮与等宽表格标签（对比度超过 13:1）
- **石墨岩灰** `#53606B` — 次级元数据、会议室设备清单、楼层坐标与辅助说明
- **瑞士网格细线** `#D8D6CC` — 利落 1px 结构分割线、平面图坐标刻度、卡片分隔与底栏边框
- **鼠尾草空闲绿** `#2F7D57` — 实时空闲状态圆点、NFC 门禁开锁脉动涟漪与确认预约徽标
- **深松森林绿** `#1F5A3E` — 高对比鼠尾草绿悬停态与深色空闲标签底色
- **暖琥珀赭石** `#C9821E` — 即将释放 / 紧张余量状态圆点与高人气会议室提示
- **蓝图钴蓝** `#2457A7` — 平面图当前选中房间多边形描边与淡晕、所选时段块及访客通行证印章

## 字体排版
- **瑞士展示标题与建筑房间名** — Archivo（OFL），字重 600/700。请自托管字体文件。
- **正文、设备标签与小程序控件** — IBM Plex Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **时段、房间编码、积分与 Wi-Fi 密钥** — IBM Plex Mono（OFL），字重 500/600。请自托管字体文件。

## 间距与布局
- 间距系统：移动端内容左右内边距 16px，严谨的 8px/12px 瑞士节奏，1px 细线网格规则，底部固定导航栏高 64px，所有可交互点击热区不小于 44px x 44px。在桌面端（>=1024px）采用 1220px 居中建筑展台，左侧为 380px 办公场景控制栏，右侧并排呈现 402px x 820px 细边框移动视口，间距 40px。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码绘制的瑞士建筑风 SVG 矢量图，零外部图片请求：两套可切换交互建筑平面图（3F 艺廊工作室与 4F 露台套房），含墙体、玻璃隔断、工位、静音亭、会议室与可点击空闲状态多边形；定制同心 NFC 电磁波插画；以及会员门禁、办公 Wi-Fi 与访客通行证的确定性几何矢量二维码矩阵。

## 形状与圆角
- 圆角规范：克制的瑞士建筑几何：桌面视口外框 22px，平面图画布与票券卡片 16px，时段块与筛选标签 10px，等宽房间编号标签 6px，状态圆点与 NFC 脉冲环为 999px 正圆。（规范档位：`full`）

## 动效语言
- 一键开门时释放 3 层错落扩散的鼠尾草绿同心 NFC 脉冲环（1.4s cubic-bezier(0.16, 1, 0.3, 1)）并配合门锁开启提示（prefers-reduced-motion 下降级为即时激活状态）。
- 点选 SVG 平面图上的任意工位、静音亭或会议室时，蓝图钴蓝多边形平滑高亮并伴随详情卡 180ms 滑入更新。
- 半小时时段块、筛选胶囊与门禁区域标签具备利落 150ms 微缩按压反馈（0.98）。
- 生成新访客通行证后，带虚线撕口的访客票券以 240ms ease-out 滑入列表顶部。

## 品牌语气
沉静、建筑感、克制精准的瑞士网格秩序，配以利落细线结构与称手的移动空间实用体验。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/coworking-meeting-room-booking-mini-app · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
