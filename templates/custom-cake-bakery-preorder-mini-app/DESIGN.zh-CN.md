---
name: "定制蛋糕烘焙预订小程序"
name_en: "Custom Cake Bakery Preorder Mini-App"
rounded: "full"
colors:
  whipped_alabaster: "#FAF6F0"
  chantilly_white: "#FFFFFF"
  blush_marzipan: "#F2E6DC"
  velvet_berry: "#9E3B4F"
  roasted_espresso: "#2C1D18"
  caramel_ganache: "#78584B"
  pistachio_matcha: "#5C7A52"
  satin_champagne: "#C99D5B"
  biscuit_hairline: "#E6D9CC"
typography:
  patisserie_headings_cake_names_plaque_script: { family: "Fraunces", weights: [500, 600, 700] }
  body_copy_flavor_tags_interactive_controls: { family: "DM Sans", weights: [400, 500, 600] }
  prices_inch_sizes_pickup_windows_order_codes: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "<=640px 移动端采用柔和亲切节奏，左右 16px 内边距、区块纵间距 14px、所有口味与色板圆环及按钮点击热区 >=44px、底部固定 68px 导航栏。>640px 桌面端采用居中双栏烘焙展示台（max-w-1160px，48px 栏间距），在 1440x900 首屏内并置 396px x 812px 无品牌移动视口与 420px 场景控制台。"
radius: "柔润有机烘焙几何：蛋糕工坊预览台与底部抽屉 20px、招牌蛋糕卡与加购瓦片 14px、奶油色板圆环与膳食胶囊 9999px、桌面端无品牌视口外壳 36px。"
---

# 定制蛋糕烘焙预订小程序 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **鲜奶雪花白** `#FAF6F0` — 移动端主暖瓷画布与甜品工坊背景底色
- **香缇纯白** `#FFFFFF` — 抬升态蛋糕预览台、配置卡片与上滑底部抽屉表面
- **杏仁霜粉** `#F2E6DC` — 柔和次级标签底面、糖霜色槽与温暖提示带
- **丝绒树莓红** `#9E3B4F` — 烘焙主强调色，用于主行动按钮、选中描边环与浆果夹心点缀
- **深焙意式棕** `#2C1D18` — 高对比度主展示墨色、巧克力牌字迹与正文排印
- **焦糖甘纳许** `#78584B` — 次级风味赏味笔记、食用人数与细腻注释
- **开心果抹茶** `#5C7A52` — 冷藏柜就绪状态、植物点缀圆点与膳食标签
- **缎面香槟金** `#C99D5B` — 蜡烛微光、手写牌金边与丝带礼盒点缀
- **饼干细边** `#E6D9CC` — 1px 精致卡片描边、菜单分割线与桌面视口细框

## 字体排版
- **烘焙主标题、蛋糕名与牌面手写风** — Fraunces（OFL），字重 500/600/700。请自托管字体文件。
- **正文说明、风味标签与交互控件** — DM Sans（OFL），字重 400/500/600。请自托管字体文件。
- **价格、英寸规格、自提时段与单号** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：<=640px 移动端采用柔和亲切节奏，左右 16px 内边距、区块纵间距 14px、所有口味与色板圆环及按钮点击热区 >=44px、底部固定 68px 导航栏。>640px 桌面端采用居中双栏烘焙展示台（max-w-1160px，48px 栏间距），在 1440x900 首屏内并置 396px x 812px 无品牌移动视口与 420px 场景控制台。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码绘制，零外部图片请求：原创多层交互式 SVG 庆典蛋糕工坊（支持整颗蛋糕与切面夹层双视角，实时联动奶油色泽、裱花花边、弧形手写牌定制字、微光螺旋蜡烛与浆果/开心果点缀）、5 款招牌蛋糕迷你 SVG 绘像、扇贝边烘焙品牌几何徽标 SVG、确定性 SVG 自提核销码矩阵与 Lucide 矢量图标。

## 形状与圆角
- 圆角规范：柔润有机烘焙几何：蛋糕工坊预览台与底部抽屉 20px、招牌蛋糕卡与加购瓦片 14px、奶油色板圆环与膳食胶囊 9999px、桌面端无品牌视口外壳 36px。（规范档位：`full`）

## 动效语言
- 切换尺寸（4"/6"/8"）、蛋糕胚口味、奶油色板或裱花花边时，SVG 庆典蛋糕以 200ms cubic-bezier(0.22, 1, 0.36, 1) 平滑缩放与色彩渐变
- 打开订单结算、礼盒摘要或过敏原弹窗时，触发 240ms 底部抽屉上滑与暖意式棕遮罩
- 螺旋金烛火苗呈现柔和有机微闪、手写牌金边流光轻拂（prefers-reduced-motion 环境下自动静止）
- 在「整颗蛋糕」瓷盘视角与「切面夹层」剖面视角之间以 180ms 利落切换过渡

## 品牌语气
温暖人文感、手作法式甜品美学、诱人克制且触感温润——宛如打发鲜奶油、亚麻礼盒与手工裱花工艺在指尖流转。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/custom-cake-bakery-preorder-mini-app · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
