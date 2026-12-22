---
name: "瑞士风格设计机构作品集"
name_en: "Swiss Design Agency Portfolio"
colors:
  paper: "#FFFFFF"
  ink: "#111111"
  signal_red: "#E62314"
  grid_tint: "rgba(230,35,20,0.08)"
typography:
  display_hero_section_headlines_project_titles_numerals_wordmark: { family: "Inter Tight Variable", weights: [500, 700, 800] }
  text_body_copy_nav_lists: { family: "Inter Variable", weights: [400, 500] }
  captions_section_labels_like_02_meta_labels_figure_captions_small_footer_lines: { family: "IBM Plex Mono", weights: [400, 500] }
spacing: "8px 基准单位。区块上下内边距桌面端 160px / 移动端 96px。顶栏桌面高 56px，移动高 48px。项目行桌面高 112px（padding-block 32px），移动端自适应高、上下内边距 20px。字号层级：首屏主标题 clamp(4rem, 14.5vw, 15rem) 字重 800、行高 0.84、字距 -0.045em；区块标题 clamp(2.5rem, 6vw, 6rem) 字重 700、行高 0.9、字距 -0.035em；列表行标题 clamp(1.5rem, 3vw, 2.75rem) 字重 700、字距 -0.02em；案例巨幅编号 clamp(7.5rem, 24vw, 22.5rem) 字重 800、行高 0.8、字距 -0.05em。正文 Inter 桌面 17px/1.45、移动 16px，最大宽 60ch。.caption 为 IBM Plex Mono 500、12px、行高 1.3、大写、字距 0.04em。所有文字一律左对齐、右参差；数字启用 font-variant-numeric: tabular-nums。"
radius: "全局严格为 0。包括按钮、焦点环与图形在内，任何元素均无圆角。"
---

# 瑞士风格设计机构作品集 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **纸白** `#FFFFFF` — 页面背景，以及红黑区块上的反白文字
- **炭墨** `#111111` — 全部正文、1px 极细分割线、黑色区块与联系/页脚背景
- **信号红** `#E62314` — 列表行悬停底色、案例编号、原则色带、几何图形强调色、转场幕布与暗底焦点环
- **网格淡红** `rgba(230,35,20,0.08)` — 仅用于网格叠加层列填充（配 1px rgba(230,35,20,0.35) 列边界线）

## 字体排版
- **展示标题：首屏、区块主标题、项目名、编号与文字徽标** — Inter Tight Variable（OFL），字重 500/700/800。请自托管字体文件。
- **正文：说明文字、导航、列表** — Inter Variable（OFL），字重 400/500。请自托管字体文件。
- **标注说明：如 (02) 的区块标签、元信息标签、图注与页脚小字** — IBM Plex Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：8px 基准单位。区块上下内边距桌面端 160px / 移动端 96px。顶栏桌面高 56px，移动高 48px。项目行桌面高 112px（padding-block 32px），移动端自适应高、上下内边距 20px。字号层级：首屏主标题 clamp(4rem, 14.5vw, 15rem) 字重 800、行高 0.84、字距 -0.045em；区块标题 clamp(2.5rem, 6vw, 6rem) 字重 700、行高 0.9、字距 -0.035em；列表行标题 clamp(1.5rem, 3vw, 2.75rem) 字重 700、字距 -0.02em；案例巨幅编号 clamp(7.5rem, 24vw, 22.5rem) 字重 800、行高 0.8、字距 -0.05em。正文 Inter 桌面 17px/1.45、移动 16px，最大宽 60ch。.caption 为 IBM Plex Mono 500、12px、行高 1.3、大写、字距 0.04em。所有文字一律左对齐、右参差；数字启用 font-variant-numeric: tabular-nums。
- 圆角：全局严格为 0。包括按钮、焦点环与图形在内，任何元素均无圆角。

