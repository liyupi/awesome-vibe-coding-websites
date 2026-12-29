---
name: "哥特暗调衬线珍本出版社官网"
name_en: "Gothic Editorial Dark Serif Site"
rounded: "none"
colors:
  pitch_velvet_obsidian: "#09080A"
  cloister_slate: "#131116"
  bone_parchment_ink: "#EAE4D7"
  deep_oxblood_crimson: "#8C1D2C"
  rubricated_wax_highlight: "#B82D40"
  pewter_silver_hairline: "#3A363D"
  weathered_limestone: "#B8B0A4"
  tarnished_pewter: "#9E98A4"
typography:
  monumental_gothic_display_serif: { family: "Cinzel", weights: [400, 500, 600, 700] }
  editorial_manuscript_italic_serif: { family: "Cormorant Garamond", weights: [400, 500, 600] }
  archival_index_control_sans: { family: "Inter", weights: [400, 500, 600] }
spacing: "在 max-w-[1280px] 容器内构建大教堂编排节律，保留充沛暗调留白、24px–36px 讲台展卡内边距、利落 1px 铅锡银描边，以及 72px–96px 桌面端纵向节律（390px 移动端 48px）。"
radius: "肃穆建筑几何克制：利落 2px 手稿铭牌与讲台书页、首屏展柜与陈列卡顶部的定制尖顶柳叶拱 SVG 轮廓，以及 9999px 正圆玫瑰窗与火漆印章徽章。"
---

# 哥特暗调衬线珍本出版社官网 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **深邃黑曜绒黑** `#09080A` — 主夜间黑曜画布，奠定博物馆级的戏剧张力与静谧感
- **修院暗石板** `#131116` — 抬升尖拱展卡、摊开的对开本讲台案面、香氛陈列柜与尾注页脚表面
- **骨纸羊皮墨白** `#EAE4D7` — 高对比 Cinzel 展示主标题、手稿正文与主标签（在 #09080A 与 #131116 上达 WCAG AAA）
- **深牛血猩红** `#8C1D2C` — 标志性火漆暗红点缀、朱砂首字下沉、主行动按钮填充（配 #EAE4D7 浅字）与玫瑰窗彩玻璃花瓣
- **朱砂火漆亮红** `#B82D40` — 激活尖拱标签高亮、主按钮悬停描边、火漆印章轮缘与香调强调色
- **铅锡银细线** `#3A363D` — 建筑级 1px 描边、尖拱框架、书脊中缝线与大教堂花窗几何肋线
- **风化石灰岩** `#B8B0A4` — 次级编排段落、装帧规格说明与手稿旁注正文（在 #09080A 与 #131116 上达 WCAG AA+）
- **幽暗铅锡银** `#9E98A4` — 玫瑰窗精细几何丝线、小型大写版次罗马数字与静谧元数据索引

## 字体排版
- **纪念碑式哥特展示衬线体** — Cinzel（OFL），字重 400/500/600/700。请自托管字体文件。
- **手稿编排与斜体衬线体** — Cormorant Garamond（OFL），字重 400/500/600。请自托管字体文件。
- **典藏索引与控制无衬线体** — Inter（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：在 max-w-[1280px] 容器内构建大教堂编排节律，保留充沛暗调留白、24px–36px 讲台展卡内边距、利落 1px 铅锡银描边，以及 72px–96px 桌面端纵向节律（390px 移动端 48px）。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码雕琢的新哥特建筑视觉：嵌于尖顶柳叶拱内的 12 瓣大教堂玫瑰窗定制内联 SVG、对称尖顶柳叶拱区块分隔线、4 幅木刻版画风手稿 SVG、交互式香调占比环 SVG、火漆印章徽标与 3 幅哥特建筑语法图解——零外部照片或付费位图生成。

## 形状与圆角
- 圆角规范：肃穆建筑几何克制：利落 2px 手稿铭牌与讲台书页、首屏展柜与陈列卡顶部的定制尖顶柳叶拱 SVG 轮廓，以及 9999px 正圆玫瑰窗与火漆印章徽章。（规范档位：`none`）

## 动效语言
- 丝滑随指针游移的烛光径向晕影，通过 requestAnimationFrame 线性插值轻抚黑曜表面，在 prefers-reduced-motion 下静谧收敛为居中烛脂微光。
- 首屏大教堂玫瑰窗内部缓慢沉稳的建筑环旋转，并在 3 档照明氛围切换时呈现 320ms 彩窗透光平滑过渡。
- 手稿对开本鉴赏台内 280ms 双页平滑叠化、朱砂旁注轻盈展显，以及收藏对开本时的火漆印章按压触感。
- 开启音频与切换对开本时触发悠远 Web Audio 大教堂管风琴钟鸣和弦；严禁任何依赖 IntersectionObserver 的 opacity: 0 或 clip-path 隐藏陷阱，确保全站首屏即完整可见。

## 品牌语气
庄重、诗意、富于建筑秩序与手工触感——浸润于棉絮手工纸装帧、烟熏没药树脂、锻铁花丝与静谧夜间仪式感之中，严禁出现任何公历年份或带日期的活动排期。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/gothic-editorial-dark-serif-site · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
