---
name: "移动端可展开撕线票根通行证"
name_en: "Mobile Expandable Ticket Stub Pass"
rounded: "full"
colors:
  warm_alabaster_stage: "#F7F4EE"
  archival_cotton_paper: "#FFFDF9"
  radiant_scanner_white: "#FFFFFF"
  linen_grid_divider: "#E5DEC9"
  swiss_vermilion: "#D9381E"
  transit_cobalt: "#1D4ED8"
  wallet_check_emerald: "#15803D"
  press_carbon_ink: "#171512"
  archival_warm_slate: "#6B655C"
  boost_stage_veil: "#141210"
typography:
  editorial_event_program_headline_in_upper_ticket_stub: { family: "Instrument Serif", weights: [400] }
  issuer_masthead_venue_line_holder_name_action_buttons_controls: { family: "Inter Variable", weights: [400, 500, 600, 700] }
  swiss_seat_matrix_values_gate_code_pass_serial_code_snippets: { family: "JetBrains Mono Variable", weights: [400, 500, 600] }
spacing: "全视口居中零装饰暖雪花石膏陈列舞台（min-h-[100dvh] w-full flex items-center justify-center px-3.5 py-5 sm:p-8），在 390x844 移动端与 1440x900 桌面端严格 0px 水平溢出。居中齿孔票根限宽 w-full max-w-[380px]，配利落 20px–22px 水平内边距、均衡 14px–16px 瑞士网格纵向带、精准对齐虚线撕口的 14px 半圆双侧缺口，以及高度不小于 42px 的舒适移动端操作按钮。"
radius: "外层典藏票根卡片 24px（rounded-[24px]）并在撕线左右边缘内嵌 14px 正圆缺口，QR 检票内框 16px（rounded-2xl），撕线折叠胶囊与状态徽章全胶囊（9999px），亮度增强与加入卡包操作按钮 14px（rounded-[14px]），右下角悬浮 Controls/Code 胶囊全胶囊（9999px）。"
---

# 移动端可展开撕线票根通行证 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **暖雪花石膏舞台** `#F7F4EE` — 纯净温润雪花石膏零装饰工作室画布，托衬齿孔票根并与两侧半圆缺口无缝衔接
- **典藏棉纸白** `#FFFDF9` — 具纸张温度的暖白票面底色，承载利落瑞士网格极细分隔线
- **检票高反白** `#FFFFFF` — 开启亮度增强模式时抬升呈现的高对比纯净白 QR 检票区底面
- **亚麻网格细线** `#E5DEC9` — 勾勒 1px 瑞士排印标尺线、卡片描边与虚线齿孔撕口线的暖麻线色
- **瑞士朱砂红** `#D9381E` — 默认 [ACCENT_HEX] 瑞士印刷定位色条、优先闸口标示与激活焦点高亮色
- **城际钴蓝** `#1D4ED8` — Controls 内可选瑞士轨交油墨色板，适配城际快线票面风格
- **卡包翡翠绿** `#15803D` — 已存入卡包弹簧确认态色调与实时检票就绪指示点色
- **凸版炭黑墨** `#171512` — 高对比瑞士演出主标题、座次编号、QR 码方块与主墨色按钮填充
- **典藏暖石板** `#6B655C` — 大写瑞士字段微标（GATE、SECTION、ROW、SEAT）、场馆副行与票号说明色
- **聚光暗幕遮罩** `#141210` — 仅在开启亮度增强开关时于票根背后柔和浮现的环境调暗遮罩层（透明度 0.42）

## 字体排版
- **票根上半区编辑风节目/线路大标题** — Instrument Serif（OFL），字重 400。请自托管字体文件。
- **发行方眉标、场馆行、持票人姓名、操作按钮与控制面板** — Inter Variable（OFL），字重 400/500/600/700。请自托管字体文件。
- **瑞士座次矩阵数值、闸口编号、票面序列号与代码片段** — JetBrains Mono Variable（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：全视口居中零装饰暖雪花石膏陈列舞台（min-h-[100dvh] w-full flex items-center justify-center px-3.5 py-5 sm:p-8），在 390x844 移动端与 1440x900 桌面端严格 0px 水平溢出。居中齿孔票根限宽 w-full max-w-[380px]，配利落 20px–22px 水平内边距、均衡 14px–16px 瑞士网格纵向带、精准对齐虚线撕口的 14px 半圆双侧缺口，以及高度不小于 42px 的舒适移动端操作按钮。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码打造的瑞士典藏纸票工艺，包含带洁净静区与三枚精密定位回字块的确定性 25x25 矢量 SVG QR 检票矩阵（src/components/QrMatrixSvg.tsx）、利落 SVG 线性核验条形码、极简几何场馆徽标、真实半圆齿孔撕口缺口与 Lucide React 图标。零位图、零外部链接。

## 形状与圆角
- 圆角规范：外层典藏票根卡片 24px（rounded-[24px]）并在撕线左右边缘内嵌 14px 正圆缺口，QR 检票内框 16px（rounded-2xl），撕线折叠胶囊与状态徽章全胶囊（9999px），亮度增强与加入卡包操作按钮 14px（rounded-[14px]），右下角悬浮 Controls/Code 胶囊全胶囊（9999px）。（规范档位：`full`）

## 动效语言
- 齿孔下方 QR 票区通过 Motion AnimatePresence 驱动高度、透明度与细腻纵向抬升弹簧（stiffness 340、damping 32）顺滑展折，同步令撕线箭头利落旋转 180 度呈现清脆折纸质感
- 亮度增强开关以 280ms ease-out 柔和淡入票根背后的暗调聚光遮罩，同时将 QR 底槽提亮为纯净 #FFFFFF 并增强高对比立体投影，还原真实检票高亮度增强体验
- 加入卡包按钮响应 0.96 按压缩放阻尼，随后经 Motion 弹簧平滑形变为确认态「已存入卡包」胶囊，并伴随弹性 SVG 勾选路径绘制（pathLength 0 -> 1，320ms）与轻柔微脉冲
- 展开状态下有一道极克制的半透明光学防伪光泽沿 QR 框边缘缓缓掠过（prefers-reduced-motion 下自动关闭）
- 所有折叠弹簧、聚光暗幕过渡与勾选回弹均严格遵循 prefers-reduced-motion，在减弱动效偏好下干净切换无弹跳

## 品牌语气
温润典藏棉纸质感、利落瑞士网格排印、美术馆门票级编辑工艺，克制而富于纸张触感。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/mobile-expandable-ticket-stub-pass · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
