---
name: "液态玻璃产品页"
name_en: "Liquid Glass Product Page"
colors:
  paper: "#f2f0eb"
  paper_deep: "#e8e5de"
  ink: "#141417"
  graphite: "#2b2b31"
  muted: "#6f6d69"
  line: "rgba(20,20,23,0.14)"
  glass_fill: "linear-gradient(135deg, rgba(255,255,255,0.34), rgba(255,255,255,0.12))"
  glass_rim: "rgba(255,255,255,0.62)"
  iris_peach: "#ffb8a3"
  iris_blue: "#b9c8ff"
  iris_mint: "#c9f2dc"
typography:
  display_headlines_wordmark_big_numerals_prices: { family: "Newsreader Variable (opsz axis, roman + italic)", weights: [300, 400] }
  text_body_buttons_nav: { family: "Geist Variable", weights: [400, 500] }
  mono_eyebrows_spec_labels_counters_chips: { family: "Geist Mono Variable", weights: [400] }
spacing: "8px 基准单位。容器最大宽度 1280px，两侧留白 clamp(16px, 3.2vw, 48px)。区块上下内边距 clamp(96px, 14vh, 168px)。H1 clamp(56px, 8.2vw, 132px) Newsreader 300，行高 0.92，字距 -0.03em。H2 clamp(44px, 6vw, 104px) Newsreader 300，行高 0.95，字距 -0.025em。每条标题中的斜体强调短语均采用 Newsreader 300 italic。正文 Geist 400 16px / 1.6（768px 以下为 15px）。眉标 Geist Mono 400 11px 大写，字距 0.16em，沉静灰（Muted），前置一条 28px × 1px、60% 不透明度的 currentColor 细横线，间距 12px。"
radius: "大型玻璃面板 32px，卡片与图片砖块 24px，芯片、按钮、分段控件及导航栏全圆角（999px），放大镜为正圆。主按钮为高 44px 的胶囊形态，内边距 0 22px，Geist 500 13px。"
---

# 液态玻璃产品页 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **暖纸白（Paper）** `#f2f0eb` — 页面背景、加载器背景、墨黑按钮上的浅色文字
- **深纸米（Paper Deep）** `#e8e5de` — 交替区块背景（媒体评语、FAQ）、图片加载占位底色
- **炭墨黑（Ink）** `#141417` — 主标题、玻璃表面正文、主要胶囊按钮、细线填充、自定义光标圆点
- **石墨灰（Graphite）** `#2b2b31` — 主按钮悬停底色
- **沉静灰（Muted）** `#6f6d69` — 暖纸白背景上的正文、眉标、规格标签与图注
- **细线灰（Line）** `rgba(20,20,23,0.14)` — 极细分割线、规格行边框、幽灵按钮边框与 FAQ 分隔线
- **玻璃填充（Glass Fill）** `linear-gradient(135deg, rgba(255,255,255,0.34), rgba(255,255,255,0.12))` — 所有 .glass 玻璃表面的背景填充
- **玻璃亮边（Glass Rim）** `rgba(255,255,255,0.62)` — 玻璃表面的 1px 边框与顶部内高光
- **虹彩桃（Iris Peach）** `#ffb8a3` — 色散微光，仅用于圆锥渐变玻璃亮边内部
- **虹彩蓝（Iris Blue）** `#b9c8ff` — 色散微光，仅用于圆锥渐变玻璃亮边内部
- **虹彩薄荷（Iris Mint）** `#c9f2dc` — 色散微光，仅用于圆锥渐变玻璃亮边内部

## 字体排版
- **展示字体（主标题、文字标识、大号数字、价格）** — Newsreader Variable (opsz axis, roman + italic)（OFL），字重 300/400。请自托管字体文件。
- **正文字体（正文、按钮、导航）** — Geist Variable（OFL），字重 400/500。请自托管字体文件。
- **等宽字体（眉标、规格标签、计数器、徽章芯片）** — Geist Mono Variable（OFL），字重 400。请自托管字体文件。

