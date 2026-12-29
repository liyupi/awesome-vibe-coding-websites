---
name: "移动端触感竖向玻璃音量亮度滑块 HUD"
name_en: "Mobile Tactile Volume Brightness HUD"
rounded: "full"
colors:
  deep_slate_edge: "#1A212D"
  refractive_slate_mid: "#2F3B4E"
  frosted_glass_well: "#232C3B"
  specular_glass_rim: "#6B7C96"
  porcelain_fill: "#F8FAFC"
  solar_amber: "#F59E0B"
  acoustic_cyan: "#38BDF8"
  graphite_ink: "#0F172A"
  mist_telemetry: "#CBD5E1"
typography:
  slider_labels_preset_pills_hud_headings: { family: "Space Grotesk Variable", weights: [500, 600, 700] }
  live_tabular_percentages_db_nit_readouts_code_drawer: { family: "JetBrains Mono Variable", weights: [400, 500, 600] }
spacing: "全视口居中弹性陈列舞台（min-h-[100dvh]，390px 移动端 px-4 py-6，1440px 桌面端 p-8），严格 0px 水平溢出。双竖向玻璃滑块 HUD 机身限宽 max-w-[356px] w-full，内边距 22px，两枚厚实竖向玻璃胶囊（移动端宽 124px / 桌面端宽 132px，移动端高 276px / 桌面端高 296px）间距 20px，表面开启 touch-action: none 防手势冲突。"
radius: "外层半透明 HUD 框架 38px（rounded-[38px]），厚实竖向玻璃胶囊滑块 34px（rounded-[34px]），内部激活填充通过 overflow-hidden 精确贴合 34px 外罩，静音按钮与预设芯片全胶囊圆角（9999px），角落 Controls/Code 胶囊全胶囊圆角（9999px）。"
---

# 移动端触感竖向玻璃音量亮度滑块 HUD — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **深岩边界灰** `#1A212D` — 外缘折射舞台渐变基准色，保持画面四周沉稳克制
- **折射岩灰中调** `#2F3B4E` — 柔和光学岩灰舞台渐变中心，承托半透明玻璃 HUD
- **磨砂玻璃槽** `#232C3B` — 高强度背景模糊的半透明凹陷胶囊滑轨槽，带内缘深邃阴影
- **镜面玻璃高光边** `#6B7C96` — 玻璃胶囊与 HUD 底座的 1px 上缘与外廓折射高光描边
- **瓷白霜光填充** `#F8FAFC` — 双竖向胶囊滑块内明亮的日光磨砂激活液柱填充
- **暖阳琥珀** `#F59E0B` — 亮度动态太阳射线与环境背光微晕的暖色光学强调
- **声学天青** `#38BDF8` — 音量活跃声波弧线与分贝遥测读数的精密工业强调色
- **石墨深墨** `#0F172A` — 覆盖在明亮瓷白填充液柱之上的高对比度形变图标描边与百分比数字
- **轻雾遥测灰** `#CBD5E1` — 滑块次级标题、精密刻度线与静音态指示文案

## 字体排版
- **滑块标签、预设胶囊与 HUD 标题** — Space Grotesk Variable（OFL），字重 500/600/700。请自托管字体文件。
- **实时等宽百分比、分贝/尼特读数与代码抽屉** — JetBrains Mono Variable（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：全视口居中弹性陈列舞台（min-h-[100dvh]，390px 移动端 px-4 py-6，1440px 桌面端 p-8），严格 0px 水平溢出。双竖向玻璃滑块 HUD 机身限宽 max-w-[356px] w-full，内边距 22px，两枚厚实竖向玻璃胶囊（移动端宽 124px / 桌面端宽 132px，移动端高 276px / 桌面端高 296px）间距 20px，表面开启 touch-action: none 防手势冲突。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码绘制的半透明光学磨砂玻璃，具备多层内镜面描边高光、柔和折射岩灰环境渐变光斑、工业级微刻度线与自定义动态内联 SVG 太阳/扬声器图标。零位图与零外部文件。

## 形状与圆角
- 圆角规范：外层半透明 HUD 框架 38px（rounded-[38px]），厚实竖向玻璃胶囊滑块 34px（rounded-[34px]），内部激活填充通过 overflow-hidden 精确贴合 34px 外罩，静音按钮与预设芯片全胶囊圆角（9999px），角落 Controls/Code 胶囊全胶囊圆角（9999px）。（规范档位：`full`）

## 动效语言
- 垂直指针拖拽以 60fps 顺滑更新滑块液柱高度，并在越过 0% 与 100% 边界时施加精密调校的橡皮筋过拉物理：胶囊沿拖拽方向纵向拉伸至 scaleY 1.075、横向微收至 scaleX 0.945（体积守恒挤压）、以对边为锚点偏移 10px，松手后经 Motion 弹簧（stiffness 460、damping 24、mass 0.7）干脆回弹
- 自定义内联 SVG 太阳图标随亮度（0%–100%）连续缩放射线长度并在 0deg 至 60deg 间平滑旋转，低于 12% 时柔和过渡为低光暗核形态
- 自定义内联 SVG 扬声器图标随音量阈值（1%–33%、34%–66%、67%–100%）逐级淡入展开 1、2、3 道声波弧线，归零至 0% 时绘制动态静音斜线并伴随 220ms 细腻横向微抖
- 每跨过 5% 刻度档位播放轻柔的音高映射 Web Audio API 玻璃滴答音（低档位 280Hz 线性渐升至 100% 处的 780Hz），触达 0% 或 100% 边界时辅以柔和阻尼低频闷响
- 所有弹簧拉伸、射线旋转与背景背光过渡严格遵循 prefers-reduced-motion，在减弱动效偏好下抑制橡皮筋形变同时保留利落的直接拖拽调档

## 品牌语气
触感细腻、光学通透、工业级精密、顺滑克制而富有表现力。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/mobile-tactile-volume-brightness-hud · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
