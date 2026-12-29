---
name: "鲜花花束同城速递小程序"
name_en: "Fresh Flower Bouquet Express Mini-App"
rounded: "full"
colors:
  alabaster_linen: "#FAF6F0"
  warm_parchment: "#F3ECE2"
  chalk_porcelain: "#FFFDF9"
  petal_terracotta: "#B84A39"
  eucalyptus_sage: "#3F624D"
  antique_wax_gold: "#A67C3B"
  espresso_ink: "#221B17"
  warm_umber: "#5E534A"
  linen_hairline: "#DFD5C7"
typography:
  editorial_display_serif_handwritten_card_preview: { family: "Cormorant Garamond", weights: [500, 600, 700] }
  sculptural_ui_interactive_controls: { family: "Plus Jakarta Sans", weights: [400, 500, 600] }
  stem_counts_express_windows_prices: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "<=640px 移动端采用舒缓画册纸感节奏，左右 16px 屏边距、区块纵间距 14px、点击热区 >=44px、底部固定 68px 亚麻纸感导航栏。>640px 桌面端采用居中双栏晨光雪花石膏展示台（max-w-1160px，48px 栏间距），平衡呈现 396px x 812px 移动视口框与 420px 场景演示面板。"
radius: "柔和雕塑几何体系：拱形花束展台与底部抽屉 22px、手写信纸与花材卡片 16px、配方胶囊与色卡圆点 9999px、桌面端无品牌视口框 36px。"
---

# 鲜花花束同城速递小程序 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **雪花石膏亚麻** `#FAF6F0` — 移动端温润纸感主画布与晨光画册桌面背景色
- **暖调羊皮纸** `#F3ECE2` — 雕塑感抬升卡片、拱形花束展示龛与桌面场景展示台底色
- **粉白骨瓷** `#FFFDF9` — 细腻内嵌贺卡纸面、极速结账抽屉与花材计数行表面
- **花瓣陶土红** `#B84A39` — 标志性雕塑主强调色，用于主花玫瑰、火漆印章、激活总价与主行动按钮
- **尤加利鼠尾草绿** `#3F624D` — 植物辅助强调色，用于叶材、冷链速递胶囊与新鲜度校验标识
- **古铜火漆金** `#A67C3B` — 精致编排黄铜点缀色，用于招牌徽标、衬线分隔细线与丝带描边
- **浓缩咖啡墨** `#221B17` — 深邃高对比度衬线主标题、花材名称与主要价格文字
- **暖棕赭灰** `#5E534A` — 次级花香笔记、植物元数据与配送副标文字
- **亚麻细框线** `#DFD5C7` — 1px 温润纸感卡片边框、信纸分隔线与建筑感框体接缝

## 字体排版
- **画册衬线主标与手写贺卡预览** — Cormorant Garamond（OFL），字重 500/600/700。请自托管字体文件。
- **雕塑感界面与交互控件** — Plus Jakarta Sans（OFL），字重 400/500/600。请自托管字体文件。
- **花枝计数、极速时段与价格** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与布局
- 间距系统：<=640px 移动端采用舒缓画册纸感节奏，左右 16px 屏边距、区块纵间距 14px、点击热区 >=44px、底部固定 68px 亚麻纸感导航栏。>640px 桌面端采用居中双栏晨光雪花石膏展示台（max-w-1160px，48px 栏间距），平衡呈现 396px x 812px 移动视口框与 420px 场景演示面板。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码绘制，零外部图片请求：实时多层纯 SVG 自定义花束可视化器（含多层庭院玫瑰、重瓣丝绒芍药、螺旋琥珀毛茛、弧形银叶尤加利、田野洋甘菊簇、折纸包装锥与缎面蝴蝶结）、立体浮雕 SVG 火漆印章徽章、温润纸感极简 SVG 专送路线图、柔和 HTML5 Canvas 晨光斑驳背景以及 Lucide 矢量图标。

## 形状与圆角
- 圆角规范：柔和雕塑几何体系：拱形花束展台与底部抽屉 22px、手写信纸与花材卡片 16px、配方胶囊与色卡圆点 9999px、桌面端无品牌视口框 36px。（规范档位：`full`）

## 动效语言
- 增减花枝时，实时 SVG 花束内的花朵呈现 200ms cubic-bezier(0.22, 1, 0.36, 1) 轻盈植物弹性缩放
- 打开极速结账与添加收花人抽屉时触发 240ms 阻尼上滑与暖棕半透明遮罩
- 切换包装纸或丝带色卡时，纸锥折面色泽与丝带蝴蝶结顺滑渐变切换
- 拱形花束展示龛内置 60fps HTML5 Canvas 晨光微尘与树影斑驳动效，在 prefers-reduced-motion 下安静暂停

## 品牌语气
雕塑感、纸张触感温润、沐浴晨光、富有诗意且低调奢华——宛如一间亚麻精装植物版画花房化身为掌心礼赠仪式。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/fresh-flower-bouquet-express-mini-app · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
