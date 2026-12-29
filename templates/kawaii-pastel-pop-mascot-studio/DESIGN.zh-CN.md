---
name: "软萌粉彩波普贴纸手作工坊"
name_en: "Kawaii Pastel Pop Mascot Studio"
rounded: "full"
colors:
  creamy_milk_white: "#FFFDF9"
  soft_peach_cream: "#FFF4EA"
  strawberry_milk_pink: "#FF8FAB"
  buttercup_yellow: "#FFE066"
  mint_soda: "#80ED99"
  blueberry_sky_pastel: "#A2D2FF"
  cozy_espresso_ink: "#432818"
  warm_cocoa_prose: "#6B442E"
typography:
  bouncy_rounded_kawaii_display: { family: "Fredoka", weights: [500, 600, 700] }
  friendly_stationery_body_ui: { family: "Nunito", weights: [500, 600, 700, 800] }
  sticker_sku_stamp_coordinates: { family: "JetBrains Mono", weights: [500, 600] }
spacing: "在 max-w-[1260px] 容器内打造轻快舒展的绘本手作留白，配 24px–32px 圆润卡片内边距、2.5px 浓咖棕描边、4px–5px 偏移糖果阴影，以及 72px–88px 桌面端纵向节律（390px 移动端 44px）。"
radius: "丰盈软萌枕形圆角：24px–28px 圆润贴纸板与商店卡、16px 萌物印章方格，以及 9999px 厚实胶囊按钮与糖果徽章。"
---

# 软萌粉彩波普贴纸手作工坊 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **奶油牛奶白** `#FFFDF9` — 主温润牛奶纸文具画布与模切贴纸外圈白边
- **柔桃奶油底** `#FFF4EA` — 温暖下沉贴纸托盘、文具预览框与治愈页脚底面
- **草莓牛奶粉** `#FF8FAB` — 标志性粉彩波普主按钮填充（配 #432818 浓咖墨字确保 WCAG AA+ 清晰易读）、萌物粉嫩腮红与偏移卡片阴影
- **奶油黄** `#FFE066` — 阳光星星萌物填充、激活工具胶囊、精选套装丝带与欢快偏移徽章阴影
- **薄荷汽水绿** `#80ED99` — 清新薄荷小蛙点缀、PNG 导出确认按钮（配 #432818 浓咖字）与格纹纸底色
- **蓝莓天空蓝** `#A2D2FF` — 轻盈天空云朵点缀、次级贴纸选中标签与趣味文具丝带边框
- **温润浓咖棕** `#432818` — 标志性 2.5px 圆角绘本描边、偏移硬投影、主标题与按钮文字（在 #FFFDF9 与各类粉彩底上达 WCAG AAA）
- **暖可可正文棕** `#6B442E` — 亲切柔和的段落描述、手作套装详情与工坊手记（在 #FFFDF9 与 #FFF4EA 上达 WCAG AA+）

## 字体排版
- **Q 弹圆润可爱展示体** — Fredoka（OFL），字重 500/600/700。请自托管字体文件。
- **亲切文具正文与界面体** — Nunito（OFL），字重 500/600/700/800。请自托管字体文件。
- **贴纸编号与坐标等宽体** — JetBrains Mono（OFL），字重 500/600。请自托管字体文件。

## 间距与布局
- 间距系统：在 max-w-[1260px] 容器内打造轻快舒展的绘本手作留白，配 24px–32px 圆润卡片内边距、2.5px 浓咖棕描边、4px–5px 偏移糖果阴影，以及 72px–88px 桌面端纵向节律（390px 移动端 44px）。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码雕琢的可爱粉彩矢量艺术：8 枚带厚实牛奶白边与浓咖线稿的原创模切 SVG 萌物贴纸、交互式首屏挂卡吸塑贴纸展板、配 4 种 SVG/Canvas 纸纹与真实 2 倍 PNG 导出的拖拽盖章贴纸板设计器、4 套文具包 SVG 小品与 3 幅可爱风语法图解——零外部照片或版权角色素材。

## 形状与圆角
- 圆角规范：丰盈软萌枕形圆角：24px–28px 圆润贴纸板与商店卡、16px 萌物印章方格，以及 9999px 厚实胶囊按钮与糖果徽章。（规范档位：`full`）

## 动效语言
- 悬停或轻点模切 SVG 萌物贴纸时触发俏皮弹簧微摆动（prefers-reduced-motion 下平滑静驻）。
- 每枚浓咖描边胶囊按钮与手作卡片点击时呈现 2px 压下与偏移阴影收拢的清脆按压触感。
- 在贴纸板画布上支持流畅的点击盖章、自由拖拽排布以及实时倾角/尺寸微调。
- 点击萌物、盖章、拖拽落位及完成 PNG 导出时奏响欢快五声音阶 Web Audio 木琴啵啵音；严禁任何依赖 IntersectionObserver 的 opacity: 0 或 clip-path 隐藏陷阱。

## 品牌语气
欢快、软糯、Q 弹且充满手作温情——洋溢甜美文具魅力、精致模切质感与触感趣味，严禁出现任何公历年份或版权角色影射。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/kawaii-pastel-pop-mascot-studio · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
