---
name: "文案作品集网站"
name_en: "Copywriter Portfolio Website"
colors:
  cream: "#FFF8EC"
  edge: "#EFE6D0"
  ink: "#161616"
  muted: "#5C5A52"
  marker: "#B8F35C"
typography:
  display_headlines_and_pull_quotes: { family: "Fraunces Variable", weights: [600, 900] }
  body_ui: { family: "Hanken Grotesk Variable", weights: [400, 500, 600] }
  mono_briefs_labels_numbers: { family: "IBM Plex Mono", weights: [400, 500] }
spacing: "区块内边距桌面端 py-24 / 移动端 py-16；容器 max-w-[1160px] px-6；卡片内边距 p-6 至 p-8；8px 节奏网格。"
radius: "卡片 6px；按钮全圆角胶囊（rounded-full）；筛选芯片胶囊形；文案样稿卡 10px。"
---

# 文案作品集网站 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **奶油白** `#FFF8EC` — 页面主底色
- **纸边米** `#EFE6D0` — 修改前面板、分割线、卡片边框
- **墨黑** `#161616` — 文本、按钮、深色区块底色
- **柔灰** `#5C5A52` — 奶油白与纸边米底色上的次级文本
- **荧光笔绿** `#B8F35C` — 唯一强调色：关键词背后的荧光划痕、成效标签、深色底上的链接；始终垫在 ink 文本之后

## 字体排版
- **展示标题与引文** — Fraunces Variable（OFL），字重 600/900。请自托管字体文件。
- **正文与界面** — Hanken Grotesk Variable（OFL），字重 400/500/600。请自托管字体文件。
- **等宽字体 / 简报、标签、数字** — IBM Plex Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：区块内边距桌面端 py-24 / 移动端 py-16；容器 max-w-[1160px] px-6；卡片内边距 p-6 至 p-8；8px 节奏网格。
- 圆角：卡片 6px；按钮全圆角胶囊（rounded-full）；筛选芯片胶囊形；文案样稿卡 10px。

## 动效语言
- 滚动显现：各区块在 450ms 内上浮 20px 淡入，仅触发一次（Motion whileInView）；内容默认可见。
- 首屏：主标题出现后延迟 600ms，荧光划痕自左向右生长；右侧文案样稿卡的「修改后」句以每字符 60ms 逐字键入一次，随后成效标签弹出。
- 案例筛选：离场卡片 150ms 淡出，入场卡片 250ms 上浮淡入并错峰 40ms。
- 语调实验室：切换品牌人格时，改写句 200ms 交叉淡入淡出，同时激活胶囊的下划线平滑滑动。
- 遵循 prefers-reduced-motion：取消显现、打字与划痕生长动画，所有元素立即呈现最终状态。

## 视觉与图像风格
无照片、无插画。整页完全依靠字体排版、代码绘制的文案样稿卡、巨幅引号与荧光笔划痕撑起视觉。仅采用平涂奶油白、墨黑与荧光绿；除 1px 细边线外，无渐变、投影或材质纹理。

## 品牌语气
朴实、精准、略带冷幽默。善用短句，绝不用空洞的营销形容词来吹嘘营销。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/copywriter-portfolio-website · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
