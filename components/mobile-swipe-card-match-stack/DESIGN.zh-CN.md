---
name: "移动端物理滑动匹配卡片堆叠"
name_en: "Mobile Swipe Card Match Stack"
rounded: "full"
colors:
  studio_porcelain_canvas: "#F5F7FA"
  frosted_card_glass: "#FFFFFF"
  glass_hairline_slate: "#E2E8F0"
  deep_obsidian_ink: "#0F172A"
  graphite_muted: "#64748B"
  save_emerald: "#10B981"
  skip_coral: "#F43F5E"
  starlight_amber: "#F59E0B"
  coastal_cerulean: "#0EA5E9"
  terracotta_warmth: "#FB7185"
typography:
  card_titles_floating_kinetic_save_skip_star_stamps_and_deck_completion_heading: { family: "Plus Jakarta Sans Variable", weights: [600, 700, 800] }
  location_subtitles_vibe_chips_action_labels_and_stage_controls: { family: "Inter Variable", weights: [400, 500, 600] }
  match_score_percentages_card_stack_index_counters_and_tsx_css_code_snippets: { family: "JetBrains Mono Variable", weights: [500, 600] }
spacing: "全视口居中零装饰明亮工作室舞台（390px 移动端为 min-h-[100dvh] w-full flex flex-col items-center justify-center px-4 py-6，1440px 桌面端为 p-8），严格 0px 水平溢出。居中滑动卡堆整体限宽 w-full max-w-[368px]，自上而下排布紧凑磨砂计数条、344x444px（响应式 w-full h-[436px]）景深层叠卡片区（底部预留 32px 呈现后方景深卡片层次）以及 68px 高磨砂触感操作坞（圆形按钮均不小于 48px）。"
radius: "滑动卡片 28px（rounded-[28px]），磨砂底部信息浮层 20px（rounded-[20px]），动态 SAVE/SKIP/STAR 印章徽章 14px（rounded-[14px]），操作坞外框全胶囊（9999px），动作按钮正圆（9999px），氛围标签全胶囊（9999px），角落 Controls/Code 胶囊全胶囊（9999px）。"
---

# 移动端物理滑动匹配卡片堆叠 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **工作室瓷白底** `#F5F7FA` — 纯净明亮的零装饰工作室舞台画布，鲜明衬托多彩俏皮的滑动卡片堆叠
- **磨砂卡片纯白** `#FFFFFF` — 利落白色卡片外描框、半透明磨砂底部信息浮层（rgba(255,255,255,0.86)）与悬浮印章胶囊
- **玻璃细钢边** `#E2E8F0` — 1px 磨砂卡片边框、计数胶囊描边与操作坞光晕外缘
- **深邃曜墨字** `#0F172A` — 卡片去处主标、匹配度数字、操作提示与 WCAG AAA 高对比文字
- **石墨静谧灰** `#64748B` — 车程信息、次级氛围标签、卡堆序号遥测与未激活回溯状态
- **收藏翡翠绿** `#10B981` — 右滑 SAVE 悬浮印章、操作坞收藏按钮强调色与已收藏计数圆点
- **跳过珊瑚红** `#F43F5E` — 左滑 SKIP 悬浮印章、珊瑚红跳过按钮与俏皮晚霞点缀
- **星标琥珀金** `#F59E0B` — 上滑 STAR 超级精选悬浮印章、弹性回溯按钮强调色与暖阳卡片高光
- **海岸晴空蓝** `#0EA5E9` — 首卡几何海天建筑插画主色与清凉环境反光
- **暖陶珊瑚粉** `#FB7185` — 精选 SVG 卡片插画中明媚俏皮的珊瑚蜜桃地平线渐变

## 字体排版
- **卡片标题、悬浮动态 SAVE/SKIP/STAR 印章与卡堆完成页主标** — Plus Jakarta Sans Variable（OFL），字重 600/700/800。请自托管字体文件。
- **地点副标题、氛围标签、操作文字与舞台控件** — Inter Variable（OFL），字重 400/500/600。请自托管字体文件。
- **匹配度百分比、卡堆进度计数器与 TSX/CSS 代码片段** — JetBrains Mono Variable（OFL），字重 500/600。请自托管字体文件。

## 间距与布局
- 间距系统：全视口居中零装饰明亮工作室舞台（390px 移动端为 min-h-[100dvh] w-full flex flex-col items-center justify-center px-4 py-6，1440px 桌面端为 p-8），严格 0px 水平溢出。居中滑动卡堆整体限宽 w-full max-w-[368px]，自上而下排布紧凑磨砂计数条、344x444px（响应式 w-full h-[436px]）景深层叠卡片区（底部预留 32px 呈现后方景深卡片层次）以及 68px 高磨砂触感操作坞（圆形按钮均不小于 48px）。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码绘制的 5 幅俏皮现代主义建筑风景 SVG 卡片插画（1：欧泊悬崖玻璃屋，日光珊瑚蜜桃与晴空海岸；2：松岭雪松 A 字木屋，高山琥珀与冷杉绿；3：索利斯赤陶庭院，沙漠陶土与丁香暮色；4：峡湾泊舟木舍，北欧钴蓝与海沫薄荷；5：日石葡萄园阁楼，暖蜜金与深靛蓝），叠加磨砂玻璃信息层，零位图照片、零外部链接。

## 形状与圆角
- 圆角规范：滑动卡片 28px（rounded-[28px]），磨砂底部信息浮层 20px（rounded-[20px]），动态 SAVE/SKIP/STAR 印章徽章 14px（rounded-[14px]），操作坞外框全胶囊（9999px），动作按钮正圆（9999px），氛围标签全胶囊（9999px），角落 Controls/Code 胶囊全胶囊（9999px）。（规范档位：`full`）

## 动效语言
- 拖拽顶层卡片时以 60fps 实时驱动 MotionValue（x、y）；角旋转根据水平位移（-200px..200px -> -18deg..+18deg）并按纵向抓握点加权计算，使捏住卡片下缘拖拽时自然呈现与上缘相反的真实物理倾角
- 动态 SAVE（右）、SKIP（左）与 STAR（上）磨砂印章随指针位移逼近触发阈值（默认水平 105px 或向上 -95px）连续平滑插值透明度（0 -> 1）与弹跳缩放（0.78 -> 1.04）
- 后方两张景深卡片（第 +1 张：scale 0.94 / y +14px / rotate -1.6deg；第 +2 张：scale 0.88 / y +28px / rotate +1.4deg）随前景卡片拖离中心实时顺滑递进放大至 scale 1.0 / y 0px / rotate 0deg
- 确认滑出（或点击操作按钮 / 按下 ArrowLeft、ArrowRight、ArrowUp）时，卡片沿速度向量干脆飞离舞台，同时以轻盈 Motion 弹簧（默认 Playful：stiffness 360、damping 24、mass 0.9）承接下一张卡片跃升至前景
- 点击弹性回溯按钮（或按 Z 键）时，上一张滑出的卡片自退出边缘带利落弹簧过冲倒飞回卡堆顶层，同时回溯箭头逆时针轻旋 -360deg
- 所有拖拽旋转、印章弹显与卡叠递进均严格遵循 prefers-reduced-motion: reduce，降级为利落淡入淡出过渡

## 品牌语气
俏皮磨砂日光感、现代主义海报级饱满色彩、轻盈弹性弹簧物理、直觉手势反馈与轻松愉悦的微交互体验。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/mobile-swipe-card-match-stack · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
