---
name: "速度线冲击硬切转场特效"
name_en: "Speed Lines Impact Cut Transition FX"
rounded: "none"
colors:
  tactical_carbon_obsidian: "#07080C"
  hyper_volt_chartreuse: "#CEFF1A"
  plasma_crimson: "#FF2449"
  optical_tungsten_white: "#FAFBFF"
  gunmetal_armor_slate: "#151924"
typography:
  impact_cut_hero_headline: { family: "Archivo Black", weights: [400] }
  tactical_subheads_ui: { family: "Chakra Petch", weights: [600, 700] }
  telemetry_timecode: { family: "JetBrains Mono", weights: [500, 700] }
spacing: "全出血 100vw x 100vh 舞台零外边距；战术取景器四角 L 形框线在桌面端内缩 28px、移动端内缩 16px；右下角悬浮控制胶囊距视口边缘 16px。"
radius: "舞台速度徽章与 HUD 条采用 0px–2px 硬朗战术切角；右下角极简控制胶囊为 9999px 全圆角，可折叠抽屉采用 12px 切角容器。"
---

# 速度线冲击硬切转场特效 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **战术碳黑深空** `#07080C` — 全屏工作室主舞台虚空与深邃冲击底色
- **超高压荧光黄绿** `#CEFF1A` — 标志性电光强调色，用于动态速度线、倾斜徽章填充与冲击波环
- **等离子绯红** `#FF2449` — 次级动态色差偏移层、警示斜纹与场景 B 劈砍高光
- **光学钨丝纯白** `#FAFBFF` — 锐利主展示标题与毫秒级光学反相闪白冲击帧
- **枪灰装甲板岩** `#151924` — 低调战术背景几何甲片、斜向警戒带与 HUD 框线点缀

## 字体排版
- **冲击硬切主标题** — Archivo Black（OFL），字重 400。请自托管字体文件。
- **战术副标题与界面** — Chakra Petch（OFL），字重 600/700。请自托管字体文件。
- **遥测数据与时间码** — JetBrains Mono（OFL），字重 500/700。请自托管字体文件。

## 间距与布局
- 间距系统：全出血 100vw x 100vh 舞台零外边距；战术取景器四角 L 形框线在桌面端内缩 28px、移动端内缩 16px；右下角悬浮控制胶囊距视口边缘 16px。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 程序化 HTML5 Canvas 2D 矢量几何绘制，涵盖固定种子渐细径向速度楔线、星爆冲击多边形、斜向警示箭纹带、半调能量环与锐利角落 HUD 括号，零外部图片或视频素材。

## 形状与圆角
- 圆角规范：舞台速度徽章与 HUD 条采用 0px–2px 硬朗战术切角；右下角极简控制胶囊为 9999px 全圆角，可折叠抽屉采用 12px 切角容器。（规范档位：`none`）

## 动效语言
- 确定性 4.0 秒无缝四拍剪辑循环，精准锚定在 t=0.00s 即呈现满载肾上腺素的主视觉冲击巅峰帧。
- 第一拍（0.00s–0.90s）：场景 A「[PRIMARY_HEADLINE]」以 -7deg 动态斜切居中锁定，叠加 RGB 色差重影（[ACCENT_COLOR] + #FF2449）、脉冲同心冲击环，以及 160 条固定种子渐细径向速度线环绕中央清晰焦点椭圆疾驰。
- 第二拍（0.90s–1.45s）：漩涡蓄力加速——径向速度线数量与笔触粗细呈指数级暴涨，镜头视场急速拉近（1.0 -> 1.22x）并伴随确定性高频微后坐力震颤，斜向战术快门刀片向中心合拢。
- 第三拍（1.45s–1.72s）：3 帧光学冲击爆闪切镜（反相钨丝白 #FAFBFF 星爆多边形配锐利黑墨裂纹射线 -> 高压电光 [ACCENT_COLOR] 反相剪影闪帧 -> 绯红/炭黑交叉劈砍硬切）。
- 第四拍（1.72s–4.00s）：场景 B「[SECONDARY_HEADLINE]」以临界阻尼缩放过冲（1.45x -> 1.0x）重磅砸入，双层冲击波环向外扩散，伴随速度线爆冲并在 3.25s–4.00s 通过斜向鞭扫刀片硬切无缝切回 t=0.00s。

## 品牌语气
高电压、剃刀般锐利的战术电竞动态张力与强烈剪辑冲击反差。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/speed-lines-impact-cut-transition-fx · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
