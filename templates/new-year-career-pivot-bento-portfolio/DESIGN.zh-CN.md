---
name: "新年职业转型 Bento 个人品牌作品集"
name_en: "New Year Career Pivot Bento Portfolio"
rounded: "full"
colors:
  porcelain_daylight_canvas: "#F1F5FA"
  frosted_glass_tile: "#FFFFFF"
  obsidian_ink: "#0B1324"
  glacier_cobalt: "#1D4ED8"
  new_year_vermilion: "#E5482B"
  beacon_emerald: "#059669"
  warm_paper_linen: "#F6F1E7"
  obsidian_glass_canvas: "#070B14"
typography:
  editorial_display_serif: { family: "Fraunces", weights: [500, 600, 700] }
  frosted_ui_body_sans: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  telemetry_radar_mono: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "居中建筑感容器 max-w-[1280px]，桌面端外边距 20px–28px，移动端边距 16px，桌面端 Bento 网格间距 16px（390px 移动端 12px），卡片内边距 24px–28px，确保视觉呼吸充沛。"
radius: "雕塑感同心嵌套圆角：外层 Bento 瓦片 28px，内嵌预览框与人像框 18px，表单输入与内嵌芯片 12px，皮肤切换与状态徽章 9999px 全圆角胶囊。"
---

# 新年职业转型 Bento 个人品牌作品集 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **瓷白日光画布** `#F1F5FA` — 默认「瓷白日光」主题背景画布，叠加柔和的天空钴蓝与暖晨微光径向环境光场。
- **磨砂玻璃瓦片** `#FFFFFF` — 12 列 Bento 网格使用的半透明玻璃卡片表面（78% 不透明度配 18px 背景模糊与 1px 镜面顶边）。
- **曜墨深黑** `#0B1324` — 浅色皮肤下的展示大标题与高对比正文墨色（达到 WCAG AAA 标准）。
- **冰川钴蓝** `#1D4ED8` — 标志性主强调色，贯穿首屏转型焦点、6 轴 SVG 雷达多边形、主行动按钮与激活筛选胶囊。
- **新年朱砂红** `#E5482B` — 节庆印记次强调色，用于新年特辑印章、雷达能力增量标签与代表作高光标注。
- **翡翠灯塔绿** `#059669` — Q1 实时可用性状态灯塔呼吸脉动、正向成果指标与已确认预约档期标识。
- **暖纸棉麻** `#F6F1E7` — 「暖纸」皮肤画布底色，搭配档案馆棉纸卡片、深胡桃墨色与朱砂赤陶强调色。
- **曜石玻璃画布** `#070B14` — 「曜石玻璃」皮肤深色画布，搭配烟熏暗玻卡片、雪花石膏文字、电光天蓝与珊瑚星火强调色。

## 字体排版
- **编排展示衬线** — Fraunces（OFL），字重 500/600/700。请自托管字体文件。
- **磨砂界面与正文无衬线** — Plus Jakarta Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **指标与雷达等宽体** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：居中建筑感容器 max-w-[1280px]，桌面端外边距 20px–28px，移动端边距 16px，桌面端 Bento 网格间距 16px（390px 移动端 12px），卡片内边距 24px–28px，确保视觉呼吸充沛。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：首屏身份 Bento 卡由一张自然日光棚拍虚构人物肖像（public/images/portrait-alex.webp，自 VibeFather 素材本地下载）锚定；四套代表作界面预览、6 轴交互式 SVG 能力雷达、KPI 趋势折线与个人几何徽章均为自适应三套皮肤的精细内联 SVG 与交互组件。

## 形状与圆角
- 圆角规范：雕塑感同心嵌套圆角：外层 Bento 瓦片 28px，内嵌预览框与人像框 18px，表单输入与内嵌芯片 12px，皮肤切换与状态徽章 9999px 全圆角胶囊。（规范档位：`full`）

## 动效语言
- 全部内容加载即刻可见（opacity: 1，无隐藏 clip-path 遮罩）；交互式 Bento 瓦片悬停时以 220ms 弹性微抬升 -2px translateY 并提亮顶部镜面高光边。
- 切换瓷白日光、暖纸与曜石玻璃三套皮肤时，所有 CSS 变量在 280ms 内平滑过渡。
- 6 轴 SVG 能力雷达图在对比、主攻与基线三种模式间切换时，多边形以 360ms cubic-bezier(0.22, 1, 0.36, 1) 流畅插值变形并高亮悬停/聚焦顶点。
- 翡翠绿 Q1 可用性状态圆点配 2.4s 轻柔径向呼吸环（在 prefers-reduced-motion 下保持静止）。
- 案例实时预览抽屉与 Q1 咨询预约抽屉以 260ms 滑入并淡入背景模糊，支持 Esc 与遮罩关闭。

## 品牌语气
建筑感、通透、笃定、凝练且精工细作——宛如以磨砂玻璃呈现的独立工业设计专著。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/new-year-career-pivot-bento-portfolio · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
