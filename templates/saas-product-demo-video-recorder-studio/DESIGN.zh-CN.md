---
name: "SaaS 产品演示视频录制工作室"
name_en: "SaaS Product Demo Video Studio"
rounded: "full"
colors:
  obsidian_cinema_ground: "#07090E"
  frosted_carbon_glass: "#111520"
  titanium_studio_ink: "#F1F4FA"
  cool_slate_mist: "#8B95AB"
  electric_cyan_spotlight: "#22D3EE"
  cinema_amber_coral: "#F97316"
  render_ready_emerald: "#10B981"
typography:
  cinema_studio_display: { family: "Space Grotesk", weights: [500, 600, 700] }
  interface_body_sans: { family: "Plus Jakarta Sans", weights: [400, 500, 600] }
  timecode_telemetry_mono: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "基于 4px 栅格的紧凑专业创作者工作台布局：56px 粘性顶部控制台、12px 舞台留白槽、148px 底部多轨时间轴面板、368px 桌面端玻璃检查器（内部 16px 留白），以及首屏以下 64px–80px 的编辑式展示节奏。"
radius: "精致的玻璃拟态影棚曲率：主影棚舞台外框与配方卡片 14px，检查器模块与时间轴轨道 10px，控件与关键帧色块 8px，画幅切换胶囊、场景芯片与状态指示灯 9999px。"
---

# SaaS 产品演示视频录制工作室 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **黑曜石影棚底色** `#07090E` — 通栏暗色影棚主背景与深邃画布承托容器。
- **磨砂碳素玻璃** `#111520` — 半透明磨砂玻璃顶部控制台、右侧检查器、时间轴底座与配方卡片（搭配 1px 9% 白色高光描边）。
- **钛白工作室字色** `#F1F4FA` — 主标题排版、激活标签页文字、播放头时间码与高对比界面图标。
- **冷岩灰雾** `#8B95AB` — 次级工作室元数据、时间轴标尺刻度、检查器注释与快捷键徽章（在碳素玻璃上符合 WCAG AA 对比度）。
- **电光青聚光强调** `#22D3EE` — 首屏舞台可见的标志性主强调色：缩放聚光关键帧块、焦点准星标靶、弹簧曲线样条、播放头指针与主光标波纹。
- **影院琥珀珊瑚** `#F97316` — 首屏舞台可见的次级强对比色：点击冲击波光环、实时录制提示灯、3D 倾角轴线高亮以及主按钮「导出 WebM」。
- **渲染就绪翡翠绿** `#10B981` — 实时 60fps 帧率状态点、Web Audio 拟音启用态与导出完成确认胶囊。

## 字体排版
- **影棚展示标题** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **界面正文无衬线** — Plus Jakarta Sans（OFL），字重 400/500/600。请自托管字体文件。
- **时间码与遥测等宽** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与布局
- 间距系统：基于 4px 栅格的紧凑专业创作者工作台布局：56px 粘性顶部控制台、12px 舞台留白槽、148px 底部多轨时间轴面板、368px 桌面端玻璃检查器（内部 16px 留白），以及首屏以下 64px–80px 的编辑式展示节奏。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码渲染视觉：4 套 2x 高 DPI 程序化离屏 HTML5 Canvas SaaS 界面场景（隼衡指标数据分析仪表盘、SynthForge AI 代码工作台、Veltro Pay 订阅结账页、Cinder Field 移动端 CRM）、Canvas 实时生成的影棚网格渐变与建筑桌面背景、由真实合成器渲染的配方缩略图、Lucide 矢量图标以及自定义几何 SVG 品牌快门徽标。零外部位图与远程 CDN。

## 形状与圆角
- 圆角规范：精致的玻璃拟态影棚曲率：主影棚舞台外框与配方卡片 14px，检查器模块与时间轴轨道 10px，控件与关键帧色块 8px，画幅切换胶囊、场景芯片与状态指示灯 9999px。（规范档位：`full`）

## 动效语言
- 持续 60fps 确定性 HTML5 Canvas 影棚播放循环，以弹簧缓动驱动自动缩放镜头倍率（1.0x 至 2.4x）并平滑平移锁定编排好的 SaaS 界面焦点。
- 物理平滑光标样条轨迹，随移动速度动态倾斜（±14 deg），在点击瞬间呈现干脆按压回弹（缩放 0.86）并激起电光青与琥珀珊瑚双环扩散波纹。
- 细腻的响应式 3D 透视窗口倾角与玻璃镜面扫光，随虚拟镜头在产品界面上的推拉平移自然偏移。
- 交互式时间轴播放头拖动与点击舞台落点瞄准，每一次指针移动都实时刷新 Canvas 画面合成。
- 遵循 prefers-reduced-motion：默认暂停在极具表现力的首屏缩放特写帧（t = 2.4s），支持干脆即时拖动预览，同时保留手动播放与完整 WebM/PNG 导出能力。

## 品牌语气
电影感、精工细作、创作者工作台级技术质感与高对比视觉——宛如专为旗舰产品发布打造的现代动态调色台。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/saas-product-demo-video-recorder-studio · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
