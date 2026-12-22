---
name: "网页设计工作室网站"
name_en: "Web Design Studio Website"
colors:
  paper: "#FFFFFF"
  black: "#121212"
  grey: "#55565C"
  line: "#E6E6EA"
  blue: "#2F5BFF"
  bluetint: "#EEF2FF"
  lime: "#C6FF3D"
typography:
  display_headlines: { family: "Bricolage Grotesque Variable", weights: [600, 800] }
  body_ui: { family: "Instrument Sans Variable", weights: [400, 500] }
  mono_prices_weeks_labels_urls: { family: "Geist Mono Variable", weights: [400, 500] }
spacing: "桌面端区块内边距 py-24 / 移动端 py-16；容器 max-w-[1200px] px-6；卡片内边距 p-6 至 p-8；遵循 8px 节奏基准。"
radius: "卡片与浏览器窗口 14px；按钮全胶囊形；输入框 10px；标签全胶囊形。"
---

# 网页设计工作室网站 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **纸张白** `#FFFFFF` — 全站页面底色
- **近黑** `#121212` — 主文字、深色通栏背景、主要按钮
- **中性灰** `#55565C` — 辅助说明文字
- **细线灰** `#E6E6EA` — 细分割线与卡片边框
- **电光蓝** `#2F5BFF` — 核心行动号召、链接、激活态与报价计算器面板
- **淡蓝底** `#EEF2FF` — 柔和浅蓝面板与标签
- **荧光青柠** `#C6FF3D` — 仅作小面积高亮：荧光笔下划线、成果徽章、激活滑块手柄；始终搭配近黑文字

## 字体排版
- **展示字体 / 标题** — Bricolage Grotesque Variable（OFL），字重 600/800。请自托管字体文件。
- **正文 / 界面** — Instrument Sans Variable（OFL），字重 400/500。请自托管字体文件。
- **等宽字体 / 价格、工期、标签、网址** — Geist Mono Variable（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：桌面端区块内边距 py-24 / 移动端 py-16；容器 max-w-[1200px] px-6；卡片内边距 p-6 至 p-8；遵循 8px 节奏基准。
- 圆角：卡片与浏览器窗口 14px；按钮全胶囊形；输入框 10px；标签全胶囊形。

## 动效语言
- 首屏区块高 220vh 并设内部 sticky 视口；随页面滚动，四扇浏览器窗口从整齐叠放扇形展开至 −9°、−3°、3° 与 9° 并向水平方向铺开，下方图注随之轮番标出各个项目名称。
- 改造前后对比滑块：覆盖在两层代码绘制网站预览上的可拖拽手柄，由 range 输入控件驱动；分割线实时跟随指针移动。
- 滚动显现：区块通过 Motion whileInView 仅触发一次上浮 20px 淡入（400ms）；内容默认可见。
- 报价计算器：每当任意输入参数变化，价格区间与预计周数在 300ms 内平滑计数跳动。
- prefers-reduced-motion：首屏窗口直接静止停留在展开状态，取消滚动联动动画；对比滑块仍可拖拽，报价数字即时切换，关闭滚动显现。

## 视觉与图像风格
不使用任何实拍照片与真实截图。网站作品均以代码绘制的浏览器窗口呈现，每个项目拥有独立配色与 CSS 色块版式。扁平纸张白、近黑、电光蓝配小面积荧光青柠高亮；1px 细线与柔和 14px 圆角；除微弱卡片阴影外不使用渐变或厚重阴影。

## 品牌语气
直白、坦诚、友善，像一位靠谱的实干型承建方：只谈价格、工期和交付明细，拒绝空洞的广告公司黑话。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/web-design-studio-website · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