## 间距与圆角
- 间距：8px 基准单位。容器最大宽度 1280px，两侧留白 clamp(16px, 3.2vw, 48px)。区块上下内边距 clamp(96px, 14vh, 168px)。H1 clamp(56px, 8.2vw, 132px) Newsreader 300，行高 0.92，字距 -0.03em。H2 clamp(44px, 6vw, 104px) Newsreader 300，行高 0.95，字距 -0.025em。每条标题中的斜体强调短语均采用 Newsreader 300 italic。正文 Geist 400 16px / 1.6（768px 以下为 15px）。眉标 Geist Mono 400 11px 大写，字距 0.16em，沉静灰（Muted），前置一条 28px × 1px、60% 不透明度的 currentColor 细横线，间距 12px。
- 圆角：大型玻璃面板 32px，卡片与图片砖块 24px，芯片、按钮、分段控件及导航栏全圆角（999px），放大镜为正圆。主按钮为高 44px 的胶囊形态，内边距 0 22px，Geist 500 13px。

## 动效语言
- 缓动曲线：--ease-out cubic-bezier(0.16, 1, 0.3, 1) 用于入场浮现与回弹；--ease-io cubic-bezier(0.77, 0, 0.18, 1) 用于加载器退场与面板切换。
- 浮现入场：带 data-rise 标记的元素初始为 opacity 0 与 translateY(24px)，当进入视口 20% 时通过 Motion whileInView 单次触发，经 900ms --ease-out 平滑复位。同级元素通过 CSS 变量 --i 按 80ms 交错延迟。
- 标题拆分入场：所有 H1/H2 按词拆分，每段包裹在 overflow-hidden inline-block 中，以 50ms 交错延迟在 1000ms --ease-out 内从 translateY(105%) 升至 0。
- 玻璃镜面反光：全局仅注册一个经 requestAnimationFrame 节流的 window pointermove 监听器，向每个可见 .glass 元素写入 --mx 与 --my（光标相对该元素的百分比坐标）及 --rim（从元素中心指向光标的角度）。镜面高光与最亮光边始终朝向光标；元素距光标超过 600px 时在 600ms 内缓回 --mx 30%、--my 0%、--rim -45deg。
- 磁吸按钮：带 data-magnetic 标记的元素在指针进入其边界 24px 范围内时，借助 Motion 弹簧（stiffness 220，damping 18）向指针方向微移最多 6px；离开后弹性复位。
- 自定义光标（仅限 pointer: fine 设备）：一颗精确跟随的 8px 炭墨黑圆点与一圈 40px 细环（1px、35% 透明度 Ink，以 stiffness 300、damping 28 弹簧跟随）。悬停在 data-cursor='Label' 元素上时圆环放大至 92px、化为 .glass 圆盘并以 Geist Mono 10px 大写显示标签。除输入框外隐藏系统默认光标（html cursor: none）。
- 减弱动态效果（prefers-reduced-motion: reduce）：跳过加载计数（200ms 后直接淡出），取消标题拆分，所有浮现入场改为 200ms 纯淡入，禁用视差、放大镜、磁吸位移与热点脉冲，镜面高光锁定于静止位，产品故事章节仅用透明度交叉淡入切换且产品图保持静止。

## 视觉与图像风格
真实温暖柔和的产品、材质与居家场景摄影，一律全幅展示或置于 24px 圆角图块中，绝不添加投影。六张产品照片为本模板专拍并由模板作者托管；另配三张 CC0 摄影作品（穿透玻璃的焦散光、棱镜光谱、洒在白面上的窗光）丰富材质叙事。照片之上的所有 UI 控件皆为玻璃材质。其余元素（favicon、立面工程图、图标、热点标记）均以 SVG 绘制或取自 lucide-react。禁止插画、渐变光斑或 3D 场景。

## 品牌语气
克制、精准且富有触感，宛如匠人器物目录。短句为主，用真实数字说话，杜绝空洞营销词（如革命性、颠覆性、划时代、释放潜能等）。每条主标题含有一处斜体强调短语。

---
灵感来源：Aether One — Liquid Glass (Opus 5.5 showcase by Miler)（作者 @ohmiler） — https://ohmiler.github.io/opus-5.5/liquid-glass-landing/
— VibeFather 原创提示词 · https://vibefather.ai/t/liquid-glass-product-page · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
