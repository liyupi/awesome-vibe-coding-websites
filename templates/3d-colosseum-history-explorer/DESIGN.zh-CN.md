---
name: "3D 罗马斗兽场历史探索器"
name_en: "3D Colosseum History Explorer"
colors:
  parchment: "#EEEAE0"
  stone: "#C7B79B"
  deep_stone: "#8F8068"
  ink: "#303B38"
  accent: "[ACCENT]"
  rule: "#CFC9BA"
typography:
  exhibit_titles: { family: "Newsreader", weights: [400, 500] }
  body_and_interface: { family: "DM Sans", weights: [400, 500, 600] }
spacing: "8px 基准网格；桌面端外边距 24px，移动端 20px；面板间距 24px。三维舞台占据最大空间。顶栏高 72px；右侧解说导览栏宽 300px。正文 15–17px，行高 1.5，避免过小的图例文字。"
radius: "控件圆角 2–4px；三维舞台采用利落直角边缘搭配精细边框；解说栏为侧边阅读轨样式，而非胶囊卡片堆砌。"
---

# 3D 罗马斗兽场历史探索器 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **羊皮纸浅米** `#EEEAE0` — 三维画布与页面底色
- **石灰岩浅石** `#C7B79B` — 建筑主体石灰岩模型色
- **深岩风化棕** `#8F8068` — 砖石缝隙与风化砌体色调
- **墨岩深灰** `#303B38` — 清晰易读的正文墨色
- **强调金棕** `[ACCENT]` — 激活态功能与建筑剖切截面高亮
- **制图细线** `#CFC9BA` — 技术图纸分隔细线

## 字体排版
- **展项主标题** — Newsreader（OFL），字重 400/500。请自托管字体文件。
- **正文与界面控件** — DM Sans（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：8px 基准网格；桌面端外边距 24px，移动端 20px；面板间距 24px。三维舞台占据最大空间。顶栏高 72px；右侧解说导览栏宽 300px。正文 15–17px，行高 1.5，避免过小的图例文字。
- 圆角：控件圆角 2–4px；三维舞台采用利落直角边缘搭配精细边框；解说栏为侧边阅读轨样式，而非胶囊卡片堆砌。

## 动效语言
- 拖拽旋转与双指缩放紧随用户输入，配合柔和阻尼控制；页面加载时不自动旋转。
- 建筑状态切换在 350–600ms 内平滑插值过渡结构与材质；拖动滑杆时连续实时响应。
- 热点与导览镜头移动持续 900ms，平滑且可随时打断。开启减少动态效果模式时改为即时切换视图，并由用户手动步进导览站点。

## 视觉与图像风格
全部视觉均由原创代码生成：分层椭圆砌体、真实通透的开放拱廊、阶梯看台、竞技场木板、地下通道网格、遮阳篷布与桅杆，以及程序化石灰岩肌理。零实拍照片、零下载模型。通透暖日光、柔和阴影与扎实的建筑几何必须在首屏构成高水准视觉锚点。

## 品牌语气
严谨、富有好奇心、通俗易懂；清晰区分客观观察与建筑推演，并对推算尺寸标注「约数」。

---
灵感来源：Code-built amphitheater in a reasoning-effort study（作者 @Paras Tiwari） — https://spectrumailab.com/blog/gpt-6-1-sol-reasoning-effort-test-2026
— VibeFather 原创提示词 · https://vibefather.ai/t/3d-colosseum-history-explorer · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
