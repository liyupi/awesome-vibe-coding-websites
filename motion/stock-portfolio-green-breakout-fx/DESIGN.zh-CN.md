---
name: "股票组合翠绿突破曲线动效"
name_en: "Stock Portfolio Green Breakout FX"
rounded: "full"
colors:
  void_obsidian_stage: "#05070B"
  telemetry_glass_surface: "#0B1018"
  carbon_grid_backdrop: "#111722"
  electric_volt_emerald: "#10F5A0"
  deep_emerald_glow: "#059669"
  resistance_amber_pulse: "#F59E0B"
  pure_specular_white: "#F8FAFC"
  precision_slate_muted: "#7C8BA1"
  hairline_steel_border: "#1E293B"
typography:
  ticker_badge_card_header_breakout_callout_labels: { family: "Space Grotesk Variable", weights: [500, 600, 700] }
  subtitle_copy_studio_drawer_controls: { family: "Inter Variable", weights: [400, 500, 600] }
  rolling_roi_odometer_price_readout_axis_ticks_timecode_code_snippets: { family: "JetBrains Mono Variable", weights: [500, 600, 700] }
spacing: "全视口锁定零滚动展台（`h-[100dvh] w-screen overflow-hidden flex items-center justify-center p-3 pb-20 sm:p-6`）。画布按所选比例（`16:9`、`1:1`、`9:16`）自适应缩放，确保在 1440x900 桌面端与 390x844 移动端均与右下角控制胶囊保持 >= 72px 底部净空。在 `renderAt()` 内，核心遥测图表卡片在桌面 16:9 下约占 84% 宽 × 78% 高，并在 390px 移动端平滑切换为紧凑比例与充裕内边距（`>= 6%` 卡片宽度），确保顶栏里程表、阻力标签与悬浮里程碑提示卡绝不裁切或碰撞。"
radius: "20px 精密金融科技遥测卡片配 1px 泛光边缘高光，10px 磨砂悬浮里程碑提示卡，9999px 突破状态徽标与右下角暗色磨砂控制胶囊，16px Studio 向上弹层抽屉。"
---

# 股票组合翠绿突破曲线动效 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **虚空黑曜展台** `#05070B` — 默认深邃暗黑展台画布，衬托高能翠绿光晕与锐利遥测精度
- **遥测玻璃面板** `#0B1018` — 居中精密金融科技图表卡片底面，配发丝级描边与柔和景深光泽
- **碳灰网格底面** `#111722` — 可选暗色建筑碳灰展台模式与可折叠 Studio 抽屉表面
- **电光翠绿** `#10F5A0` — 默认 [ACCENT_COLOR]，驱动流光突破净值线、彗尾光头、冲击波环与实时涨幅胶囊
- **深邃翡翠柔光** `#059669` — 上行净值曲线下方的通透纵向面积渐变填充
- **阻力琥珀脉冲** `#F59E0B` — 突破交叉前的水平虚线阻力位高亮与阈值标签点缀
- **纯白镜面高光** `#F8FAFC` — 主代码字标、滚动价格里程表数字、彗尾核心与清晰卡片主标
- **精密岩灰辅色** `#7C8BA1` — 克制的图表坐标刻度、网格标记、微标注与 Studio 次级标签
- **钢灰发丝描边** `#1E293B` — 1px 精密遥测框线分隔、水平网格细线与磨砂提示卡边框

## 字体排版
- **代码徽标、卡片标题与突破标注标签** — Space Grotesk Variable（OFL），字重 500/600/700。请自托管字体文件。
- **副标题文案与 Studio 抽屉控件** — Inter Variable（OFL），字重 400/500/600。请自托管字体文件。
- **滚动 ROI 里程表、价格读数、坐标刻度、时间码与代码片段** — JetBrains Mono Variable（OFL），字重 500/600/700。请自托管字体文件。

