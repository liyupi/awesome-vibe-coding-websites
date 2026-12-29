---
name: "移动端互动表情滑动投票"
name_en: "Mobile Interactive Emoji Slider Poll"
rounded: "full"
colors:
  porcelain_daylight_canvas: "#F5F7FA"
  frosted_optical_glass: "#FFFFFF"
  cool_mist_track_well: "#E6ECF5"
  luminous_berry_magenta: "#FF4D8D"
  radiant_sunset_amber: "#FF9F1C"
  playful_iris_violet: "#7C5CFF"
  daylight_sky_cyan: "#38BDF8"
  deep_slate_ink: "#0F172A"
  soft_graphite_meta: "#5B677D"
typography:
  poll_question_headline_host_badge_intensity_labels_quick_jump_pills_and_drawer_controls: { family: "Plus Jakarta Sans Variable", weights: [500, 600, 700, 800] }
  tabular_intensity_percentage_bubble_crowd_average_readout_vote_tally_and_tsx_code_inspector: { family: "JetBrains Mono", weights: [400, 500, 600, 700] }
spacing: "光学居中的零干扰明亮展台构图（`min-h-screen w-full bg-[#F5F7FA] flex items-center justify-center p-4 pb-20 sm:p-6 overflow-x-hidden`）。独立磨砂玻璃投票卡片宽度为 `w-[min(396px,calc(100vw-32px))]`，内部留白 `p-6`，滑动轨道上下预留充裕垂直空间（`pt-11 pb-8`），确保滑块放大、悬浮读数气泡、径向微星粒子与大众均值标记胶囊在 0% 至 100% 任意位置绝不裁切或碰撞，在 1440x900 桌面端与 390x844 移动端均保证 >=44px 触控面积。"
radius: "带 1px 高光白边的 32px 霜光光学玻璃投票卡片，9999px 发光渐变轨道、圆形表情滑块、悬浮强度气泡、大众均值胶囊与角落浮动控制胶囊，18px Controls/Code 向上弹层。"
---

# 移动端互动表情滑动投票 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **瓷白日光展台** `#F5F7FA` — 纯净统一、零多余元素的全视口明亮展台画布
- **霜光光学玻璃** `#FFFFFF` — 半透明白色玻璃投票卡片本体（bg-white/85 backdrop-blur-xl）、悬浮读数气泡与滑块外环
- **冷雾轨道凹槽** `#E6ECF5` — 未填充滑块内凹轨道槽与克制的未选中快捷胶囊
- **荧光莓果玫红** `#FF4D8D` — 活力滑动轨道渐变核心色、微星爆发粒子点缀与激活态表情高亮
- **炽暖落日琥珀** `#FF9F1C` — 轨道渐变右端高强度暖色锚点与庆祝火花金
- **俏皮鸢尾紫** `#7C5CFF` — 轨道渐变左中段冷色锚点、大众均值标记高亮与柔和玻璃晕光
- **晴空冰青** `#38BDF8` — 清新低强度渐变起点与利落微星青色粒子
- **深岩墨字** `#0F172A` — 高对比度投票提问标题、百分比数字读数与主图标
- **柔雾石墨灰** `#5B677D` — 次级发起方名、投票总数、两端轨道标注与抽屉辅助信息

## 字体排版
- **投票提问标题、主理人徽章、强度标签、快捷预设胶囊与抽屉控件** — Plus Jakarta Sans Variable（OFL），字重 500/600/700/800。请自托管字体文件。
- **等宽强度百分比气泡、大众均值读数、投票人数计数与 TSX 代码检视器** — JetBrains Mono（OFL），字重 400/500/600/700。请自托管字体文件。

## 间距与布局
- 间距系统：光学居中的零干扰明亮展台构图（`min-h-screen w-full bg-[#F5F7FA] flex items-center justify-center p-4 pb-20 sm:p-6 overflow-x-hidden`）。独立磨砂玻璃投票卡片宽度为 `w-[min(396px,calc(100vw-32px))]`，内部留白 `p-6`，滑动轨道上下预留充裕垂直空间（`pt-11 pb-8`），确保滑块放大、悬浮读数气泡、径向微星粒子与大众均值标记胶囊在 0% 至 100% 任意位置绝不裁切或碰撞，在 1440x900 桌面端与 390x844 移动端均保证 >=44px 触控面积。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码绘制的高光 3D 质感矢量 SVG 互动表情（含多层径向渐变、镜面高光斑、动态眉形、高强度星芒双眼与连续形变微笑路径）、程序化 SVG/DOM 微星粒子以及 lucide-react 细线图标，零外部图片与依赖系统字体的位图表情。

## 形状与圆角
- 圆角规范：带 1px 高光白边的 32px 霜光光学玻璃投票卡片，9999px 发光渐变轨道、圆形表情滑块、悬浮强度气泡、大众均值胶囊与角落浮动控制胶囊，18px Controls/Code 向上弹层。（规范档位：`full`）

## 动效语言
- 拖拽指针捕获滑块时以 60fps 丝滑更新轨道填充，高光矢量表情随强度由 1.0x（0%）动态放大至 1.28x（100%，按住时额外提升 +0.08x），并按水平拖动速度在 +/-16deg 范围内顺势倾斜，停顿或松手时弹性回正至 0deg。
- 滑块每跨越 20% 强度区间，矢量 SVG 表情的眼神、眉角、腮红红晕与嘴角曲线在 5 档情绪间丝滑形变，并伴随音高递升的轻脆 Web Audio 气泡音。
- 松手瞬间从滑块中心径向炸开 16 枚缤纷几何微星粒子（圆点、四角星、彩纸胶囊），在 650ms 内伴随重力衰减与透明度渐隐利落散开。
- 松手后即刻触发明亮磨砂的大众均值标记胶囊沿轨道在 420ms cubic-bezier(0.34, 1.45, 0.64, 1) 内弹性滑向重算后的新社群均值，同时参与票数 +1 跳动更新。
- 所有微星爆发、速度倾斜与弹性滑移均遵循 prefers-reduced-motion: reduce，降级为利落即时的视觉反馈。

## 品牌语气
俏皮轻盈的霜光白日光学玻璃质感：清透冷雾展台上的半透明白玻璃光泽、糖果落日渐变轨道、灵动回弹张力与轻快愉悦的交互体验。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/mobile-interactive-emoji-slider-poll · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
