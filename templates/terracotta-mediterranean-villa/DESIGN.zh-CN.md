---
name: "陶土石灰地中海海岸别墅驻地官网"
name_en: "Terracotta Mediterranean Villa"
rounded: "full"
colors:
  sun_baked_limewash_plaster: "#F6EFE6"
  kiln_terracotta: "#C45A3B"
  aegean_cobalt: "#1D4E89"
  mediterranean_olive: "#566A46"
  sunlit_limestone_sand: "#EAE0D2"
  espresso_stone_ink: "#2B211A"
  warm_clay_slate: "#5A493E"
  sun_bleached_mortar_rule: "#DFD2C1"
  golden_hour_glaze: "#DDA15E"
typography:
  coastal_architectural_display_serif: { family: "Fraunces", weights: [400, 500, 600, 700] }
  sunlit_editorial_body_controls: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  solar_azimuth_kiln_telemetry: { family: "IBM Plex Mono", weights: [400, 500] }
spacing: "在 max-w-[1280px] 居中布局内铺陈开阔阳光的地中海建筑节律，配疏朗灰泥留白、24px–36px 拱龛内边距、釉面花砖分隔带以及 72px–96px 桌面端纵向节律（390px 移动端 48px）。"
radius: "地中海砖石弧拱几何：标志性手抹半圆拱门（首屏门廊与驻地套房采用 rounded-t-[160px]）、柔润 20px 石材露台面板、利落釉面方砖与圆石形日光预设签。"
---

# 陶土石灰地中海海岸别墅驻地官网 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **烈日石灰白墙** `#F6EFE6` — 主暖调手抹海岸石灰灰泥画布，散发宁静通透的地中海日光气息
- **窑烧赤陶红** `#C45A3B` — 标志性日晒红陶点缀、主行动按钮填充（配 #F6EFE6 净白字）、陶器剪影与日轨指示色
- **爱琴海钴蓝** `#1D4E89` — 深邃地中海海天视界、釉面马约利卡八角星纹、音频激活态与次级强调链接
- **地中海橄榄绿** `#566A46` — 庭院橄榄树冠枝叶、植物陶釉点缀与凉荫舒适度徽章
- **日光石灰岩沙** `#EAE0D2` — 抬升拱形壁龛凹面、日光模拟控台露台与收尾别墅尾注带
- **深焙石墨棕** `#2B211A` — 高对比衬线主标题与建筑铭文，保障明晰阅读体验（在 #F6EFE6 上达 WCAG AAA）
- **暖陶岩灰墨** `#5A493E` — 沉稳扎实的驻地随笔、窑炉手记与日光遥测标签（在 #F6EFE6 上达 WCAG AA+）
- **日晒灰浆细线** `#DFD2C1` — 柔和石灰岩建筑边框、拱门饰线与花砖饰带框边
- **黄金时刻暖釉** `#DDA15E` — 温暖午后斜阳光晕、黄昏金色高光与釉面花砖菱纹点缀

## 字体排版
- **海岸建筑展示衬线体** — Fraunces（OFL），字重 400/500/600/700。请自托管字体文件。
- **日光编排正文与控件体** — Plus Jakarta Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **日轨方位角与窑炉遥测体** — IBM Plex Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与布局
- 间距系统：在 max-w-[1280px] 居中布局内铺陈开阔阳光的地中海建筑节律，配疏朗灰泥留白、24px–36px 拱龛内边距、釉面花砖分隔带以及 72px–96px 桌面端纵向节律（390px 移动端 48px）。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码雕琢的地中海建筑艺术视觉：带实时日光角度阴影投射与爱琴海地平线的多层交互内联 SVG 三联拱廊庭院、几何内联 SVG 釉面马约利卡花砖饰带（太阳星、钴蓝格纹、赤陶人字拼）、4 幅拱形驻地建筑立面与 3 幅地中海设计语法图解——零外部照片或付费位图生成。

## 形状与圆角
- 圆角规范：地中海砖石弧拱几何：标志性手抹半圆拱门（首屏门廊与驻地套房采用 rounded-t-[160px]）、柔润 20px 石材露台面板、利落釉面方砖与圆石形日光预设签。（规范档位：`full`）

## 动效语言
- 访客将日光角度滑杆由清晨微光拖向黄金黄昏时，实时数学计算的日光阴影丝滑扫过内联 SVG 石灰拱门、凉棚木格栅与赤陶地砖。
- 温暖建筑缓动（380ms cubic-bezier(0.22, 1, 0.36, 1)），驱动日光预设跳转、地砖纹样切换与驻地档案展开。
- 开启海岸音频后，通过 Web Audio API 伴随宁静爱琴海海风潮涌与清润五声音阶陶铃轻叩。
- 所有区块在首屏绘制即完整可见（严禁依赖 opacity: 0 或 clip-path IntersectionObserver 隐藏陷阱），并严格尊重 prefers-reduced-motion。

## 品牌语气
阳光温润、从容不迫、充满灰泥触感且立足建筑本源——植根手工石灰粉刷、素烧红陶、橄榄树影、海风日光角度与宁静陶艺驻地待客之道，严禁出现任何公历年份或带日期的季节排期。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/terracotta-mediterranean-villa · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
