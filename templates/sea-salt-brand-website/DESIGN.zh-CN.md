---
name: "海盐品牌网站"
name_en: "Sea Salt Brand Website"
colors:
  paper: "#ECEBE5"
  ink: "#263832"
  water: "#6E8588"
  clay: "#77716A"
  salt: "#F9F6ED"
  accent: "[ACCENT]"
typography:
  display_and_wordmark: { family: "Fraunces", weights: [400, 500] }
  body_and_ui: { family: "Manrope", weights: [400, 500, 600] }
spacing: "以 8px 为基准网格。桌面端左右外边距 32px，首屏以下内容区 max-width: 1320px，区块间距 112px；移动端外边距 20px，区块间距 64px。主标题桌面端 72px / 移动端 42px，正文 16–18px，行高舒朗易读。"
radius: "0–3px；方正矩形摄影图、极细分割线，不使用圆角胶囊卡片网格。"
---

# 海盐品牌网站 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **矿物纸白** `#ECEBE5` — 下半页矿物纸质感底色
- **深海青墨** `#263832` — 正文墨色与深色按钮
- **灰蓝潮水** `#6E8588` — 阴天海岸海水主色
- **灰陶盐池** `#77716A` — 退潮后显现的粗粝盐田泥底色
- **盐晶霜白** `#F9F6ED` — 海盐结晶高光色
- **点缀色** `[ACCENT]` — 植物草本风味产品细节色

## 字体排版
- **展示标题与品牌字标** — Fraunces（OFL），字重 400/500。请自托管字体文件。
- **正文与界面控件** — Manrope（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：以 8px 为基准网格。桌面端左右外边距 32px，首屏以下内容区 max-width: 1320px，区块间距 112px；移动端外边距 20px，区块间距 64px。主标题桌面端 72px / 移动端 42px，正文 16–18px，行高舒朗易读。
- 圆角：0–3px；方正矩形摄影图、极细分割线，不使用圆角胶囊卡片网格。

## 动效语言
- 初始 700ms 水面归于平静的缓动与 160ms 导航显现；任何文案绝不因等待动画而处于隐藏状态。
- 水波纹在指针/触控实际落点产生并自然衰减；原生页面滚动持续拉低潮位，逐层显露实例化（instanced）盐晶簇。
- 采盐俯视示意图在三个清晰可读的进度状态间切换。商品按钮交互反馈 140ms。减少动态效果模式下直接呈现静态安定状态。

## 视觉与图像风格
五张统一阴天冷灰海岸影调的实拍风格摄影图。画面呈现无商标原料、木耙与海岸风光，不出现人脸或印字。首屏完全由原创代码构建的 WebGL 水面与池底泥面组成，并在水下实时折射品牌字标。严禁用静图替代交互式 WebGL 首屏，也不得用代码手绘图形替代三张既定商品实拍图。

## 品牌语气
沉静、具体、从容不迫的中文表达。温暖的手作气息，不作夸大宣传。

---
灵感来源：Sea-salt WebGL concept in a designer model test（作者 @Petras Baukys） — https://muz.li/blog/openai-devday-2026-for-designers/
— VibeFather 原创提示词 · https://vibefather.ai/t/sea-salt-brand-website · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
