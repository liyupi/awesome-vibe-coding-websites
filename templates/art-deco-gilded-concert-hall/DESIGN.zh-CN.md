---
name: "装饰艺术鎏金音乐厅"
name_en: "Art Deco Gilded Concert Hall"
rounded: "none"
colors:
  obsidian_emerald_velvet: "#0B1211"
  malachite_salon_surface: "#111D1B"
  deep_lacquer_recess: "#070C0B"
  ivory_marble_ink: "#F5EFE2"
  sunburst_champagne_gold: "#D8B25C"
  burnished_brass_highlight: "#F2D89B"
  antique_bronze_rule: "#6E5A31"
  verdigris_pearl_muted: "#A8B7B0"
  crimson_velvet_loge: "#8B2635"
typography:
  monumental_art_deco_display: { family: "Cinzel", weights: [400, 500, 600, 700] }
  geometric_deco_subheads_ui: { family: "Josefin Sans", weights: [300, 400, 500, 600] }
  concert_program_editorial_serif: { family: "Cormorant Garamond", weights: [400, 500, 600, 700] }
  acoustic_telemetry_seat_coordinates: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "在 max-w-[1280px] 大厅容器内遵循庄严对称节奏，保留 20px 移动端 / 44px 桌面端水平留白、80px–112px 幕间纵向区隔（顶部冠以阶梯 SVG 旭日人字纹水平分隔饰条），卡片内部在嵌套双细线框中享有 24px–36px 充裕呼吸边距。"
radius: "纯正装饰艺术建筑几何：画框、卡片与舞台图板通体采用 0px 锐利阶梯金字塔转角与切角八边内嵌线；按钮与楼层标签页仅保留 0px–2px 利落棱边，彻底摒弃臃肿气泡式 SaaS 胶囊圆角。"
---

# 装饰艺术鎏金音乐厅 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **黑曜翡翠绒底** `#0B1211` — 主画布背景与夜幕音乐厅天鹅绒基调
- **孔雀石沙龙面** `#111D1B` — 抬升态演出曲目卡片、声学遥测面板与鎏金预约抽屉表面
- **深漆舞台凹槽** `#070C0B` — 凹陷态观演厅舞台地板、阶梯边框暗槽与导航顶栏底色
- **象牙大理石墨** `#F5EFE2` — 主前景排版文字、宽字距宏伟装饰艺术标题与清晰正文墨色
- **旭日香槟鎏金** `#D8B25C` — 主鎏金强调色，用于阶梯金字塔边框、SVG 旭日扇形雕饰、当前楼层徽章与主按钮
- **抛光黄铜高光** `#F2D89B` — 温润香槟金边缘高光，用于舞台拱门肋线、声波波峰曲线与交互悬停亮边
- **古铜建筑细线** `#6E5A31` — 次级建筑双细线边框、双人字纹分隔线与卡片阶梯内嵌镶边
- **铜绿珍珠辅灰** `#A8B7B0` — 次级乐器编制元数据、声学遥测标签、票房开放时段与编辑注脚
- **绯红丝绒包厢** `#8B2635` — 礼仪级次强调色，专用于皇家包厢标识、首演盛典火漆印章与已选席位徽标

## 字体排版
- **宏伟装饰艺术展示体** — Cinzel（OFL），字重 400/500/600/700。请自托管字体文件。
- **几何装饰艺术副标与界面体** — Josefin Sans（OFL），字重 300/400/500/600。请自托管字体文件。
- **乐季特刊编辑衬线体** — Cormorant Garamond（OFL），字重 400/500/600/700。请自托管字体文件。
- **声学遥测与席位坐标等宽体** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与布局
- 间距系统：在 max-w-[1280px] 大厅容器内遵循庄严对称节奏，保留 20px 移动端 / 44px 桌面端水平留白、80px–112px 幕间纵向区隔（顶部冠以阶梯 SVG 旭日人字纹水平分隔饰条），卡片内部在嵌套双细线框中享有 24px–36px 充裕呼吸边距。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 代码绘制宏伟装饰艺术建筑 SVG 工艺：首屏全景黄金舞台拱门与管风琴主视觉、定制阶梯金字塔转角纹饰、几何扇形与人字纹章节分隔线、交互式俯视兼剖面多层观演厅席位与声波图解，以及每场乐季演出的专属几何装饰艺术徽章——零外部图库、零外部图片 URL。

## 形状与圆角
- 圆角规范：纯正装饰艺术建筑几何：画框、卡片与舞台图板通体采用 0px 锐利阶梯金字塔转角与切角八边内嵌线；按钮与楼层标签页仅保留 0px–2px 利落棱边，彻底摒弃臃肿气泡式 SaaS 胶囊圆角。（规范档位：`none`）

## 动效语言
- 所有区块在首屏加载时即清晰呈现，严禁 opacity:0 或 clip-path 滚动揭示陷阱；楼层切换、声学混响频响曲线变形、席位高亮与曲目详单抽屉均以 240ms–360ms cubic-bezier(0.22, 1, 0.36, 1) 剧场式从容缓动展开。
- 首屏 SVG 舞台拱门旭日扇冠随光标移动微幅呼吸金色光线不透明度并轻移纤细黄铜拱肋（开启 prefers-reduced-motion 时完全静止）。
- 悬停演出曲目卡片或观演楼层时，其阶梯香槟金双边框轻柔泛起抛光黄铜辉光，同时始终维持文字锐利高对比。
- 可选的 Web Audio API 竖琴泛音拨弦与柔和钢片琴微响严格仅在访客主动点击顶栏琴音开关后执行（默认静音）。

## 品牌语气
庄重、典雅、从容而璀璨——宛如一本装帧考究的鎏金音乐厅乐季特刊，字里行间浸透精确的声学与乐理修养。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/art-deco-gilded-concert-hall · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
