---
name: "移动端磁吸无线充电光环状态胶囊"
name_en: "Mobile Battery Charging Status Pill"
rounded: "full"
colors:
  pitch_obsidian: "#08090C"
  graphite_chassis: "#111319"
  anodized_slate: "#1B1F2A"
  hairline_rim: "#272D3C"
  volt_acid: "#B6FF3B"
  plasma_cyan: "#38BDF8"
  turbo_amber: "#FF9F1C"
  titanium_white: "#F4F6FA"
  telemetry_mist: "#8892A6"
typography:
  status_pill_headers_wattage_tier_tabs_drawer_labels: { family: "Space Grotesk Variable", weights: [500, 600, 700] }
  rolling_percentage_odometer_wattage_voltage_thermal_telemetry_code_snippets: { family: "JetBrains Mono Variable", weights: [400, 500, 600, 700] }
spacing: "全视口居中零装饰玄曜黑陈列舞台（min-h-[100dvh] w-full flex items-center justify-center px-4 py-6 于 390px 移动端，p-8 于 1440px 桌面端），严格 0px 水平溢出。一体化组件外壳限宽 max-w-[384px] w-full，顶部状态胶囊、居中 264px（移动端）/ 280px（桌面端）发光能量光环与底部三档功率切换胶囊之间保持 20px 垂直韵律。"
radius: "顶部紧凑状态胶囊全胶囊圆角（9999px），中央光环纯圆（9999px），温控与电学遥测徽章 14px（rounded-[14px]），底部三档功率分段胶囊全胶囊圆角（9999px），角落 Controls/Code 胶囊全胶囊圆角（9999px）。"
---

# 移动端磁吸无线充电光环状态胶囊 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **玄曜漆黑** `#08090C` — 纯净零装饰陈列舞台背景，令发光充电能量光环通透悬浮
- **石墨机身** `#111319` — 机加工哑光曜黑充电状态胶囊与遥测表圈底面
- **阳极板岩** `#1B1F2A` — 内凹分段功率切换槽位与精致内层线圈轨道
- **精密微棱** `#272D3C` — 1px 精密切边描边与充电表盘外围分度刻度线
- **电光酸绿** `#B6FF3B` — 45W 默认疾充光环与状态胶囊的核心高能伏特强调色
- **等离子天青** `#38BDF8` — 15W 轻盈节能模式的冷调感应光环色与精密电压指标色
- **极速琥珀** `#FF9F1C` — 100W 极速模式的高输出流光能量晕与峰值温控标识色
- **钛白高光** `#F4F6FA` — 高对比度滚动百分比里程表数字与核心状态排版色
- **遥测轻雾** `#8892A6` — 次级电压/电流标签、温控说明文案与弱化控制栏文字

## 字体排版
- **状态胶囊标题、功率档位切换标签与抽屉界面** — Space Grotesk Variable（OFL），字重 500/600/700。请自托管字体文件。
- **滚动百分比里程表、功率/电压/温控遥测与代码片段** — JetBrains Mono Variable（OFL），字重 400/500/600/700。请自托管字体文件。

## 间距与布局
- 间距系统：全视口居中零装饰玄曜黑陈列舞台（min-h-[100dvh] w-full flex items-center justify-center px-4 py-6 于 390px 移动端，p-8 于 1440px 桌面端），严格 0px 水平溢出。一体化组件外壳限宽 max-w-[384px] w-full，顶部状态胶囊、居中 264px（移动端）/ 280px（桌面端）发光能量光环与底部三档功率切换胶囊之间保持 20px 垂直韵律。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码绘制的玄曜黑硬件遥测 HUD：高分屏 Canvas 2D 流体粒子磁吸充电光环与加色等离子光晕、同心精密表盘刻度、SVG 径向进度弧、利落 Lucide React 电源/温控/音效图标以及机加工哑光曜黑胶囊表面。零位图与零外部链接。

## 形状与圆角
- 圆角规范：顶部紧凑状态胶囊全胶囊圆角（9999px），中央光环纯圆（9999px），温控与电学遥测徽章 14px（rounded-[14px]），底部三档功率分段胶囊全胶囊圆角（9999px），角落 Controls/Code 胶囊全胶囊圆角（9999px）。（规范档位：`full`）

## 动效语言
- 60fps Canvas 2D 流体粒子光环沿电量进度弧渲染 96 颗确定性种子轨道能量微粒与多层径向辉光带；在 15W Eco（轻柔流转）、45W Rapid（聚焦涡旋）与 100W Turbo（高能脉冲）间切换时，角速度、拖尾长度与等离子辉度平滑插值过渡
- 点击磁吸落座（Tap-to-dock）交互以利落弹簧物理压缩光环（scale 0.93 -> 1.035 -> 1.0，stiffness 520、damping 24），在画布上激起向外扩散的同心发光冲击波环，同步吸附展开顶部状态胶囊显示感应锁定，并在开启音效时播放细腻的 Web Audio 磁吸卡扣声与谐波嗡鸣
- 滚动百分比里程表在实时涓流充电递增或用户于 Controls 拖动电量滑块时，沿弹簧轨道（280ms 弹簧）独立纵向滚动每一位数字列
- 底部三档功率分段控制器经由 Motion 共享布局弹簧（stiffness 460、damping 32）在 15W Eco、45W Rapid 与 100W Turbo 间顺滑滑移高亮激活胶囊底面
- 全部画布粒子流速、冲击波与滚动数字严格遵循 prefers-reduced-motion，在减弱动效偏好下呈现沉静锐利的静态发光进度弧与即时数字切换，抑制连续轨道湍流

## 品牌语气
精密暗黑 SaaS、电光金融级遥测、机加工硬件质感、流光通透且凌厉精准。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/mobile-battery-charging-status-pill · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
