---
name: "公司招聘页面"
name_en: "Company Careers Page"
colors:
  forest: "#1B4332"
  mint: "#95D5B2"
  minttint: "#E9F5EE"
  sunshine: "#FFD23F"
  white: "#FFFFFF"
  ink: "#12261F"
  muted: "#4F6159"
  line: "#DDE6E1"
typography:
  display_headlines: { family: "Red Hat Display Variable", weights: [600, 800] }
  body_ui: { family: "Manrope Variable", weights: [400, 500, 600] }
  mono_labels_pay_ranges_step_numbers: { family: "IBM Plex Mono", weights: [400, 500] }
spacing: "区块上下内边距桌面端 py-24 / 移动端 py-16；容器 max-w-[1200px] px-6；卡片 p-6 配 16px 圆角；8px 基准节奏。"
radius: "卡片 16px；按钮胶囊形；芯片胶囊形；照片 16px；输入框 10px。"
---

# 公司招聘页面 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **森林绿** `#1B4332` — 森林绿：首屏暗色渐变罩、深色色带、薄荷绿与暖阳黄上的文字、白字主按钮
- **薄荷绿** `#95D5B2` — 薄荷绿：卡片、芯片及配森林绿文字的次级按钮
- **浅薄荷** `#E9F5EE` — 淡薄荷色面板
- **暖阳黄** `#FFD23F` — 暖阳黄：核心行动号召按钮与高亮元素，始终搭配森林绿文字
- **纯白** `#FFFFFF` — 页面底色与卡片背景
- **墨绿黑** `#12261F` — 正文文字
- **柔和灰绿** `#4F6159` — 辅助文字
- **浅灰绿线** `#DDE6E1` — 边框与分隔线

## 字体排版
- **展示字体 / 标题** — Red Hat Display Variable（OFL），字重 600/800。请自托管字体文件。
- **正文 / 界面文字** — Manrope Variable（OFL），字重 400/500/600。请自托管字体文件。
- **等宽字体 / 标签、薪资范围、步骤编号** — IBM Plex Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：区块上下内边距桌面端 py-24 / 移动端 py-16；容器 max-w-[1200px] px-6；卡片 p-6 配 16px 圆角；8px 基准节奏。
- 圆角：卡片 16px；按钮胶囊形；芯片胶囊形；照片 16px；输入框 10px。

## 动效语言
- 滚动显现：区块在 450ms 内淡入并上浮 20px，仅触发一次（Motion whileInView）；内容默认可见。
- 职位筛选：离开行 150ms 淡出，进入行以 40ms 交错在 250ms 内淡入上浮。
- 首屏照片在 1.2 秒内从 scale 1.04 平稳落位至 1.0。
- 遵循 prefers-reduced-motion：关闭入场与缩放动效；筛选结果即时切换。

## 视觉与图像风格
出自同一场拍摄的明亮纪实摄影，呈现一家小型气候科技公司的日常：阳光充沛、绿植环绕的办公室，远景或背影视角下专注工作的同事，摆满热泵零件的工程实验台，以及装有太阳能板的屋顶。整体为绿、薄荷与浅木色调。无正面特写肖像、无可读文字、无商标。

## 品牌语气
温暖而直白，像未来同事在介绍工作：福利具体实在，同事有血有肉，拒绝空洞的招聘口号。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/company-careers-page · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
