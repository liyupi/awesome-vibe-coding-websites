---
name: "鸡尾酒吧网站"
name_en: "Cocktail Bar Website"
colors:
  noir: "#12100D"
  coal: "#1C1915"
  candle: "#262019"
  amberglow: "#E0A458"
  bone: "#EDE6D8"
  ash: "#9C9184"
  brass: "#B08A4F"
  rule: "#322C24"
typography:
  display_h1_h2_drink_names_prices_the_wordmark_event_nights_oswald_tall_condensed_letterspaced: { family: "Oswald", weights: [400, 600] }
  text_and_ui_body_eyebrows_buttons_forms_captions_tabular_numerals_for_prices_and_hours: { family: "Karla", weights: [400, 600, 700] }
spacing: "采用 8px 基础单位。容器最大宽度 1140px 居中，左右内边距桌面端 48px、平板端 32px、640px 以下 20px。12 栏网格，栏间距 24px。区块上下内边距桌面端 104px、1024px 以下 76px、640px 以下 60px——让暗调空间缓缓呼吸。字号阶梯：H1 clamp(48px, 7.5vw, 104px) Oswald 600 大写 letter-spacing 0.02em、行高 0.96；H2 clamp(30px, 4vw, 52px) Oswald 600 大写；酒名 Oswald 400 21px；价格 Oswald 600 18px 琥珀光等宽数字；导语 Karla 400 17.5px / 1.7 骨瓷白 88%；正文 15.5px / 1.7（最大行宽 62ch）；眉标 Karla 700 11px 大写 letter-spacing 0.26em 烟灰；图注 12.5px 烟灰。按钮：高 52px，Karla 700 13.5px 大写 letter-spacing 0.1em。订座主 CTA：琥珀光填充、曜夜黑文字。次按钮：1px 骨瓷白/35% 边框、骨瓷白文字。输入框：高 50px，烛影棕填充，1px 暗线褐边框，骨瓷白文字，聚焦时切换为琥珀光边框。全站焦点环统一为 2px 琥珀光外轮廓加 3px 偏移。"
radius: "卡片、按钮、输入框、筹码与照片统一 4px——深沉而利落。仅胶囊标签、烛光圆点与人数步进器按钮使用 999px。"
---

# 鸡尾酒吧网站 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **曜夜黑** `#12100D` — 两个页面的主背景色。
- **炭煤灰** `#1C1915` — 交替区块背景、卡片、酒单底槽与悬停填充。
- **烛影棕** `#262019` — 照片叠层（以 rgba(38,32,25,x) 形式使用）、输入框填充与筹码标签。
- **琥珀光** `#E0A458` — 唯一主强调色：价格、订座 CTA、选中筹码、烛光圆点、焦点环与黄铜细线。
- **骨瓷白** `#EDE6D8` — 主要文字：标题、正文与酒品名称。
- **烟灰** `#9C9184` — 次要文字、图注、眉标与不可用状态。
- **黄铜金** `#B08A4F` — 沉静的辅助色：区块分隔线、分组标签、小型大写细节与星标填充。
- **暗线褐** `#322C24` — 1px 细分割线、卡片边框、输入框边框与酒单隔线。

## 字体排版
- **展示字体：H1、H2、酒品名、价格、字标与主题之夜——修长窄体 Oswald，舒展字距** — Oswald（OFL），字重 400/600。请自托管字体文件。
- **正文与界面字体：正文、眉标、按钮、表单与图注；价格与营业时间采用等宽数字** — Karla（OFL），字重 400/600/700。请自托管字体文件。

