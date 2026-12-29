---
name: "移动端弹性液滴下拉刷新顶栏"
name_en: "Mobile Pull-to-Refresh Elastic Header"
rounded: "full"
colors:
  studio_daylight_canvas: "#F5F6F8"
  porcelain_card_surface: "#FFFFFF"
  tonal_neutral_well: "#F1F5F9"
  electric_cobalt_liquid: "#2563EB"
  indigo_liquid_depth: "#4F46E5"
  emerald_burst: "#10B981"
  warm_amber_tag: "#D97706"
  slate_ink: "#0F172A"
  muted_slate: "#64748B"
typography:
  ui_headings_feed_copy: { family: "Plus Jakarta Sans Variable", weights: [500, 600, 700] }
  metrics_code_drawer: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "视口铺满 100svh 纯净 #F5F6F8 画布，居中 Flex 布局配 12px 水平安全内边距（px-3），确保最大宽 366px 紧凑卡片在 390px 移动端实现 0px 水平溢出。卡片内边距 16px、顶栏高 52px，弹性 SVG 液室高度在 0px（静止）、58px（首屏预览态）至 132px（峰值拉伸）间动态变化，4 条动态以 10px 间距排列。"
radius: "紧凑动态卡片 28px（rounded-[28px]），动态条目行 18px（rounded-[18px]），模拟下拉胶囊按钮 9999px，状态标签胶囊 9999px，右下角悬浮控制栏 9999px，折叠抽屉卡片 20px。"
---

# 移动端弹性液滴下拉刷新顶栏 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **工作室日光画布** `#F5F6F8` — 覆盖全视口的纯净统一零外围装饰舞台背景
- **瓷白卡片表面** `#FFFFFF` — 紧凑圆角移动端动态卡片主体与利落内部条目容器
- **柔和中性凹槽** `#F1F5F9` — 动态行内的柔和徽章底托、色调胶囊与拖拽提示轨道背景
- **电光钴蓝液滴** `#2563EB` — 拉伸中的 SVG 弹性液面顶冠与液滴圆球主色（[LIQUID_HEX]）
- **深邃靛蓝液底** `#4F46E5` — 钴蓝 SVG 液滴底部渐变色标，增加通透光学体积感
- **翡翠爆散绿** `#10B981` — 刷新完成对勾爆散形变态、径向成功微粒与最新同步强调色
- **暖琥珀标签** `#D97706` — 设计评审类动态条目上的细腻分类圆点，平衡色调韵律
- **石板墨黑** `#0F172A` — 卡片顶栏主标题、动态主文案与高对比度抽屉控件
- **柔和石板灰** `#64748B` — 次级条目副文案、相对时间标记与克制下拉提示字

## 字体排版
- **界面标题与动态文案** — Plus Jakarta Sans Variable（OFL），字重 500/600/700。请自托管字体文件。
- **数据指标与代码抽屉** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与布局
- 间距系统：视口铺满 100svh 纯净 #F5F6F8 画布，居中 Flex 布局配 12px 水平安全内边距（px-3），确保最大宽 366px 紧凑卡片在 390px 移动端实现 0px 水平溢出。卡片内边距 16px、顶栏高 52px，弹性 SVG 液室高度在 0px（静止）、58px（首屏预览态）至 132px（峰值拉伸）间动态变化，4 条动态以 10px 间距排列。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 矢量 SVG 弹性流体几何配合细腻镜面高光渐变、基于 Lucide 图标与柔色调方圆底托的分类图标徽章，以及克制的环境投影。零照片、零远程资源、零仿真手机外壳。

## 形状与圆角
- 圆角规范：紧凑动态卡片 28px（rounded-[28px]），动态条目行 18px（rounded-[18px]），模拟下拉胶囊按钮 9999px，状态标签胶囊 9999px，右下角悬浮控制栏 9999px，折叠抽屉卡片 20px。（规范档位：`full`）

## 动效语言
- 对数橡皮筋拖拽阻尼：pullY = 132 * (1 - Math.exp(-rawDragY / resistance))，阻力系数随弹性预设切换（紧绷 130 / 流动 175 / 粘弹 225），松手触发阈值 pullY >= 82px。
- 参数化 SVG 弹性液滴：顶部三次贝塞尔液冠平滑收束为有机沙漏液颈，连接卡片顶边与居中 38px 钴蓝液滴球，球内箭头随拉伸逼近阈值旋转 180deg。
- 扯断分离与阻尼回弹：超过阈值松手后液滴脱离进入 720ms 旋转圆弧加载态，顶部钴蓝液冠以双周期阻尼谐振波纹回弹归位。
- 翡翠绿对勾爆散：加载器在 220ms 内形变为 #10B981 翡翠圆章，伴随 stroke-dashoffset 绘出的对勾与 8 颗径向火花微粒，停留 520ms 后收回并伴随新条目带微光滑入首位。
- 开启 prefers-reduced-motion: reduce 时停用待机呼吸微振与径向微粒，保留清晰线性的拖拽、刷新与新条目插入过渡。

## 品牌语气
富于表现力的色调工艺、通透明澈的日光精度、灵动且克制的物理弹性。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/mobile-pull-to-refresh-elastic-header · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
