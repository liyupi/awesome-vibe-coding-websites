---
name: "亲自然温室生态工作室"
name_en: "Biophilic Conservatory Eco Studio"
rounded: "full"
colors:
  sunlit_travertine: "#F7F5EE"
  rainforest_canopy: "#1C4332"
  warm_cedar_bark: "#9B6B43"
  mist_sage: "#DCE8DF"
  sunlit_limestone: "#EFECE1"
  fern_leaf_accent: "#3D7A5A"
  moss_slate_ink: "#365143"
  dappled_sunbeam: "#D8A85B"
typography:
  biophilic_display_arch_headings: { family: "Fraunces", weights: [400, 500, 600, 700] }
  architectural_body_interactive_ui: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  botanical_telemetry_specimen_indices: { family: "IBM Plex Mono", weights: [400, 500] }
spacing: "在 max-w-[1280px] 居中容器中铺展舒朗日光建筑节律，配 24px–36px 圆拱面板内边距、纤细暖雪松分隔线以及 72px–96px 桌面端区块间距（390px 移动端 48px）。"
radius: "有机圆拱温室几何语言：首屏中庭与项目图版采用圆顶拱门顶部（rounded-t-[160px]），配柔和 24px 植物工作台面板、14px 控件槽与 9999px 鹅卵石胶囊按钮。"
---

# 亲自然温室生态工作室 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **暖阳洞石** `#F7F5EE` — 主暖调建筑石灰岩基底，提供明媚日光宁静感与清晰可读性
- **深雨林冠层** `#1C4332` — 高对比主展示排版、拱框描边、主按钮填充与深邃叶色油墨（在 #F7F5EE 上达 WCAG AAA）
- **暖雪松树皮** `#9B6B43` — 建筑实木花槽、拱门镶边高光、激活态下划线与有机土壤暖意
- **薄雾鼠尾草** `#DCE8DF` — 抬升温室标本面板、植物匹配徽章与通透呼吸感指标表面
- **暖阳石灰岩** `#EFECE1` — 次级凹陷表面区块、项目生态档案面板与收尾温室页脚
- **蕨叶绿点缀** `#3D7A5A` — 激活态微生态滑杆、O2 释氧圆弧填充与健康植栽指示色
- **苔藓石板墨** `#365143` — 清晰易读的次级建筑说明、植物拉丁文注脚与遥测标签（在 #F7F5EE 上达 WCAG AA）
- **斑驳日光金** `#D8A85B` — 暖阳角度辉光、光照强度标识与拱门日光高光细环

## 字体排版
- **亲自然展示与拱框标题体** — Fraunces（OFL），字重 400/500/600/700。请自托管字体文件。
- **建筑正文与交互界面体** — Plus Jakarta Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **植物遥测与标本编号等宽体** — IBM Plex Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与布局
- 间距系统：在 max-w-[1280px] 居中容器中铺展舒朗日光建筑节律，配 24px–36px 圆拱面板内边距、纤细暖雪松分隔线以及 72px–96px 桌面端区块间距（390px 移动端 48px）。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码雕琢的亲自然视觉建筑：嵌于多层定制内联 SVG 洞石温室拱门与盆栽剪影内的实时 HTML5 Canvas 斑驳叶影日光投影、10 枚定制内联 SVG 植物叶片标本、4 幅圆拱建筑立面图以及 SVG 亲自然语法图解——零图库照片或外部位图素材。

## 形状与圆角
- 圆角规范：有机圆拱温室几何语言：首屏中庭与项目图版采用圆顶拱门顶部（rounded-t-[160px]），配柔和 24px 植物工作台面板、14px 控件槽与 9999px 鹅卵石胶囊按钮。（规范档位：`full`）

## 动效语言
- 从容植物缓动（380ms cubic-bezier(0.22, 1, 0.36, 1)），驱动日光角度切换、CO2/O2 仪表指针扫掠与植物列表筛选。
- 首屏洞石温室 Canvas 持续以 60fps 渲染轻柔斑驳叶影摇曳，在 prefers-reduced-motion 下优雅静止为阳光定格构图。
- 光照鹅卵石按钮、房间预设与种植清单开关具备柔和触感回弹，在开启雨滴音频时伴随轻盈的 Web Audio 水滴鸣音。
- 所有区块在首屏绘制即完整可见（严禁依赖 opacity: 0 或 clip-path IntersectionObserver 隐藏陷阱），并严格尊重 prefers-reduced-motion。

## 品牌语气
温暖、疗愈、沉静且具备建筑精确感——融合植物拉丁学名、室内空气净化指标、雪松与洞石材料诚实度以及舒朗日光质感，严禁出现任何公历年份或日期。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/biophilic-conservatory-eco-studio · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
