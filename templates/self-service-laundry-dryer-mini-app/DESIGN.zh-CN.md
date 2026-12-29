---
name: "智能自助洗烘洗衣房小程序"
name_en: "Self-Service Laundry Dryer Mini App"
rounded: "none"
colors:
  daylight_frost_stage: "#EEF6FA"
  soapy_white_canvas: "#F8FBFD"
  pure_frosted_glass: "#FFFFFF"
  mist_aqua_hairline: "#D2E6F0"
  deep_slate_navy: "#112233"
  cool_harbor_muted: "#567085"
  sky_aqua_primary: "#0EA5E9"
  translucent_aqua_glaze: "#DFF3FD"
  fresh_mint_free: "#10B981"
  mint_bubble_tint: "#DCFCE7"
  warm_dryer_apricot: "#F59E0B"
  apricot_glow_tint: "#FEF3C7"
typography:
  clean_geometric_display_headings_and_station_banner: { family: "Outfit", weights: [500, 600, 700] }
  calm_workspace_ui_controls_cycle_labels_and_alerts: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  live_countdown_timer_machine_bay_ids_temperatures_and_wallet_figures: { family: "JetBrains Mono", weights: [500, 600, 700] }
spacing: "双形态移动小程序布局：移动端（<=640px，按 390x844 校验）为全屏贴边原生外壳（w-full min-h-[100dvh]，左右 16px 内边距，零外框，零横向溢出，底部磨砂固定导航栏上方预留 84px 安全留白）；桌面端（>=641px，按 1440x900 校验）采用居中工作室双栏构图，将 396x812px（max-h-[calc(100vh-48px)]）中性建筑感磨砂玻璃展示框与 340px 场景控制侧栏以 40px 间距并置。"
radius: "桌面端中性展示外框 32px（移动端 <=640px 为 0px 全贴边），磨砂机位卡与计时环容器 22px，程序选项块 16px，状态胶囊、开关与圆形滚筒视窗 9999px。"
---

# 智能自助洗烘洗衣房小程序 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **日光微霜舞台** `#EEF6FA` — 桌面端工作室画布底色，配柔和日光水蓝氛围光晕
- **洁净皂白画布** `#F8FBFD` — 移动应用主视口表面，清透明亮
- **纯净磨砂玻璃** `#FFFFFF` — 半透明磨砂机位卡片、程序配置抽屉与计时环容器
- **水雾蓝细描边** `#D2E6F0` — 1px 磨砂玻璃卡片边线、内部分隔线与中性展示框边沿
- **深岩藏青墨色** `#112233` — 高对比 WCAG AAA 级主标题、机位编号与倒计时数字
- **静港灰蓝文字** `#567085` — 辅助公斤容量、程序说明与水温副标文字
- **晴空水蓝主色** `#0EA5E9` — 主视觉强调色：旋转洗衣水波、激活导航胶囊与启动洗烘主按钮
- **透水釉蓝底色** `#DFF3FD` — 磨砂天蓝状态胶囊、运转洗衣卡浅底与选中程序高亮
- **清新薄荷空闲** `#10B981` — 空闲可用机位角标、冷水节能标识与提醒开启圆点
- **薄荷泡泡浅底** `#DCFCE7` — 空闲机位胶囊容器与节水环保提示条
- **暖烘杏橙辅色** `#F59E0B` — 次视觉强调色：运转烘干机热风漩涡、待取衣徽标与高温除菌强调
- **杏橙柔光浅底** `#FEF3C7` — 烘干机卡片暖色高光与洗毕取衣提醒容器

## 字体排版
- **利落几何展示标题与站点横幅** — Outfit（OFL），字重 500/600/700。请自托管字体文件。
- **宁静工作区控件、程序标签与提醒文案** — Plus Jakarta Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **实时倒计时、机位编号、水温与钱包金额** — JetBrains Mono（OFL），字重 500/600/700。请自托管字体文件。

## 间距与布局
- 间距系统：双形态移动小程序布局：移动端（<=640px，按 390x844 校验）为全屏贴边原生外壳（w-full min-h-[100dvh]，左右 16px 内边距，零外框，零横向溢出，底部磨砂固定导航栏上方预留 84px 安全留白）；桌面端（>=641px，按 1440x900 校验）采用居中工作室双栏构图，将 396x812px（max-h-[calc(100vh-48px)]）中性建筑感磨砂玻璃展示框与 340px 场景控制侧栏以 40px 间距并置。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：全部视觉均在 DrumArt.tsx 中以纯代码动态 SVG 绘制：泡沫漩涡品牌徽标、8 枚实时动画前开滚筒洗衣机与烘干机视窗（带旋转提升筋、晃动皂泡水波、暖烘干气流带）及高精度圆形 SVG 倒计时环。零外部图片与图库照片。

## 形状与圆角
- 圆角规范：桌面端中性展示外框 32px（移动端 <=640px 为 0px 全贴边），磨砂机位卡与计时环容器 22px，程序选项块 16px，状态胶囊、开关与圆形滚筒视窗 9999px。（规范档位：`none`）

## 动效语言
- 运转中的洗衣机呈现连续平滑 SVG 滚筒旋转（3.2s 匀速提升筋转动），运转中的烘干机呈现柔和暖气流旋动（4.4s），配半透明皂泡上浮；在 prefers-reduced-motion 下平滑减速或暂停。
- 倒计时圆环采用平滑 SVG stroke-dashoffset 推进（400ms ease-out），与实时跳动秒数同步。
- 洗烘程序配置抽屉与即时提示条采用利落弹簧上滑（240ms cubic-bezier(0.22, 1, 0.36, 1)）。

## 品牌语气
清新、通透、宁静工作区般的清晰度搭配轻快触感动效——洁净磨砂玻璃、日光水色与一目了然的实时设备反馈。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/self-service-laundry-dryer-mini-app · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