## 间距与圆角
- 间距：采用 8px 基础单位。容器最大宽度 1140px 居中，左右内边距桌面端 48px、平板端 32px、640px 以下 20px。12 栏网格，栏间距 24px。区块上下内边距桌面端 104px、1024px 以下 76px、640px 以下 60px——让暗调空间缓缓呼吸。字号阶梯：H1 clamp(48px, 7.5vw, 104px) Oswald 600 大写 letter-spacing 0.02em、行高 0.96；H2 clamp(30px, 4vw, 52px) Oswald 600 大写；酒名 Oswald 400 21px；价格 Oswald 600 18px 琥珀光等宽数字；导语 Karla 400 17.5px / 1.7 骨瓷白 88%；正文 15.5px / 1.7（最大行宽 62ch）；眉标 Karla 700 11px 大写 letter-spacing 0.26em 烟灰；图注 12.5px 烟灰。按钮：高 52px，Karla 700 13.5px 大写 letter-spacing 0.1em。订座主 CTA：琥珀光填充、曜夜黑文字。次按钮：1px 骨瓷白/35% 边框、骨瓷白文字。输入框：高 50px，烛影棕填充，1px 暗线褐边框，骨瓷白文字，聚焦时切换为琥珀光边框。全站焦点环统一为 2px 琥珀光外轮廓加 3px 偏移。
- 圆角：卡片、按钮、输入框、筹码与照片统一 4px——深沉而利落。仅胶囊标签、烛光圆点与人数步进器按钮使用 999px。

## 动效语言
- 缓动曲线：入场使用 --ease-out cubic-bezier(0.22, 0.61, 0.36, 1)；表单切换与筹码使用 --ease-io cubic-bezier(0.65, 0, 0.35, 1)。如双眼适应暗光般舒缓淡入——持续 700–900ms，绝不生硬跳切。
- 入场显现：包裹在 <Reveal> 中的模块从 opacity 0、translateY(12px) 起步，当 12% 进入视口时以 800ms --ease-out 落定（Motion whileInView，viewport once）；同级元素交错延迟 80ms。
- 首屏：房间照片在 1600ms 内从 60% 淡入至完全清晰，同时由 1.04 缩放至 1.0；H1 双行文字上移 18px 并交错 150ms；小巧的烛光圆点轻脉一次（琥珀色，2000ms，减弱动态下关闭）。
- 酒单行：悬停时一条 1px 黄铜金细线从左侧滑出，价格由烟灰点亮为琥珀光；酒品一句话介绍右缩进 2px。
- 调酒师锚点照：滚入视口时照片的黄铜画框绘制一次；图注最后交叉淡入。
- 空间摄影带：照片随滚动以不同速率产生 4% 视差（逐帧 useScroll）；图注随各自画幅同步淡入。
- 主题之夜：夜场卡片以 60ms 交错入场；星期筹码在悬停时填充为琥珀光。
- 订座与咨询：人数步进器在计数变化时轻弹；日期筹码填充琥珀光；区域选择器交叉淡入淡出迷你平面草图；提交后表单面板以 300ms --ease-io 滑动切换至 RequestCard，附带一枚代码绘制的琥珀色烛焰印章，闪烁两次后静止。
- 链接：.link-draw 在悬停与 focus-visible 时于 300ms 内绘出 1px currentColor 下划线。
- prefers-reduced-motion: reduce —— 所有元素以静止终态渲染；烛焰印章保持静态；颜色与边框悬停反馈保留。在 index.css 中使用 CSS @media，并在组件内配合 Motion 的 useReducedMotion。

## 视觉与图像风格
六张风格高度统一的氛围感实景摄影，专为本模板制作：烛火与单盏琥珀灯照亮的昏暗空间、折射微光的酒具、无标酒瓶与深色皮质卡座。其中一张锚点照片展示工作中的调酒师——为 AI 生成的虚构人物（正在倾倒酒液、神情专注温和），供真实酒吧日后替换为自家员工照。全站不出现任何顾客正脸、可读文字或商标（酒瓶标签留白）。每张照片均按「素材」指定的 object-position 使用 object-fit cover，4px 圆角、无阴影；位于曜夜黑背景上的照片加 1px 暗线褐细框。图注采用 Karla 12.5px 烟灰。代码绘制元素包括：favicon、烛光圆点、烛焰印章、筹码、迷你平面草图与星标填充。图标仅使用 lucide-react，描边宽度 1.75。

## 品牌语气
低声笃定，杯酒之间透出冷幽默。写明真实原料与真实时间，杜绝「调酒艺术之旅」式空话；在无酒精酒单处开一句自嘲玩笑，再巧妙反转。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/cocktail-bar-website · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