## 间距与布局
- 间距系统：全视口锁定零滚动展台（`h-[100dvh] w-screen overflow-hidden flex items-center justify-center p-3 pb-20 sm:p-6`）。画布按所选比例（`16:9`、`1:1`、`9:16`）自适应缩放，确保在 1440x900 桌面端与 390x844 移动端均与右下角控制胶囊保持 >= 72px 底部净空。在 `renderAt()` 内，核心遥测图表卡片在桌面 16:9 下约占 84% 宽 × 78% 高，并在 390px 移动端平滑切换为紧凑比例与充裕内边距（`>= 6%` 卡片宽度），确保顶栏里程表、阻力标签与悬浮里程碑提示卡绝不裁切或碰撞。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 程序化高清 HTML5 Canvas 2D 精密金融科技遥测画面：倒角微光黑曜图表卡片、配等宽 Y 轴刻度的精细坐标网格、多层辉光翠绿样条净值曲线与纵向渐变填充、带点亮突破徽标的虚线水平阻力线、交叉节点双重同心冲击波环、带细引线的弹簧磨砂里程碑提示卡、含确定性微星火的流光彗尾光头以及实时滚动等宽 ROI 里程表，零外部图片。

## 形状与圆角
- 圆角规范：20px 精密金融科技遥测卡片配 1px 泛光边缘高光，10px 磨砂悬浮里程碑提示卡，9999px 突破状态徽标与右下角暗色磨砂控制胶囊，16px Studio 向上弹层抽屉。（规范档位：`full`）

## 动效语言
- 确定性 60fps renderAt(ctx, width, height, tSeconds, config) 无缝 6.0 秒循环并挂载至 window.__VF_RENDER_AT__(t)。实时加载自 t = 0.65s 平滑起播，确保访客与自动截帧开屏即见流光翠绿净值曲线向虚线阻力位昂扬攀升，伴随活跃彗尾光晕与实时滚动 ROI 数字（绝无空白、暗黑或空荡开场帧！）。启用 prefers-reduced-motion 时静态定格于 t = 2.85s（完整突破主视构图）。
- 阶段 1（t = 0.00s 至 0.95s — 高速逼近）：在 t = 0.00s 时遥测外框、网格线、阻力阈值、顶栏代码/里程表及前 42% 的流光翠绿曲线均已清晰就位；0.00s-0.95s 期间曲线沿横轴自 42% 平滑攀升至 66%，彗尾光头炽亮且实时 ROI 读数持续上行。
- 阶段 2（t = 0.95s 至 1.55s — 阻力突破瞬间）：在 t = 1.05s 净值曲线果断向上击穿水平虚线阻力位；交叉节点绽放双重同心扩散冲击波环（`radius 8px -> 54px`，透明度平滑衰减至 0），阻力线由琥珀色点亮为电光翠绿并亮起利落的「BREAKOUT」状态胶囊，同时在用户已解除静音时触发轻盈 Web Audio 上行泛音。
- 阶段 3（t = 1.55s 至 4.65s — 抛物线拉升与里程碑提示）：曲线在上行通道中顺滑冲向 100% 进度，两枚紧凑磨砂玻璃里程碑提示卡（约 74% x 处的「MOMENTUM +64%」与约 92% x 处的「PEAK [GAIN_TARGET]」）按弹簧缓动（`cubic-bezier(0.22, 1, 0.36, 1)`）利落弹出，并经像素边界钳制避免彼此或与顶栏/卡片边缘重叠；14 颗确定性径向星火粒子自流光彗尾飘散，等宽 ROI 里程表平滑锁定至 [GAIN_TARGET] 与 [PRICE_TARGET]。
- 阶段 4（t = 4.65s 至 6.00s — 峰值流光与无缝复位扫描）：高光保持突破全景至 t = 5.35s，辅以沿曲线游走的柔光波纹与脉冲终点信标；随后在 t = 5.35s-6.00s 间以半透明荧光扫描光幕平滑衔接回 t = 6.00s === 0.00s 的 42% 上行入场态，全程无黑屏或空白断层。

## 品牌语气
高能精密暗黑金融科技：黑曜玻璃面板、发丝级遥测坐标网格、电光翠绿动能光晕、清晰等宽数字排版与机构级干练动势。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/stock-portfolio-green-breakout-fx · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
