---
name: "电影摄影师作品集网站"
name_en: "Cinematographer Portfolio Website"
colors:
  black: "#0B0B0C"
  blacksoft: "#151517"
  amber: "#F2A541"
  teal: "#1E5F74"
  teallight: "#5FB3C9"
  warm: "#EDE6D8"
  grey: "#8C8880"
  line: "#26262A"
typography:
  display_titles: { family: "Syne", weights: [700, 800] }
  body_ui: { family: "DM Sans Variable", weights: [400, 500] }
  mono_credits_timecode_captions: { family: "Space Mono", weights: [400] }
spacing: "桌面端区块内边距 py-24 / 移动端 py-16；容器 max-w-[1240px] px-6；遵循 8px 节奏基准。"
radius: "全站锐利直角：画框、卡片与按钮均为 0px。"
---

# 电影摄影师作品集网站 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **影院深黑** `#0B0B0C` — 页面底色与宽银幕上下黑边
- **柔和暗黑** `#151517` — 面板与卡片底色
- **钨丝琥珀** `#F2A541` — 钨丝灯暖色强调：演职栏、主按钮、布光图主光
- **青蓝暗调** `#1E5F74` — 青蓝阴影：底板、光束与超大展示标题专用
- **亮青蓝** `#5FB3C9` — 黑底上的小号青蓝文字与标签（满足 WCAG AA 对比度）
- **暖米白** `#EDE6D8` — 正文与标题文字
- **影院灰** `#8C8880` — 弱化辅助文字
- **暗细线** `#26262A` — 1px 细分割线

## 字体排版
- **展示字体 / 标题** — Syne（OFL），字重 700/800。请自托管字体文件。
- **正文 / 界面** — DM Sans Variable（OFL），字重 400/500。请自托管字体文件。
- **等宽字体 / 演职信息、时间码、图注** — Space Mono（OFL），字重 400。请自托管字体文件。

## 间距与圆角
- 间距：桌面端区块内边距 py-24 / 移动端 py-16；容器 max-w-[1240px] px-6；遵循 8px 节奏基准。
- 圆角：全站锐利直角：画框、卡片与按钮均为 0px。

## 动效语言
- 首屏每张剧照停留 6 秒并伴随缓慢推镜（scale 1→1.06，ease-out），以 900ms 交叉叠化切入下一张；演职标注在剧照切入后延迟 400ms 淡入。
- 作品演职表：悬停某一行时，该片剧照以跟随鼠标指针的悬浮画框浮现，同时该行片名向右平滑移动 8px。
- 滚动显现：区块通过 Motion whileInView 仅触发一次上浮 16px 淡入（450ms）；内容默认可见。
- 布光拆解图：开启某盏灯时对应光束淡入；当前选中灯具脉冲闪烁一次。
- prefers-reduced-motion：首屏静止停留在第一张剧照，关闭推镜与自动轮播；演职表悬浮框不跟随指针；关闭滚动显现动画。

## 视觉与图像风格
虚构影视作品的统一调色剧照：钨丝琥珀实景灯、冷青暗部、深邃黑位、浅景深与细腻胶片颗粒，专按宽银幕构图。人物仅以背影或剪影出现。另含一张从机位旁拍摄摄影师背影的工作纪实照。图片内部绝不出现片名卡、商标或可读文字。

## 品牌语气
克制、笃定、言简意赅。只讲演职信息、画幅格式与创作缘由，绝不堆砌电影学院式的浮华形容词。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/cinematographer-portfolio-website · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
