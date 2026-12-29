---
name: "磁带未来主义卡座播放器"
name_en: "Cassette Tape Audio Deck Widget"
rounded: "full"
colors:
  matte_anodized_slate: "#15181C"
  brushed_hardware_chassis: "#21262D"
  smoked_glass_well: "#0D1014"
  crt_phosphor_cavity: "#0C0A06"
  amber_crt_phosphor: "#FFB000"
  safety_vermilion_peak: "#EA580C"
  anodized_olive_accent: "#5C6B50"
  cassette_cream_label: "#E9E3D3"
  bevel_chassis_silkscreen: "#E5E7EB"
  steel_hardware_muted: "#8B949E"
typography:
  hardware_brand_stamp_cassette_label_title_transport_key_legends: { family: "Space Grotesk", weights: [500, 600, 700] }
  controls_popover_tape_program_labels_code_drawer_headings: { family: "IBM Plex Sans", weights: [400, 500, 600] }
  amber_crt_tape_counter_01_24_04_00_db_vu_markings_model_specs_tsx_code: { family: "JetBrains Mono", weights: [400, 500, 600, 700] }
spacing: "全屏 100dvh 居中弹性画廊舞台，将宽 clamp(540px, 48vw, 640px) 的 70 年代末磁带卡座正中置于 #15181C 哑光石板灰留白中，含 22px 面板边距、烟熏玻璃磁带窗、琥珀 CRT 双 VU 视窗与 5 枚等宽斜面走带键；390x844 手机端宽 calc(100vw - 24px) 且 0px 水平溢出；右下角控制胶囊固定于 16px 边距（bottom-4 right-4）。"
radius: "14px 工业倒角阳极氧化铝机壳配四角内六角螺钉；8px 凹嵌烟熏玻璃磁带窗与 CRT 视窗；5px 斜面机械走带键；9999px 右下角控制胶囊。"
---

# 磁带未来主义卡座播放器 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **哑光阳极石板灰** `#15181C` — 100dvh 均匀纯色磁带未来主义画廊舞台画布
- **拉丝金属机身** `#21262D` — 阳极氧化铝卡座前面板机壳表面
- **烟熏玻璃带舱** `#0D1014` — 凹嵌磁带窗内腔与机械键槽底色
- **CRT 荧光黑腔** `#0C0A06` — 下沉式暗黑琥珀 CRT 计数器与双 VU 表视窗底色
- **琥珀 CRT 荧光** `#FFB000` — 主发光时间计数器（01:24 / 04:00）、VU 电平段与 PLAY 指示灯（对比度 >9.8:1）
- **安全朱红峰值** `#EA580C` — VU 表 +3dB 过载峰值段、磁带装饰条纹与 EJECT 标识
- **阳极氧化橄榄灰** `#5C6B50` — 70 年代航天工业风磁带贴标条纹与机身饰条
- **磁带米白纸标** `#E9E3D3` — 贴附于磁带外壳的典藏米白印刷纸标
- **机身丝印亮灰** `#E5E7EB` — 清晰面板型号铭文、走带键丝印与激活状态文字（对比度 >11:1）
- **钢灰刻度辅助** `#8B949E` — 次级机身刻度线、dB 表盘标号与未激活标识（对比度 >5.4:1）

## 字体排版
- **硬件品牌铭牌、磁带贴标标题与走带键文字** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **Controls 弹层、磁带曲目名与代码抽屉标题** — IBM Plex Sans（OFL），字重 400/500/600。请自托管字体文件。
- **琥珀 CRT 磁带计数器（01:24 / 04:00）、dB VU 刻度、机身型号与 TSX 代码** — JetBrains Mono（OFL），字重 400/500/600/700。请自托管字体文件。

## 间距与布局
- 间距系统：全屏 100dvh 居中弹性画廊舞台，将宽 clamp(540px, 48vw, 640px) 的 70 年代末磁带卡座正中置于 #15181C 哑光石板灰留白中，含 22px 面板边距、烟熏玻璃磁带窗、琥珀 CRT 双 VU 视窗与 5 枚等宽斜面走带键；390x844 手机端宽 calc(100vw - 24px) 且 0px 水平溢出；右下角控制胶囊固定于 16px 边距（bottom-4 right-4）。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯 CSS/SVG 拉丝阳极金属边框、透明烟熏玻璃磁带舱配六辐 SVG 卷轴与动态带卷环、琥珀 CRT 双声道 VU 视窗、四角机加工螺钉矢量与 Lucide 矢量图标——零外部图片、音频采样或 CDN 链接。

## 形状与圆角
- 圆角规范：14px 工业倒角阳极氧化铝机壳配四角内六角螺钉；8px 凹嵌烟熏玻璃磁带窗与 CRT 视窗；5px 斜面机械走带键；9999px 右下角控制胶囊。（规范档位：`full`）

## 动效语言
- 六辐磁带卷轴：60fps 丝滑连续旋转并与走带速度联动（PLAY 1x 匀速、FF/REW 6.5x 高速穿梭、PAUSE 惯性缓停），实时更新左右带卷直径。
- 琥珀 CRT 双 VU 表：60fps 由 AnalyserNode 驱动分段荧光柱响应配重力峰值保持衰减，待机时呈现克制模拟呼吸微光。
- 机械走带锁止：90ms 干脆下压锁止行程配琥珀/朱红 LED 点亮与同步电磁继电器咔哒声。
- 弹仓门开启：360ms cubic-bezier(0.22, 1, 0.36, 1) 透视解锁倾斜掀起烟熏玻璃舱门。
- 减弱动态兼容：遵循 prefers-reduced-motion: reduce，卷轴轻柔步进无模糊旋转，VU 电平以克制节拍刷新。

## 品牌语气
70 年代末航天工业器材工艺、哑光阳极氧化石板灰精密感、暖琥珀 CRT 荧光温度与厚重机械继电器触感。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/cassette-tape-audio-deck-widget · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
