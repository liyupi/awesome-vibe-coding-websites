---
name: "棱镜切片页面转场动效"
name_en: "Prism Slice Page Transition FX"
rounded: "none"
colors:
  stark_porcelain: "#F6F6F4"
  carbon_void: "#090A0D"
  signal_vermilion: "#FF3B1F"
  prism_cyan: "#00E5FF"
  prism_magenta: "#FF1F7A"
  architectural_hairline: "#7A7E87"
typography:
  architectural_poster_headlines: { family: "Space Grotesk", weights: [600, 700] }
  scene_descriptors_and_drawer_ui: { family: "Inter", weights: [400, 500, 600] }
  swiss_grid_coordinates_timecode_and_code_tabs: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "满屏 100vw × 100dvh 视口（overflow: hidden），构建于严谨 12 列瑞士细线栅格之上（桌面端外框留白 48px，移动端 20px）；右下角悬浮胶囊内缩 16px。"
radius: "舞台内部光学玻璃切片与瑞士图形模块采用 0px 锐利直角；收起态右下角胶囊为 9999px 深色玻璃圆角；展开态自定义与代码抽屉为 14px 面板。"
---

# 棱镜切片页面转场动效 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **冷瓷白昼** `#F6F6F4` — 场景 A 锐利瑞士建筑浅色背景画布
- **黑曜深空** `#090A0D` — 场景 B 高对比度深色建筑背景与悬浮控制胶囊外壳
- **信号朱红** `#FF3B1F` — 瑞士信号强调标记、几何图形锚点与进度条激活填充色
- **棱镜青光** `#00E5FF` — 光学切片左缘 RGB 色散光缝与场景 B 等轴测高光
- **棱镜品红** `#FF1F7A` — 活跃玻璃叶片右缘 RGB 色散光谱边纹
- **建筑细线** `#7A7E87` — 12 列结构细线栅格刻度与工程遥测辅助文字

## 字体排版
- **建筑海报展示主标题** — Space Grotesk（OFL），字重 600/700。请自托管字体文件。
- **场景说明与抽屉界面** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **瑞士栅格坐标、时间码与代码标签页** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：满屏 100vw × 100dvh 视口（overflow: hidden），构建于严谨 12 列瑞士细线栅格之上（桌面端外框留白 48px，移动端 20px）；右下角悬浮胶囊内缩 16px。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 程序化绘制于 src/engine/prismEngine.ts 离屏高 DPI Canvas 2D 的双瑞士建筑场景与多叶片光学合成画面：场景 A 含 12 列冷瓷栅格、巨幅主标题与信号朱红几何罗盘立面图；场景 B 含黑曜 12 列栅格、等轴测棱镜线框蓝图与折射率读数。零外部照片或贴图。

## 形状与圆角
- 圆角规范：舞台内部光学玻璃切片与瑞士图形模块采用 0px 锐利直角；收起态右下角胶囊为 9999px 深色玻璃圆角；展开态自定义与代码抽屉为 14px 面板。（规范档位：`none`）

## 动效语言
- t=0 首帧即处于中段切割峰值态：7 道交错斜切棱镜玻璃叶片正横扫视口中央，在冷瓷白场景 A 之下切露出黑曜深空场景 B，附带剔透玻璃折射光泽与青/品红 RGB 色散边缘。
- 通过 window.__vfRenderAt(t) 驱动确定性 6.0s 无缝循环：0.0s–1.2s 完成 A → B 交错贝塞尔切场；1.2s–2.5s 驻留场景 B；2.5s–4.1s 反向 B → A 多叶片棱镜回切；4.1s–5.1s 驻留场景 A；5.1s–6.0s 启动下一轮 A → B 切割并无缝回接 t=0。
- 实时交互操控：点击画布即刻触发流畅反向棱镜切场；水平拖拽直接实时搓动叶片进度（0%–100%）并按速度增强 RGB 色散；指针移动偏转活跃玻璃倒角高光角度。
- 遵循 prefers-reduced-motion，定格于均衡的 50% 斜切双景棱镜分屏态，完整展示双场景与光学切缝。

## 品牌语气
外科手术级瑞士现代主义工程美学——锐利 1px 栅格、强烈黑白对冲、精准光学色散边缘，零冗余装饰。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/prism-slice-page-transition-fx · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
