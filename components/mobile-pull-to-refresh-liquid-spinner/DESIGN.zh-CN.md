---
name: "移动端下拉刷新液态水滴加载器"
name_en: "Mobile Pull-to-Refresh Liquid Spinner"
rounded: "full"
colors:
  pure_studio_canvas: "#FFFFFF"
  frosted_glass_feed_surface: "#F8FAFC"
  crisp_card_porcelain: "#FFFFFF"
  deep_slate_ink: "#0F172A"
  calibrated_slate_muted: "#64748B"
  liquid_cobalt_core: "#2563EB"
  optical_cyan_glint: "#0EA5E9"
  detent_armed_emerald: "#10B981"
  architectural_hairline_rim: "#E2E8F0"
typography:
  feed_header_title_card_titles_trigger_pull_action_pill_and_controls_code_drawer_headings: { family: "Plus Jakarta Sans", weights: [500, 600, 700] }
  tabular_pull_depth_readout_e_g_66_84_px_tension_percentage_badge_relative_feed_timestamps_and_copyable_tsx_code_viewer: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "全视口 100dvh 弹性居中画廊舞台，移动端四周保留至少 24px 呼吸边距，1440x900 桌面端保留充裕展陈留白；独立移动端信息流组件固定 max-w-[380px] w-full，顶栏内边距 20px，卡片纵向间距 12px。"
radius: "外层悬浮玻璃信息流外壳 32px，内部动态卡片 20px，「触发下拉」按钮、状态徽标与右下角折叠「参数与代码」胶囊均为 9999px 全圆角。"
---

# 移动端下拉刷新液态水滴加载器 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **纯白画廊舞台** `#FFFFFF` — 默认零外围干扰的全视口极简纯白画布（可在右下角折叠控制浮层中切换为黑曜石 #07090E）
- **磨砂玻璃表层** `#F8FAFC` — 半透明磨砂玻璃移动端信息流外壳与内凹液态蓄水腔体，带细腻顶部内高光边
- **瓷白卡片表面** `#FFFFFF` — 独立交互式移动端动态卡片，配多层柔和悬浮阴影与 1px 细描边
- **深板岩墨色** `#0F172A` — 核心顶栏标题、卡片主标题与高对比数值读数（白底达 WCAG AAA）
- **校准灰蓝次色** `#64748B` — 相对时间戳（「刚刚」「3 分钟前」）、轻量化拖拽引导文案与次级卡片摘要
- **液态钴蓝核心** `#2563EB` — SVG 液态融球水滴主体、粘连弯月液桥与「触发下拉」高亮主色（由 [ACCENT_HEX] 驱动）
- **光学青碧高光** `#0EA5E9` — 流体次级渐变色瓣、水滴镜面边缘反光与旋转精密圆环尾迹
- **阈值就绪翠绿** `#10B981` — 越过下拉阈值时的就绪脉冲光环、刻度锁定高亮与「已同步」完成对勾迸发
- **建筑细线边框** `#E2E8F0` — 1px 玻璃容器轮廓线、内凹下拉刻度尺标线与内部分割线

## 字体排版
- **信息流顶栏标题、卡片标题、「触发下拉」胶囊按钮及「控制/代码」抽屉标题** — Plus Jakarta Sans（OFL），字重 500/600/700。请自托管字体文件。
- **等宽下拉深度读数（如 66 / 84 px）、张力百分比徽标、相对时间戳与可复制 TSX 代码查看器** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：全视口 100dvh 弹性居中画廊舞台，移动端四周保留至少 24px 呼吸边距，1440x900 桌面端保留充裕展陈留白；独立移动端信息流组件固定 max-w-[380px] w-full，顶栏内边距 20px，卡片纵向间距 12px。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码绘制的 SVG 粘连液态融球、镜面高光弧线、校准细线下拉刻度标尺、虚构作者极简几何字母头像与 lucide-react 图标。零外部位图下载或图库照片。

## 形状与圆角
- 圆角规范：外层悬浮玻璃信息流外壳 32px，内部动态卡片 20px，「触发下拉」按钮、状态徽标与右下角折叠「参数与代码」胶囊均为 9999px 全圆角。（规范档位：`full`）

## 动效语言
- 实时橡皮筋阻尼拖拽曲线（y = maxPull * (1 - exp(-dy / resistance))），将指针或触控的纵向位移直接映射为液态蓄水区展开与 SVG 粘连液颈拉长
- SVG 粘连融球液桥将顶栏弯月面与下坠钴青液滴融为一体，随下拉进度动态收细颈部并在 [PULL_THRESHOLD]px 处干脆断开
- 基于弹簧阻尼方程的松手回弹编排（可在控制浮层中调节刚度与阻尼），将脱离的水滴变形为 28px 双弧精密旋转环，再弹出翠绿对勾并将新动态卡片滑入首位
- 首屏标志性悬垂展示态：初始加载即让液态水滴优雅悬停于 76% 拉力张力处（伴随微幅张力呼吸摆动），首帧即可清晰呈现弹性液桥与刻度尺，用户首次拖拽或点击后无缝进入完整交互

## 品牌语气
光学磨砂玻璃的通透质感结合工业级精密触觉反馈：洁净瓷白画廊底面、钴蓝青碧液态镜面高光、清脆橡皮筋弹簧阻尼与克制凝练的工程美学。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/mobile-pull-to-refresh-liquid-spinner · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
