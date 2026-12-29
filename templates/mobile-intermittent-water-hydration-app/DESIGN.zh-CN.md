---
name: "移动端间歇饮水波浪补水应用"
name_en: "Mobile Intermittent Water Hydration App"
rounded: "full"
colors:
  daylight_mist: "#ECF5F7"
  frosted_glass: "#FFFFFF"
  glacier_rim: "#CBE3EC"
  abyssal_teal_ink: "#08242E"
  lagoon_turquoise: "#06B6D4"
  cerulean_crest: "#0EA5E9"
  roast_amber: "#F97316"
  seafoam_caption: "#4E6E7A"
typography:
  tonal_expressive_display_headlines_and_tank_readout: { family: "Outfit", weights: [500, 600, 700] }
  soft_airy_ui_body_and_preference_controls: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  milliliter_metrics_caffeine_mg_cadence_clock: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "桌面端 402px 展示视口内采用通透磨砂移动端排版（<=640px 下 100vw 贴边全幅）：外边距 16px、玻璃卡片间距 14px、快捷倒水按钮与底部导航栏触控高度 >=44px。"
radius: "桌面端展示外框 30px、液态水波容器罐 26px、磨砂玻璃卡片 20px、快捷倒水杯型按钮 14px、饮品胶囊与标签胶囊 999px。"
---

# 移动端间歇饮水波浪补水应用 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **日光晨雾** `#ECF5F7` — 通透日光展台画布与轻盈应用底色
- **磨砂玻璃白** `#FFFFFF` — 半透明磨砂玻璃卡片（rgba(255,255,255,0.78)）与清透高光
- **冰川细边** `#CBE3EC` — 玻璃镜面描边、未激活轨道环与柔和分割线
- **深海青墨** `#08242E` — 高对比度主文字与毫升数字读数
- **泻湖绿松** `#06B6D4` — 前景动态液态水波填充、激活倒水按钮与目标进度环
- **蔚蓝波峰** `#0EA5E9` — 次层谐波水浪、激活标签高亮与连续打卡光晕
- **烘烤琥珀** `#F97316` — 咖啡因抵消仪表弧线、意式浓缩标签与补水缺口提示
- **海沫灰青** `#4E6E7A` — 次级说明文字、节律时刻与饮品系数标注

## 字体排版
- **表现力色调标题与液位大数字** — Outfit（OFL），字重 500/600/700。请自托管字体文件。
- **轻盈界面正文与偏好控件** — Plus Jakarta Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **毫升指标、咖啡因毫克数与节律时钟** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：桌面端 402px 展示视口内采用通透磨砂移动端排版（<=640px 下 100vw 贴边全幅）：外边距 16px、玻璃卡片间距 14px、快捷倒水按钮与底部导航栏触控高度 >=44px。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 原创程序化 Canvas 与内联 SVG 视觉，零外部请求：带玻璃镜面反光与上升气泡的多层动态绿松液态水波容器、原创极简矢量器皿图标（意式小杯、直身水杯、玻璃水壶、茶叶杯、电解质闪电标）、半圆 SVG 咖啡因抵消仪表盘，以及 7 枚圆形迷你水波打卡球。

## 形状与圆角
- 圆角规范：桌面端展示外框 30px、液态水波容器罐 26px、磨砂玻璃卡片 20px、快捷倒水杯型按钮 14px、饮品胶囊与标签胶囊 999px。（规范档位：`full`）

## 动效语言
- 圆角玻璃容器内以 60fps requestAnimationFrame 持续驱动双谐波正弦液态水波模拟并伴柔和自然晃动（在 prefers-reduced-motion 下平缓定格为优雅曲线波面）
- 每次点击 +150ml、+250ml 或 +500ml 倒水按钮，触发瞬时波幅涌动并释放 8–12 颗缓缓上升的半透明微气泡
- 液位采用弹性阻尼平滑上涨（520ms cubic-bezier(0.22, 1, 0.36, 1)），同步驱动毫升读数流畅递增与 Web Audio 水滴音效
- 在波浪、节律、打卡与目标四个标签页之间应用 240ms 顺滑磨砂卡片切换过渡

## 品牌语气
日光磨砂光学通透感——清新、轻盈、富有触觉反馈且宁静克制，点缀明快的海洋青蓝。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/mobile-intermittent-water-hydration-app · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
