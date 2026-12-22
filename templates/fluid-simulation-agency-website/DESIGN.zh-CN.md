---
name: "流体模拟机构网站"
name_en: "Fluid Simulation Agency Website"
colors:
  obsidian_void: "#050505"
  carbon_surface: "#101015"
  acid_green: "#B6FF3B"
  hot_pink: "#FF3EA5"
  electric_ultramarine: "#3B5BFF"
  chalk_white: "#F5F5F7"
typography:
  display_wordmark_section_headlines: { family: "Syne", weights: [700, 800] }
  body_copy_navigation: { family: "Space Grotesk", weights: [400, 500, 600] }
  shader_telemetry_indices: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "全视口交互式首屏（min-h-screen），配备 64px 透明渐变为黑曜石的吸顶顶栏、1280px 最大宽度的杂志感容器，以及充裕的 96px 区块呼吸留白。"
radius: "案例卡片与咨询面板采用 14px 圆角；流体设置胶囊与专业标签采用全胶囊圆角。"
---

# 流体模拟机构网站 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **黑曜虚空** `#050505` — 全出血主画布与页面底色
- **碳黑表面** `#101015` — 精选作品卡片、流程步骤、设置浮层与联系表单背景
- **酸性荧光绿** `#B6FF3B` — 主电光流体染料、激活态徽章与主行动按钮高亮
- **炽热霓虹粉** `#FF3EA5` — 次电光流体染料、悬停态与奖项高亮
- **电光群青蓝** `#3B5BFF` — 第三流体漩涡染料、辅助指示器与深邃渐变
- **粉笔白** `#F5F5F7` — 主展示型文字与高对比度正文

## 字体排版
- **展示字标与区块大标题** — Syne（OFL），字重 700/800。请自托管字体文件。
- **正文文案与导航栏** — Space Grotesk（OFL），字重 400/500/600。请自托管字体文件。
- **着色器遥测数据与编号索引** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：全视口交互式首屏（min-h-screen），配备 64px 透明渐变为黑曜石的吸顶顶栏、1280px 最大宽度的杂志感容器，以及充裕的 96px 区块呼吸留白。
- 圆角：案例卡片与咨询面板采用 14px 圆角；流体设置胶囊与专业标签采用全胶囊圆角。

## 动效语言
- 鼠标/触控移动持续搅动实时 WebGL 流体速度场与染料平流，点击或轻触触发多色染料爆发飞溅。
- 巨幅工作室字标以锐利 SVG 镂空蒙版叠加于发光 WebGL 流体层之上，让实时电光墨彩直接在字形内部翻涌荡漾。
- 随滚动联动的染料调色盘过渡：首屏（酸绿 + 霓虹粉 + 群青）、精选作品（霓虹粉 + 群青）、服务能力（酸绿 + 青色）、流程时间轴（群青 + 紫罗兰）、荣誉奖项/联系（酸绿 + 暖金）。
- 当首屏画布滚出视口时自动离屏暂停（可保留一条可开关或仅在可见时运行的克制固定环境流体光带），并提供减弱动态效果与低功耗 CSS 渐变降级方案。

## 视觉与图像风格
首屏采用实时自定义 WebGL 流体模拟画布，精选作品案例配以 4 款原创代码绘制的动态生成式预览（参数化波浪网格、动态排版矩阵、折射声学棱镜、空间轨道交通拓扑）。

## 品牌语气
自信、灵动、具触感与艺术指导气息——将利落的工程精密感与大胆的字体张力融为一体。

---
灵感来源：WebGL Fluid Simulation Studio Hero（作者 @PavelDoGreat） — https://paveldogreat.github.io/WebGL-Fluid-Simulation/
— VibeFather 原创提示词 · https://vibefather.ai/t/fluid-simulation-agency-website · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