## 动效语言
- 标题逐行显现：标题以分行数组存储，渲染为 <span class="line" style="display:block;overflow:hidden"><span class="line-inner" style="display:block">…</span></span>。在 html.js 下 .line-inner 初始位于 translateY(105%)。当标题进入视口（Motion inView，amount 0.4，仅一次），每行内层以缓动 [0.22, 1, 0.36, 1] 在 700ms 内过渡到 translateY(0)，错峰 70ms。首屏标题于页面加载 100ms 后触发。
- 细线绘制：带有 data-reveal="rule" 的 1px 炭墨横线初始为 scaleX(0)（transform-origin left），进入视口后以 [0.65, 0, 0.35, 1] 在 600ms 内伸展至 scaleX(1)。项目列表的顶部横线按 60ms 逐行错峰。
- 渐显上浮：带有 data-reveal="fade" 的标注与段落从 opacity 0、translateY(16px) 在进入视口时以 ease-out 500ms 过渡到 opacity 1、0。
- 图形裁切显现：带有 data-reveal="clip" 的艺术图形块在可见度达 25% 时从 clip-path inset(0 0 100% 0) 以 [0.76, 0, 0.24, 1] 在 900ms 内展开至 inset(0 0 0 0)。
- 列表行悬停（指针设备）：背景在 150ms 线性过渡为信号红，全部文字转为纸白，箭头 SVG 在 200ms 内从 0deg 旋转至 -45deg，编号向右平移 8px。:focus-visible 呈现相同状态并额外叠加内缩 -2px 的 2px 炭墨外框。
- 跨文档页面转场（首页 ↔ 案例页、案例页 → 下一案例）：启用 @view-transition { navigation: auto; }。被点击链接内的 [data-vt=num] 与 [data-vt=title] 元素获得 view-transition-name proj-num 与 proj-title；案例首屏的编号与标题带有相同名称，从而实现形变衔接。::view-transition 背景设为 #E62314，使页面切换间隙露出整片信号红。::view-transition-old(root) 在 250ms ease 内淡出；::view-transition-new(root) 延迟 150ms 后在 600ms cubic-bezier(0.65,0,0.35,1) 内从 clip-path inset(100% 0 0 0) 展开至 inset(0)。::view-transition-group(proj-num) 与 (proj-title) 均在 600ms cubic-bezier(0.65,0,0.35,1) 内过渡，其新旧图像采用 height:100%; width:auto; object-position:left top，旧图在前 40% 淡出、新图在 30% 至 100% 淡入。
- 降级红色幕布转场（当 'onpageswap' in window 为 false 时）：固定 #wipe 容器（inset 0、背景 #E62314、z-index 100、pointer-events none、clip-path inset(100% 0 0 0)）。点击带 data-transition 的站内链接时先 preventDefault，写入 sessionStorage 'gridline:wipe' = '1'，用 Motion 将幕布在 420ms、[0.76, 0, 0.24, 1] 内拉升至 inset(0 0 0 0)，随后跳转 location.href。新页面加载时若检测到该标记，则从 inset(0) 出发以同缓动在 480ms 内收起至 inset(0 0 100% 0)，完成后清除标记。
- 网格叠加层切换：不透明度在 0 ↔ 1 间以 200ms 渐隐渐显。
- prefers-reduced-motion: reduce：跳过全部入场动画（元素直接以终态呈现），在媒体查询中设置 @view-transition { navigation: none; }，禁用幕布转场，并取消悬停时的旋转与位移（仅保留换色反馈）。不使用平滑滚动库或滚动劫持；锚点跳转仅使用原生 CSS scroll-behavior: smooth，并在减少动态偏好下关闭。

## 视觉与图像风格
不含照片、不含人物。全部视觉均为 src/art.ts 生成的扁平几何 SVG 构图，仅由纸白、炭墨与信号红构成：在 1200×800 viewBox 内以 100 单位为模数的 12×8 网格上排列条块、圆形、圆环、扇弧、点阵与巨幅字母。无细于 8 单位的描边，无渐变、无阴影、无纹理。箭头为内联 SVG 折线（描边 2px、方头端点、currentColor）。变体 a：纸白背景、炭墨元素、单处红色点缀；变体 b：信号红背景、纸白与炭墨元素；变体 c：炭墨背景、纸白元素、单处红色点缀。

## 品牌语气
精准、冷静、笃定且实事求是。使用简短陈述句，用数字替代形容词，不用感叹号，不使用夸大的营销最高级措辞。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/swiss-design-agency-portfolio · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
