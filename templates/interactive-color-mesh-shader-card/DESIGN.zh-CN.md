---
name: "交互流彩网格着色器卡片"
name_en: "Interactive Color Mesh Shader Card"
rounded: "full"
colors:
  pitch_obsidian: "#040507"
  electric_sapphire: "#3B82F6"
  ultraviolet_orchid: "#A855F7"
  molten_coral: "#F97316"
  luminous_cyan: "#22D3EE"
  glass_surface_slate: "#0D1017"
  specular_rim_white: "#F8FAFC"
  muted_telemetry_mist: "#94A3B8"
  emerald_confirm: "#10B981"
  solar_amber_glow: "#F59E0B"
typography:
  card_surface_title_card_label_popover_headings_code_drawer_title: { family: "Space Grotesk", weights: [500, 600, 700] }
  floating_pill_buttons_palette_preset_labels_slider_titles: { family: "Inter", weights: [400, 500, 600] }
  surface_framerate_readout_shader_tag_seed_counter_01_live_numeric_slider_readouts_tsx_glsl_code_viewer: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "全屏 100dvh 纯粹深邃玄黑工作室舞台（#040507）：无顶部导航栏、无常驻侧边或底部预设栏、无页脚。单个雕塑感着色器卡片居中呈现约 58% 焦点占比（1440x900 桌面端 w-[min(780px,calc(100vw-40px))] aspect-[16/10] max-h-[64dvh]；390x844 移动端 w-[calc(100vw-32px)] max-w-[358px] aspect-[4/5] max-h-[62dvh]），四围保留充裕的玄黑呼吸空间，右下角 bottom-4 right-4 sm:bottom-5 sm:right-5 仅静置一枚 <= 40px 半透明 Controls + Code 胶囊。"
radius: "雕塑感着色器卡片 28px（rounded-[28px]）配 1px 精密光学高光斜角边框，角落种子微触发器 9999px 胶囊，右下角悬浮 Controls + Code 胶囊 9999px 全圆胶囊，悬浮玻璃参数浮层 20px，侧滑代码抽屉 24px。"
---

# 交互流彩网格着色器卡片 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **玄黑曜石** `#040507` — 全屏 100dvh 极简暗场工作室画布底色，为居中发光着色器卡片提供深邃纯粹的视觉反差
- **电光蓝宝** `#3B82F6` — 主虹彩丝绸色瓣及默认 [ACCENT_HEX] 强调色，用于激活态预设边框、滑块轨道填充与复制 TSX 主按钮
- **紫外兰辉** `#A855F7` — 辅助虹彩丝绸折射色瓣，在液态网格内部形成深邃的折射褶皱层次
- **熔岩珊瑚** `#F97316` — 暖调互补丝绸高光色瓣，在指针搅动时激发鲜活的棱镜光色张力
- **流光青电** `#22D3EE` — 高能点击涟漪焦散波峰高光与细腻角落折光点缀
- **暗玻石板** `#0D1017` — 右下角收拢悬浮胶囊、悬浮玻璃参数浮层与侧滑代码抽屉的半透明暗色玻璃底色
- **镜面高光白** `#F8FAFC` — 卡片左下角高对比度主读数（[CARD_LABEL] · [SHADER_TAG]）及随指针扫动的动态光学棱边高光
- **静谧遥测灰** `#94A3B8` — 低调的种子编号读数、滑块说明标签与代码抽屉等宽辅助信息
- **确认翠绿** `#10B981` — 谐波音效开启状态指示灯与一键复制 TSX 成功徽章
- **炽阳琥珀** `#F59E0B` — 炽阳曜石配色预设锚点色与种子切换脉冲微光

## 字体排版
- **卡片表面主标题（[CARD_LABEL]）、参数浮层标题与代码抽屉标题** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **悬浮胶囊触发按钮、配色预设名称与滑块标题** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **表面帧率读数（[SHADER_TAG]）、种子计数器（#01）、滑块实时数值读数与 TSX/GLSL 代码预览器** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：全屏 100dvh 纯粹深邃玄黑工作室舞台（#040507）：无顶部导航栏、无常驻侧边或底部预设栏、无页脚。单个雕塑感着色器卡片居中呈现约 58% 焦点占比（1440x900 桌面端 w-[min(780px,calc(100vw-40px))] aspect-[16/10] max-h-[64dvh]；390x844 移动端 w-[calc(100vw-32px)] max-w-[358px] aspect-[4/5] max-h-[62dvh]），四围保留充裕的玄黑呼吸空间，右下角 bottom-4 right-4 sm:bottom-5 sm:right-5 仅静置一枚 <= 40px 半透明 Controls + Code 胶囊。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 实时程序化 WebGL GLSL 片元着色器与高 DPI 2D Canvas 流体网格渲染，搭配动态 CSS 3D 光学镜面高光边框与 Lucide 矢量图标；零外部摄影图、贴图或媒体下载。

## 形状与圆角
- 圆角规范：雕塑感着色器卡片 28px（rounded-[28px]）配 1px 精密光学高光斜角边框，角落种子微触发器 9999px 胶囊，右下角悬浮 Controls + Code 胶囊 9999px 全圆胶囊，悬浮玻璃参数浮层 20px，侧滑代码抽屉 24px。（规范档位：`full`）

## 动效语言
- 实时 60fps WebGL GLSL 片元着色器（自动配高 DPI 2D Canvas 流体回退）以有机正弦域扭曲持续平流驱动五枚虹彩液态丝绸色瓣，并叠加 2.5% 细腻程序化光学颗粒消除渐变色带。
- 指针在卡片上方移动时向着色器注入平滑方向速度场，沿光标轨迹真实牵引并拉长液态丝绸褶皱，指针静止后流场柔缓回落。
- 在卡片任意位置点击或轻触即从精确归一化坐标激起向外扩散的同心虹彩焦散涟漪（支持最多 4 圈实时涟漪叠加）。
- 带弹簧阻尼的 3D 透视倾斜（默认最大 +/-10deg，可由倾斜滑块调节）随指针轻微迎面偏转，同时在 1px 光学斜角边框上扫过锐利的径向镜面高光。
- 点击卡片角落种子切换微触发器，在 420ms 内平滑插值过渡着色器谐波相位种子（01 至 08），同时自角落发射涟漪脉冲并递增等宽种子徽标。
- 手势解锁的 Web Audio API 谐波合成器（默认静音，在参数浮层内开启）依据点击 X/Y 坐标奏响轻柔玻璃质五声音阶泛音并在切换种子时播放清透微鸣，零外部音频文件。
- 完整遵循 prefers-reduced-motion，将自主流动收敛为静谧缓慢的微光呼吸、关闭 3D 透视倾斜并保持涟漪柔和克制。

## 品牌语气
美术馆级光学极简主义：深邃玄黑虚空、丝绒般流动的液态虹彩、刀锋般锐利的 1px 光学高光描边与零界面杂讯。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/interactive-color-mesh-shader-card · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
