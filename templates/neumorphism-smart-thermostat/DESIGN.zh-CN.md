---
name: "新拟态智能恒温器旋钮"
name_en: "Neumorphism Smart Thermostat"
rounded: "full"
colors:
  matte_porcelain_aluminum: "#E8ECF2"
  porcelain_highlight_light: "#FFFFFF"
  cool_architectural_shadow: "#C5CDD9"
  recessed_groove_tint: "#DFE5EE"
  machined_graphite_ink: "#1E293B"
  cool_pewter_secondary: "#526075"
  glacier_cyan_cold: "#06B6D4"
  botanical_emerald_comfort: "#10B981"
  warm_solar_amber: "#F59E0B"
  porcelain_rim_stroke: "#D2DAE6"
typography:
  room_title_climate_mode_labels_large_temperature_readout: { family: "Plus Jakarta Sans", weights: [500, 600, 700] }
  status_captions_humidity_label_controls_popover_ui: { family: "Inter", weights: [400, 500, 600] }
  tabular_temperature_digits_humidity_zone_tag_tsx_code: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "全屏 100dvh 居中弹性画廊舞台，将一枚雕塑感新拟态智能恒温器正中置于充裕 #E8ECF2 哑光瓷铝留白中。桌面端机壳宽 clamp(360px, 32vw, 412px)，内边距 28px，中央 256px 软 UI 旋转表盘配左右微调圆钮，底部 4 枚模式胶囊高 >=44px；390x844 手机端宽 calc(100vw - 24px)、232px 旋钮且 0px 水平溢出；右下角控制胶囊固定于 16px 边距（bottom-4 right-4）。"
radius: "36px 浮雕瓷铝外机壳配双光源立体景深；9999px 全圆角旋钮凹槽、中央陶瓷圆盘、可拖拽拇指滑块、加减按键与右下角控制胶囊；16px 浮雕/内凹模式胶囊。"
---

# 新拟态智能恒温器旋钮 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **哑光瓷铝底面** `#E8ECF2` — 默认 100dvh 均匀纯色舞台画布与软 UI 机壳基准材质
- **瓷白柔光高光** `#FFFFFF` — 左上角软 UI 浮雕高光与精致内斜角捕光边线
- **冷灰建筑阴影** `#C5CDD9` — 右下角软 UI 环境落影与内凹轨道槽景深
- **凹槽浅冷灰** `#DFE5EE` — 旋钮内轨底面与按压激活模式胶囊微深色面
- **精加工石墨墨** `#1E293B` — 主温度大号数字、房间标题与激活模式文字（对比度 >11.5:1）
- **冷锡灰次级色** `#526075` — 湿度标签、未激活模式文案、表盘刻度与室内实测温度（对比度 >5.2:1）
- **冰川青制冷光** `#06B6D4` — 16°C–18.5°C 低温区间的环境径向色环与 LED 指示光
- **植物翡翠舒适光** `#10B981` — 20°C–22.5°C 平衡舒适区间的环境径向色环与 LED 指示光
- **暖阳琥珀强热光** `#F59E0B` — 25°C–28°C 强效制热区间的环境径向色环与 LED 指示光
- **瓷铝轮廓细线** `#D2DAE6` — 1px 精密结构边线，确保在哑光瓷铝表面保持清晰利落边界

## 字体排版
- **房间标题、气候模式标签与大号目标温度读数** — Plus Jakarta Sans（OFL），字重 500/600/700。请自托管字体文件。
- **状态说明、湿度标签与 Controls 弹层界面** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **等宽温度数字、湿度百分比、分区徽标与 TSX 代码** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：全屏 100dvh 居中弹性画廊舞台，将一枚雕塑感新拟态智能恒温器正中置于充裕 #E8ECF2 哑光瓷铝留白中。桌面端机壳宽 clamp(360px, 32vw, 412px)，内边距 28px，中央 256px 软 UI 旋转表盘配左右微调圆钮，底部 4 枚模式胶囊高 >=44px；390x844 手机端宽 calc(100vw - 24px)、232px 旋钮且 0px 水平溢出；右下角控制胶囊固定于 16px 边距（bottom-4 right-4）。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码新拟态 CSS 阴影体系、精密内联 SVG 径向刻度与温感发光圆弧及 Lucide 矢量图标——零外部图片、音频文件或 CDN 请求。

## 形状与圆角
- 圆角规范：36px 浮雕瓷铝外机壳配双光源立体景深；9999px 全圆角旋钮凹槽、中央陶瓷圆盘、可拖拽拇指滑块、加减按键与右下角控制胶囊；16px 浮雕/内凹模式胶囊。（规范档位：`full`）

## 动效语言
- 指针旋控拖拽：沿 270 度圆弧 1:1 60fps 顺滑极角追踪，伴随连续 RGB 温感色环插值（冰川青 -> 翡翠绿 -> 暖阳琥珀）与每 0.5°C 机械棘轮微响。
- 模式预设顺滑切换：点击 Eco、Comfort、Cool 或 Boost 时，胶囊在 200ms 内沉入软 UI 内凹槽，同时平滑驱动表盘弧线与温感色环抵达预设温度。
- 实体按压回馈：按下加减按键或模式胶囊时阴影柔和由浮雕切为内凹。
- 减弱动态兼容：遵循 prefers-reduced-motion: reduce，模式预设直接准确切至目标温度与对应色环，不播放弧线滑行过渡。

## 品牌语气
哑光瓷铝软 UI 雕塑感、建筑级极简克制、连续温感发光色环与精密机械旋钮触感。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/neumorphism-smart-thermostat · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
