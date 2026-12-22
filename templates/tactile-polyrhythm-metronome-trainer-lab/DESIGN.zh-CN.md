---
name: "触感复节奏节拍器训练实验室"
name_en: "Tactile Polyrhythm Metronome Trainer Lab"
colors:
  brushed_silver_aluminum: "#E7E5DF"
  warm_cream_instrument_dial: "#FAF8F2"
  matte_graphite: "#1C1E22"
  signal_orange: "#F95724"
  electric_cobalt: "#2563EB"
  machined_bezel_shadow: "#C8C4BA"
typography:
  instrument_nameplate_giant_bpm_numerals: { family: "Space Grotesk", weights: [500, 600, 700] }
  control_engraving_labels_preset_buttons: { family: "IBM Plex Sans", weights: [400, 500, 600] }
  millisecond_intervals_ratio_notation_bar_counters: { family: "IBM Plex Mono", weights: [400, 500, 600] }
spacing: "居中呈现的桌面实体硬件控制台，在 1440x900 视口内严丝合缝并留有充裕的拉丝铝倒角边距（左侧：同心复节奏表盘 + 线性相位时间轴；右侧：旋转 BPM 编码器 + A/B 双层音色与步进重音模块 + 提速斜坡训练器）；390x844 移动端整齐纵向堆叠各仪器卡片。"
radius: "精密 16px 外围阳极氧化机身、360px 圆形内凹表盘槽、圆形旋转 BPM 编码器，以及 6px 机械巧克力键帽。"
---

# 触感复节奏节拍器训练实验室 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **拉丝银铝机身** `#E7E5DF` — 精密机加工工业桌面主机外壳表面
- **暖奶油仪器表盘** `#FAF8F2` — 内凹几何复节奏时钟盘面与 LCD 读数视窗
- **哑光石墨黑** `#1C1E22` — 实体走带按键、旋钮核心与蚀刻铭文排版
- **信号橙** `#F95724` — 主声部 A 层外圈多边形/节点、启停 LED 灯与重音节拍
- **电光钴蓝** `#2563EB` — 副声部 B 层内圈多边形/节点与对抗节奏 LED 脉冲
- **机加工倒角阴影** `#C8C4BA` — 利落的 1px 内凹面板接缝与刻度线

## 字体排版
- **仪器铭牌与超大号 BPM 数字** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **控件蚀刻标签与预设按键** — IBM Plex Sans（OFL），字重 400/500/600。请自托管字体文件。
- **毫秒间隔、节奏比记号、小节计数器** — IBM Plex Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：居中呈现的桌面实体硬件控制台，在 1440x900 视口内严丝合缝并留有充裕的拉丝铝倒角边距（左侧：同心复节奏表盘 + 线性相位时间轴；右侧：旋转 BPM 编码器 + A/B 双层音色与步进重音模块 + 提速斜坡训练器）；390x844 移动端整齐纵向堆叠各仪器卡片。
- 圆角：精密 16px 外围阳极氧化机身、360px 圆形内凹表盘槽、圆形旋转 BPM 编码器，以及 6px 机械巧克力键帽。

## 动效语言
- 与 AudioContext.currentTime 严密锁相的丝滑 60fps requestAnimationFrame 扫描指针
- 每次击中多边形顶点节拍时触发利落的脉冲光环扩散（在 prefers-reduced-motion 下呈现克制的静态柔光）

## 视觉与图像风格
纯代码绘制的定制几何 SVG 双环钟表复节奏表盘（内接连接 A 层信号橙顶点与 B 层电光钴蓝顶点的多边形、放射状刻度外圈、扫描相位指针），外加机加工质感 CSS/SVG 旋转 BPM 编码器。

## 品牌语气
中世纪德系工业制表美学——拉丝铝合金机身、内凹机械段落感、利落清晰的仪器读数。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/tactile-polyrhythm-metronome-trainer-lab · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
