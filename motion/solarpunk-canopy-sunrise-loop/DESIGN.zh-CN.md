---
name: "太阳朋克冠层晨曦循环动效"
name_en: "Solarpunk Canopy Sunrise Loop"
rounded: "full"
colors:
  sunlit_parchment: "#F7F4EA"
  solar_brass_gold: "#C79B3B"
  canopy_emerald: "#134E3A"
  luminous_sunrise_amber: "#F0B43A"
  verdigris_botanical: "#2E7D5E"
  sage_daylight_mist: "#DFE9D7"
  deep_forest_ink: "#162A22"
typography:
  serene_display_lettering_solar_commons_editorial_ornament: { family: "Cormorant Garamond", weights: [500, 600, 700] }
  tracked_subtitle_clean_power_clean_grid_pill_100_renewable_controls: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  grid_harmonic_telemetry_timecode_code_drawer: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "全出血 100vw x 100dvh 暖阳羊皮纸（#F7F4EA）舞台，零页面滚动与常驻工具栏。1440x900 桌面端居中约 84% 焦点矗立 940px x 720px 太阳黄铜新艺术拱门、深翠冠层与中央排印；390x844 竖屏移动端舒展为修长尖拱占约 90% 宽（胶囊上方预留 >= 72px 安全净空）。右下角唯一折叠胶囊距边缘 16px（高度 <= 40px）。"
radius: "太阳黄铜拱框采用自然有机新艺术尖拱弧度；清洁电网胶囊与右下角悬浮胶囊 999px 全胶囊圆角；控制/导出弹层 14px；输入框、预设与色块 8px。"
---

# 太阳朋克冠层晨曦循环动效 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **暖阳典藏羊皮纸** `#F7F4EA` — 全出血 100dvh 温暖有机日光羊皮纸画布，带细腻棉纸肌理
- **太阳黄铜金** `#C79B3B` — 华丽新艺术植物拱门骨架、镂空金丝肋条与太阳冠冕放射线
- **深翠冠层绿** `#134E3A` — 环抱拱门的深层蕨叶与棕榈植物剪影以及高对比展示排印
- **晨曦琥珀金** `#F0B43A` — 缓移斜射金色阳光束、流动能量光脉冲与太阳冠冕辉光
- **铜绿植栽青** `#2E7D5E` — 中景半透明植物冠层、清洁电网胶囊点缀与代码抽屉复制成功勾选色
- **鼠尾草晨雾** `#DFE9D7` — 柔润承托拱门内部穹顶的日光晨雾晕染背景
- **深林墨绿** `#162A22` — 锐利主标题高对比字墨、建筑细线与悬浮胶囊图标字色

## 字体排版
- **沉静展示主标题（SOLAR COMMONS）与编辑体装饰字** — Cormorant Garamond（OFL），字重 500/600/700。请自托管字体文件。
- **宽字距副标（CLEAN POWER）、清洁电网胶囊（+100% RENEWABLE）与控件** — Plus Jakarta Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **电网谐波遥测数值、时间码与代码抽屉** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与布局
- 间距系统：全出血 100vw x 100dvh 暖阳羊皮纸（#F7F4EA）舞台，零页面滚动与常驻工具栏。1440x900 桌面端居中约 84% 焦点矗立 940px x 720px 太阳黄铜新艺术拱门、深翠冠层与中央排印；390x844 竖屏移动端舒展为修长尖拱占约 90% 宽（胶囊上方预留 >= 72px 安全净空）。右下角唯一折叠胶囊距边缘 16px（高度 <= 40px）。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 程序化高 DPI HTML5 Canvas 2D 暖阳太阳朋克生态建筑画面：典藏羊皮纸（#F7F4EA）、双肋新艺术太阳黄铜拱门（#C79B3B）、多层深翠蕨叶与棕榈剪影（#134E3A / #2E7D5E）、斜射金色晨光、清洁电网能量弧与浮升花粉微光。零外部图库或商标。

## 形状与圆角
- 圆角规范：太阳黄铜拱框采用自然有机新艺术尖拱弧度；清洁电网胶囊与右下角悬浮胶囊 999px 全胶囊圆角；控制/导出弹层 14px；输入框、预设与色块 8px。（规范档位：`full`）

## 动效语言
- 严格由流逝秒数 t 驱动的确定性 60fps 7.5 秒无缝循环（450 帧，支持 0.5x–2.0x 变速），经由 renderSolarpunkFrame(ctx, w, h, t, config) 计算并暴露 window.__vfSeek(t)，保证光线、能量弧与枝叶 100% 像素级可复现。
- 关键第 0 帧即刻明澈绽放（0.00s–1.20s）：t = 0.00s 时太阳黄铜植物拱门、深翠枝叶、斜射金光、SOLAR COMMONS · CLEAN POWER 展示字与 +100% RENEWABLE 胶囊即已明亮完整呈现。
- 流动清洁电网能量光弧（0.00s–7.50s 连续周期）：成对琥珀金能量脉每 2.5s 沿拱门肋条对称上行（3 整周期）汇聚拱心石并点亮日冕光环与电网胶囊微光。
- 灵动冠层轻摆与缓移晨光束（0.00s–7.50s 连续周期）：双层植物剪影按整数周期错相微风轻摆，5 道金色晨光缓移且 36 枚花粉光粒无缝上升。
- 交互式舞台能量绽放与减弱动效：点击舞台触发能量脉冲并轮换 3 套预设，空格键播放/暂停；遵循 prefers-reduced-motion: reduce 时静停于 t = 2.50s。

## 品牌语气
乐观明朗的太阳朋克生态建筑美学——暖阳典藏羊皮纸、手作新艺术黄铜榫接、深翠冠层植栽与从容丰盈的再生能源气息。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/solarpunk-canopy-sunrise-loop · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
