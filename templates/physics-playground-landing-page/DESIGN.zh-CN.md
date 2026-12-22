---
name: "物理游乐场落地页"
name_en: "Physics Playground Landing Page"
colors:
  paper: "#FBF6EC"
  paper_deep: "#F3EADA"
  card: "#FFFDF8"
  ink: "#1A1714"
  ink_soft: "#5B544B"
  rule: "#E4D9C6"
  tomato: "#FF5A36"
  butter: "#FFC93C"
  mint: "#34D399"
  sky: "#4D8DFF"
  grape: "#A77BFF"
  tomato_tint: "#FFE1D8"
  butter_tint: "#FFF1C7"
  mint_tint: "#D5F6E9"
  sky_tint: "#DCE8FF"
  grape_tint: "#ECE3FF"
typography:
  display_letter_blocks_section_headings_prices_wordmark: { family: "Bricolage Grotesque Variable", weights: [600, 700, 800] }
  text_body_copy_buttons_nav_faq: { family: "Figtree Variable", weights: [400, 500, 600, 700] }
  mono_chip_labels_like_frame_12_code_tags_in_vignettes_eyebrow_labels: { family: "JetBrains Mono", weights: [500] }
spacing: "8px 基础单位。容器最大宽度 1200px，左右内边距 24px（640px 以下为 16px）。各区块桌面端上下内边距 112px，移动端 72px。卡片间距 24px（移动端 16px）。区块标题组合：眉标（等宽 13px 大写，字距 0.08em，ink-soft）位于 h2 上方 12px；h2 采用 Bricolage 800，桌面端 56px/1.0、移动端 36px/1.05，字距 -0.02em；下方 16px 接 18px Figtree 引言段落（最大宽 560px，ink-soft）。"
radius: "通体圆润饱满：字母积木块 18px（移动端 10px），芯片与按钮为 999px 胶囊（方形芯片除外为 14px），卡片 24px，首屏竞技场外框 28px，注册面板 32px，输入框 999px。所有带框元素统一采用 3px ink 描边。"
---

# 物理游乐场落地页 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **暖纸白 paper** `#FBF6EC` — 页面背景与竞技场背景（温润米白画布）
- **深暖纸 paper-deep** `#F3EADA` — 交替区块背景（特性区、FAQ）、输入框底色
- **卡片白 card** `#FFFDF8` — 卡片与白色芯片填充色
- **浓墨黑 ink** `#1A1714` — 全部 3px 描边、硬朗偏移阴影、标题与正文文字、页脚背景
- **柔墨灰 ink-soft** `#5B544B` — 次级文案、说明文字、元信息标签
- **细隔线 rule** `#E4D9C6` — 卡片与 FAQ 内部细分隔线
- **番茄红 tomato** `#FF5A36` — 主糖果色：主按钮、分享芯片、字母轮播首色
- **黄油黄 butter** `#FFC93C` — 糖果色：跑马灯横带、主推方案卡片、注册横幅背景
- **薄荷绿 mint** `#34D399` — 糖果色：开关轨道、成功态、批注芯片
- **天空蓝 sky** `#4D8DFF` — 糖果色：光标标签、链接悬停色、字母轮播色
- **葡萄紫 grape** `#A77BFF` — 糖果色：第二枚光标标签、徽章、字母轮播色
- **番茄浅底 tomato-tint** `#FFE1D8` — 番茄色系特性卡片的物理剧场底色
- **黄油浅底 butter-tint** `#FFF1C7` — 黄油色系卡片的物理剧场底色
- **薄荷浅底 mint-tint** `#D5F6E9` — 薄荷色系卡片的物理剧场底色
- **天空浅底 sky-tint** `#DCE8FF` — 天空色系卡片的物理剧场底色
- **葡萄浅底 grape-tint** `#ECE3FF` — 葡萄色系卡片的物理剧场底色

