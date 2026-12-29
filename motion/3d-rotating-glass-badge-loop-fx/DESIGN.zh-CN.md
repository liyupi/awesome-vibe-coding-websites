---
name: "3D 旋转折射玻璃奖章循环动效"
name_en: "3D Rotating Glass Badge Loop FX"
rounded: "full"
colors:
  obsidian_velvet_stage: "#07080D"
  smoked_crystal_core: "#121622"
  champagne_prism_gold: "#F6D38B"
  prismatic_ice_cyan: "#67E8F9"
  amethyst_caustic_tint: "#C4B5FD"
  specular_pure_crystal: "#FFFFFF"
  porcelain_engraving_ink: "#F8FAFC"
  muted_platinum_label: "#94A3B8"
  warm_gallery_ivory: "#F6F3EC"
typography:
  engraved_luxury_emblem_title_hallmark_wordmark: { family: "Cormorant Garamond Variable", weights: [600, 700] }
  category_micro_labels_subtitle_studio_drawer_ui: { family: "Inter Variable", weights: [400, 500, 600] }
  engraved_edition_number_timecode_scrubber_code_export_tabs: { family: "JetBrains Mono Variable", weights: [500, 600] }
spacing: "全视口锁定零滚动展台画布（`h-[100dvh] w-screen overflow-hidden flex items-center justify-center p-3 pb-20 sm:p-6`）。3D 八角切面水晶奖章及其细微环绕光环严格光学居中并按比例自适应缩放（16:9 / 1:1 下 `radius = min(width, height) * 0.30`，9:16 下 `min(width, height) * 0.33`），确保奖章与环绕星芒四周留白充裕，且在 1440x900 桌面端与 390x844 移动端均与角落控制胶囊保持 >= 72px 底部净空，绝无裁切或重叠。"
radius: "精密八角切面 3D 水晶奖章配利落斜切棱边，内部 9999px 圆形镌刻环、轨道光环与右下角暗色磨砂浮动控制胶囊，16px Studio 向上弹层抽屉。"
---

# 3D 旋转折射玻璃奖章循环动效 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **黑曜丝绒展台** `#07080D` — 默认深邃暗奢展台画布，衬托通透玻璃折射与地面焦散反射光斑
- **烟熏水晶核心** `#121622` — 八角切面玻璃奖章的半透明内部折射体与暗色磨砂控制胶囊底面
- **香槟棱镜金** `#F6D38B` — 默认 [PRISM_TINT]，驱动衬线金刻高光、倒角折光与环绕星芒
- **棱镜冰晶青** `#67E8F9` — 掠过立体水晶侧切面的冷色光学色散边缘微光
- **紫晶焦散辉** `#C4B5FD` — 斜向掠过光谱焦散光带中的次级折射色散过渡色
- **纯晶镜面高光** `#FFFFFF` — 锐利 1px 倒角高光、四角星芒闪耀与焦散耀斑核心
- **瓷白镌刻墨** `#F8FAFC` — 高对比度镌刻奖章标题、典藏编号与利落控制栏图标
- **铂金辅灰** `#94A3B8` — 克制的时间码读数、轨道微标签与 Studio 抽屉辅助文案
- **暖廊象牙白** `#F6F3EC` — 除黑曜暗黑与透明 Alpha 外的可选明亮奢华画廊展台预设

## 字体排版
- **镌刻奢华奖章主标题与机构印记字标** — Cormorant Garamond Variable（OFL），字重 600/700。请自托管字体文件。
- **分类微铭文、副标题与 Studio 抽屉界面** — Inter Variable（OFL），字重 400/500/600。请自托管字体文件。
- **镌刻典藏编号、时间轴时间码与代码导出标签页** — JetBrains Mono Variable（OFL），字重 500/600。请自托管字体文件。

## 间距与布局
- 间距系统：全视口锁定零滚动展台画布（`h-[100dvh] w-screen overflow-hidden flex items-center justify-center p-3 pb-20 sm:p-6`）。3D 八角切面水晶奖章及其细微环绕光环严格光学居中并按比例自适应缩放（16:9 / 1:1 下 `radius = min(width, height) * 0.30`，9:16 下 `min(width, height) * 0.33`），确保奖章与环绕星芒四周留白充裕，且在 1440x900 桌面端与 390x844 移动端均与角落控制胶囊保持 >= 72px 底部净空，绝无裁切或重叠。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 程序化高清 3D 投影 HTML5 Canvas 2D 奢华光学玻璃画面：八角切面折射水晶主体与多面立体玻璃侧壁、菲涅尔色散边缘、视差偏移内部星盘镌刻、正反双面透视映射衬线与等宽铭文、斜向棱镜焦散反射、前后分深椭圆轨道细环及四角钻石星芒微光，零外部图片。

## 形状与圆角
- 圆角规范：精密八角切面 3D 水晶奖章配利落斜切棱边，内部 9999px 圆形镌刻环、轨道光环与右下角暗色磨砂浮动控制胶囊，16px Studio 向上弹层抽屉。（规范档位：`full`）

## 动效语言
- 确定性 60fps renderAt(ctx, width, height, tSeconds, config) 无缝 6.0 秒 3D 轨道循环并挂载至 window.__VF_RENDER_AT__(t)。实时加载默认从 t = 0.55s 流畅起播（璀璨四分之三奢华主视倾角与完整焦散光辉）。在 t = 0.0s 至 1.6s 区间内，水晶奖章沿正面主展弧线从容滑行（`yaw` 由 -22deg 经 0deg 平滑扫至 +22deg），确保 t = 0.4s-0.8s 始终清晰饱满、居中闪耀（绝不空白或转成细薄侧刃！）。在 t = 1.6s 至 4.9s 区间执行富有分量感的 360 度 3D 轨道翻转，完整展现加厚色散玻璃侧切面与背面镌刻水晶印记，随后于 t = 6.0s = 0.0s 平滑回归 -22deg。启用 prefers-reduced-motion 时静态定格于 t = 0.55s。
- 持续光学失重悬浮与轻柔俯仰倾角（`pitch = 9deg * sin(2 * PI * t / 6.0)`，`verticalFloat = 7px * sin(2 * PI * t / 6.0)`），令水晶徽章跨越整段循环无缝保持灵动飘逸。
- 掠面棱镜焦散反射：一条精致分层光谱高光带（`#67E8F9` -> `#FFFFFF` -> `#F6D38B` -> `#C4B5FD`，经 screen/lighter 柔和混合并严格裁切于正背面水晶多边形内）随偏航角物理联动扫过切面，同时在下方黑曜展台上投射灵动摇曳的焦散光池（透明 Alpha 模式下自动干净隐藏）。
- 环绕光学微光与极细光环：两条极细倾斜 3D 椭圆轨道环按奖章 Z 深度精准分段（后弧置底、前弧置顶），同时 10 颗确定性四角星芒微光沿谐波 3D 轨道徐徐游弋，在光线掠过倒角棱边时同步增亮。

## 品牌语气
静谧暗奢光学水晶气质：黑曜丝绒深邃景深、香槟金与冰晶蓝棱镜色散、高级制表级倒角精度以及从容失重的轨道悬浮感。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/3d-rotating-glass-badge-loop-fx · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
