---
name: "剧院演出购票网站"
name_en: "Theater Show Ticketing Website"
colors:
  velvet_red: "#8C1C2C"
  gilt_gold: "#D4A64A"
  deep_plum_black: "#1A0F14"
  program_paper: "#F7EDDB"
  warm_gray: "#CCBFB8"
typography:
  display_and_production_title: { family: "Cormorant Garamond", weights: [500, 600] }
  navigation_inventory_and_form_labels: { family: "DM Sans", weights: [400, 500, 700] }
spacing: "最大宽度 1440px；外侧留白 5vw，节目册跨页间距 72px，子区块间距 24px，控件节奏 8px。小屏设备采用 18px 外边距与 40px 区块间距。文字与控件均满足 WCAG AA 对比度标准。"
radius: "直角海报与平整节目册列表行；购票控件采用 4px 圆角。配精致 1px 鎏金细线，绝不堆砌圆角卡片。"
---

# 剧院演出购票网站 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **丝绒深红** `#8C1C2C` — 招牌饰带、已选座位与丝绒点缀
- **鎏金黄** `#D4A64A` — 搭深色文字的主购票行动按钮、细线分隔与票价细节
- **深梅炭黑** `#1A0F14` — 页面底色、导航栏、观众厅暗底与浅底上的深色文字
- **节目册纸白** `#F7EDDB` — 展示型大字与浅色购票表单表面
- **暖灰** `#CCBFB8` — 深梅炭黑底色上的沉静正文文字

## 字体排版
- **展示标题与剧目主标** — Cormorant Garamond（OFL），字重 500/600。请自托管字体文件。
- **导航栏、库存信息与表单标签** — DM Sans（OFL），字重 400/500/700。请自托管字体文件。

## 间距与圆角
- 间距：最大宽度 1440px；外侧留白 5vw，节目册跨页间距 72px，子区块间距 24px，控件节奏 8px。小屏设备采用 18px 外边距与 40px 区块间距。文字与控件均满足 WCAG AA 对比度标准。
- 圆角：直角海报与平整节目册列表行；购票控件采用 4px 圆角。配精致 1px 鎏金细线，绝不堆砌圆角卡片。

## 动效语言
- 焦点/悬停时采用克制的 180ms 色彩与下划线过渡；聚焦、触控检视或悬停座位时即时呈现座位预览。
- 抽屉展开采用简洁的 180ms 过渡，并遵循 prefers-reduced-motion 偏好设置。首屏所有内容初始即完整可见。

## 视觉与图像风格
将全部三张原创摄影作品作为同一部剧目的剧照组图呈现，不使用人物肖像特写。座位视野预览图为依据所拍舞台独立编写的代码绘制微缩视野草图，并按楼层、排数与座号精确偏移视角。

## 品牌语气
节目册叙事典雅且热情待客；涉及余票库存、无障碍服务与票价信息时则直接明了、严谨准确。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/theater-show-ticketing-website · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
