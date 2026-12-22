---
name: "插画师作品集网站"
name_en: "Illustrator Portfolio Website"
colors:
  paper: "#FBF6EC"
  paperdeep: "#F1E6CC"
  ink: "#22223B"
  tomato: "#E4572E"
  teal: "#2A9D8F"
  mustard: "#E9B44C"
typography:
  display_headlines_and_wordmark: { family: "Shantell Sans Variable", weights: [400, 700] }
  body_ui: { family: "Work Sans Variable", weights: [400, 500, 600] }
spacing: "区块内边距桌面端 py-24 / 移动端 py-16；容器 max-w-[1200px] px-6；卡片 p-5；垂直节奏保持 8px 倍数。"
radius: "画作相框 rounded-[18px]；标签与按钮 rounded-full；版画卡纸垫圈为直角并带 10px 纸张留白边。"
---

# 插画师作品集网站 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **暖画纸 paper** `#FBF6EC` — 页面底色，以及番茄红与青碧绿背景上的文字色
- **深画纸 paperDeep** `#F1E6CC` — 卡片、画作铭牌、表单面板底色
- **深墨蓝 ink** `#22223B` — 正文文字、手绘线条、主按钮
- **番茄红 tomato** `#E4572E` — 第一强调色：首屏错位色块、荧光笔涂抹痕、约稿按钮与满宽号召色带
- **青碧绿 teal** `#2A9D8F` — 第二强调色：手绘下划线、标签、创作流程色带、错位画框
- **芥末黄 mustard** `#E9B44C` — 仅作小面积点缀：星标、分隔圆点、选中尺寸胶囊

## 字体排版
- **展示 / 标题与字标** — Shantell Sans Variable（OFL），字重 400/700。请自托管字体文件。
- **正文 / 界面** — Work Sans Variable（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：区块内边距桌面端 py-24 / 移动端 py-16；容器 max-w-[1200px] px-6；卡片 p-5；垂直节奏保持 8px 倍数。
- 圆角：画作相框 rounded-[18px]；标签与按钮 rounded-full；版画卡纸垫圈为直角并带 10px 纸张留白边。

## 动效语言
- 滚动显隐：区块在 450ms 内向上淡入 20px，仅触发一次（Motion whileInView）。内容默认可见，显隐动效仅作锦上添花。
- 画作悬停：画框上浮 6px，其背衬错位色块同步滑动 4px（200ms ease-out）。
- 画廊筛选切换：离开的画片 150ms 淡出，进入的画片以 40ms 错峰在 250ms 内上浮淡入。
- 灯箱弹窗：遮罩层 200ms 淡入，面板从 0.97 缩放展开；切换创作阶段时 250ms 交叉淡变。
- 购物车抽屉从右侧 250ms 滑入；数量增减与小计金额即时更新。
- prefers-reduced-motion：取消滚动显隐、上浮与滑动；灯箱与购物车立即呈现。

## 视觉与图像风格
带有可见笔触肌理与松弛黑墨线稿的水粉墨线插画，在暖米色画纸上运用番茄红、青碧绿、芥末黄、赭石与深墨蓝色调；五幅成品画作宛如出自同一位画师之手。另配一张从背后拍摄的工作室抓拍照。缩略草图、铅笔线稿与色稿均由成品画作通过代码（SVG 滤镜）实时衍生；装饰性剪纸图形与步骤图标均为代码手绘。不使用图库照片、剪贴画，且图片中不含可读文字。

## 品牌语气
温暖、质朴又带点俏皮，就像写在草图背面的一则随笔：短句利落，多聊颜料与纸张的真实细节，杜绝故弄玄虚的艺术腔。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/illustrator-portfolio-website · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