## 字体排版
- **展示字体：字母积木块、区块标题、价格数字、品牌字标** — Bricolage Grotesque Variable（OFL），字重 600/700/800。请自托管字体文件。
- **正文字体：正文文案、按钮、导航、FAQ** — Figtree Variable（OFL），字重 400/500/600/700。请自托管字体文件。
- **等宽字体：如 'Frame 12' 的芯片标签、剧场代码标签、眉标** — JetBrains Mono（OFL），字重 500。请自托管字体文件。

## 间距与圆角
- 间距：8px 基础单位。容器最大宽度 1200px，左右内边距 24px（640px 以下为 16px）。各区块桌面端上下内边距 112px，移动端 72px。卡片间距 24px（移动端 16px）。区块标题组合：眉标（等宽 13px 大写，字距 0.08em，ink-soft）位于 h2 上方 12px；h2 采用 Bricolage 800，桌面端 56px/1.0、移动端 36px/1.05，字距 -0.02em；下方 16px 接 18px Figtree 引言段落（最大宽 560px，ink-soft）。
- 圆角：通体圆润饱满：字母积木块 18px（移动端 10px），芯片与按钮为 999px 胶囊（方形芯片除外为 14px），卡片 24px，首屏竞技场外框 28px，注册面板 32px，输入框 999px。所有带框元素统一采用 3px ink 描边。

## 动效语言
- 首屏坠落：字母按阅读顺序间隔 90 ms 依次生成，出生高度 y = -140 至 -620 px，带 +/-0.15 rad 随机倾角；末字生成后再隔 70 ms 在随机 x 生成芯片；全部坠落、弹跳与落稳由物理引擎驱动，而非 CSS。
- 贴纸按压感按钮：悬停 translate(-2px,-2px) 且阴影由 4px 增至 6px（120ms ease-out）；按下 translate(2px,2px) 且阴影归零（60ms）。
- 被抓取刚体抬起：按住时内部包裹层缩放至 1.06、阴影偏移 10px；松手后以 180ms cubic-bezier(.34,1.56,.64,1) 回弹至 1.0 与 6px。
- 跑马灯横带每 40 s 向左无缝循环滚动，悬停时暂停。
- 区块标题与卡片 20% 进入视口时弹出：由 translateY(24px) scale(0.96) opacity 0 落回原位（520ms cubic-bezier(.34,1.56,.64,1)），卡片错峰 70ms；由 IntersectionObserver 单次触发。
- 特性物理剧场在卡片入视口时落下物件并循环：全休眠且无交互满 5 s 后，物件 200ms 缩至 0 并重落。
- 定价切换滑块 260ms 过冲缓动滑动；价格数字 250ms 纵向滚动切换（旧值上滑出、新值下入）。
- 评价卡片静置带微倾角（-2deg、1.5deg、-1deg），悬停 200ms 摆正至 0deg 并上移 translateY(-4px)。
- prefers-reduced-motion：禁用坠落、倾斜、摇一摇、空闲循环、跑马灯、弹出与数字滚动。首屏与剧场物件以预落稳构图呈现，拖拽仍可用并在正常重力下落稳。

## 视觉与图像风格
首屏视觉锚点即带边框的物理竞技场本身：虚构画布应用模拟界面（点阵网格、迷你工具栏、粗描边硬阴影的糖果字母块与 UI 芯片），绝非平淡背景纯排版。所有芯片、剧场物件、图标与装饰由 HTML/CSS 与 Lucide 绘制，无真实设计工具截图。仅有的三张位图为虚构人物的同系列 AI 扁平矢量插画头像（无描边、无五官、暖米白底配柔彩斑块），裁为 64px 圆形配 3px ink 边框。

## 品牌语气
温暖、机智且务实。短句、具体数字、杜绝空洞热词。视觉呈现贴纸般的触感：饱满圆角积木块、粗犷近黑描边、硬朗偏移阴影、暖米白画布上的糖果色块，以及弹跳明快却不杂乱的动效。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/physics-playground-landing-page · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
