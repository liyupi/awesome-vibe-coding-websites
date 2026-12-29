---
name: "移动端三级联地址选择器抽屉"
name_en: "Mobile Address Picker Cascader Sheet"
rounded: "full"
colors:
  cool_daylight_stage: "#F5F7FA"
  porcelain_sheet: "#FFFFFF"
  frost_well: "#F1F5F9"
  mist_hairline: "#E2E8F0"
  deep_slate_ink: "#0F172A"
  cool_slate: "#64748B"
  workspace_cobalt: "#2563EB"
  ice_cobalt_tint: "#EFF6FF"
  precision_teal: "#0D9488"
  mint_confirmation_wash: "#F0FDFA"
typography:
  sheet_heading_confirmed_address: { family: "Plus Jakarta Sans", weights: [600, 700] }
  tabs_search_chips_list_rows: { family: "Inter", weights: [400, 500, 600] }
  postal_codes_zone_tags_code_drawer: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "居中展台移动端 16px / 桌面端 24px 外边距；独立抽屉最大宽度 408px（390px 视口 0px 横向溢出），左右内边距 20px，列表行高 46px（>= 44px 触控热区），固定 256px 可滚动列视口。"
radius: "底部抽屉卡片 28px 圆角，搜索框与列表行高亮 14px 圆角，常用地点快捷胶囊与确认胶囊 9999px 全圆角，主确认按钮 16px 圆角。"
---

# 移动端三级联地址选择器抽屉 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **冷调日光展台** `#F5F7FA` — 独立级联地址选择器外围的纯净统一画布底色。
- **瓷白抽屉面** `#FFFFFF` — 底部抽屉主卡片背景与吸底确认操作栏表面。
- **浅霜凹槽面** `#F1F5F9` — 内嵌搜索输入框底色、未选快捷地点胶囊底色与列表行柔和悬浮态。
- **雾灰细描边** `#E2E8F0` — 1px 外框描边、标签栏底部分割线与细腻层次分隔线。
- **深岩曜黑** `#0F172A` — 主标题、地址列表项名称与高对比选中标签文字色。
- **冷岩次灰** `#64748B` — 字母分组索引头、未选中面包屑标签与低调邮编提示色。
- **工作台钴蓝** `#2563EB` — 滑动激活标签下划线、选中态勾选图标、搜索词高亮与主确认按钮色。
- **冰川钴蓝浅底** `#EFF6FF` — 当前选中行背景、已匹配快捷胶囊底色与搜索关键词高亮底色。
- **精工青碧** `#0D9488` — 动态确认胶囊勾选徽章与极速达区域状态圆点色。
- **薄荷确认浅底** `#F0FDFA` — 确认后地址胶囊填充底色与柔和成功提示卡表面。

## 字体排版
- **抽屉主标题与确认地址** — Plus Jakarta Sans（OFL），字重 600/700。请自托管字体文件。
- **标签页、搜索框、快捷胶囊与列表行** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **邮政编码、区域标签与代码抽屉** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与布局
- 间距系统：居中展台移动端 16px / 桌面端 24px 外边距；独立抽屉最大宽度 408px（390px 视口 0px 横向溢出），左右内边距 20px，列表行高 46px（>= 44px 触控热区），固定 256px 可滚动列视口。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码几何 UI 工艺——内联 SVG 动态勾线、定位图钉图标、Lucide 导航图标与细腻磨砂层次；零外部地图瓦片与零外部请求。

## 形状与圆角
- 圆角规范：底部抽屉卡片 28px 圆角，搜索框与列表行高亮 14px 圆角，常用地点快捷胶囊与确认胶囊 9999px 全圆角，主确认按钮 16px 圆角。（规范档位：`full`）

## 动效语言
- 从区域 -> 城市 -> 区县逐级下钻时列表自右向左滑入（x: 32 -> 0，stiffness 420, damping 34），点选上级面包屑返回时反向滑入（x: -32 -> 0）。
- 三级面包屑标签栏配备共享布局钴蓝滑动下划线，随当前激活层级平滑跟随。
- 点选区县时播放 SVG 勾选描边动画，并带动底部确认路径条轻柔弹簧更新。
- 点击确认后平滑过渡至薄荷青碧动态确认胶囊态，支持一键弹性返回修改。
- 全部横向滑切与弹簧动效在 prefers-reduced-motion 下降级为即时利落切换。

## 品牌语气
沉静、条理清晰、精准利落且一目了然——聚焦空间层级感知与单手拇指极速点选体验。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/mobile-address-picker-cascader-sheet · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
