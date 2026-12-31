---
name: "品牌重塑与视觉识别规范演示文稿"
name_en: "Brand Rebrand Identity Guideline Deck"
rounded: "none"
colors:
  linen_stage: "#EAE4D9"
  warm_archival_paper: "#F5F1E8"
  soft_cotton_surface: "#EDE7DA"
  warm_graphite_rule: "#D4CCBC"
  foundry_charcoal: "#151412"
  editorial_slate: "#5B564D"
  international_vermilion: "#D9381E"
  architectural_cobalt: "#1D4ED8"
  mineral_ochre: "#B87D28"
typography:
  editorial_display_headlines_and_specimen_pull_quotes: { family: "Fraunces", weights: [400, 600, 700] }
  swiss_neo_grotesk_subheads_ui_controls_and_body_copy: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  hex_tokens_grid_coordinates_modular_ratios_and_slide_counters: { family: "IBM Plex Mono", weights: [400, 500, 600] }
spacing: "桌面端（>= 768px）在 100vh 内居中呈现严丝合缝的 16:9 幻灯片画框，保留 24px 外围舞台留白、36px–44px 画布内部瑞士页边距与 20px–24px 模数栏间距。移动端（< 768px）在正常文档流中纵向堆叠渲染全部 12 页带边框编辑卡片，左右页边距 20px、卡片间距 16px，确保每一页均可自然顺畅滚动阅览。"
radius: "克制的瑞士编辑几何规范：外层 16:9 幻灯片画框 8px、样张卡片与交互工具托盘 6px、按钮/分段开关与 WCAG 徽章 4px、建筑海报样机与网格标尺 0px。"
---

# 品牌重塑与视觉识别规范演示文稿 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **亚麻舞台** `#EAE4D9` — 浅色档案模式下的外层演示视口底色
- **暖色档案纸** `#F5F1E8` — 浅色档案模式下的主 16:9 幻灯片画布底色
- **柔棉纸面** `#EDE7DA` — 抬升的样张卡片、交互沙盒托盘与规范表格底色
- **暖石墨细线** `#D4CCBC` — 1px 精密瑞士网格线、分割细线与卡片描边
- **铸铁炭墨** `#151412` — 浅色模式下的主展示/正文墨色，以及深色铸造模式的主画布表面（#141413）
- **编辑石板灰** `#5B564D` — 次级说明文字、图注、坐标刻度与元数据
- **国际朱红** `#D9381E` — 主高辨识品牌强调色：封面巨石几何体、激活标尺线、留白标注与底部进度条
- **建筑钴蓝** `#1D4ED8` — 次高辨识品牌强调色：制图网格几何、WCAG AAA 徽章、动效控制柄与辅助样张高亮
- **矿物赭金** `#B87D28` — 暖色档案第三强调色，用于版本印记、印刷套准标记与包装烫印点缀

## 字体排版
- **编辑展示标题与样张引言** — Fraunces（OFL），字重 400/600/700。请自托管字体文件。
- **瑞士新无衬线副标题、界面控件与正文** — Plus Jakarta Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **色值令牌、网格坐标、模数比例与页码计数器** — IBM Plex Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：桌面端（>= 768px）在 100vh 内居中呈现严丝合缝的 16:9 幻灯片画框，保留 24px 外围舞台留白、36px–44px 画布内部瑞士页边距与 20px–24px 模数栏间距。移动端（< 768px）在正常文档流中纵向堆叠渲染全部 12 页带边框编辑卡片，左右页边距 20px、卡片间距 16px，确保每一页均可自然顺畅滚动阅览。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码绘制的瑞士编辑风 SVG 样张：自定义几何 [BRAND] 阶梯巨石标识与制图网格叠层、模数字阶样张、实时 WCAG 对比度预览卡、数学三次贝塞尔曲线图，以及建筑感包装、年鉴画册、导视标牌与数字界面样机——零图库照片、零第三方外链、零 Emoji 图标。

## 形状与圆角
- 圆角规范：克制的瑞士编辑几何规范：外层 16:9 幻灯片画框 8px、样张卡片与交互工具托盘 6px、按钮/分段开关与 WCAG 徽章 4px、建筑海报样机与网格标尺 0px。（规范档位：`none`）

## 动效语言
- 克制的方向性切页过渡，含 14px 轻微水平位移与透明度淡入（240ms cubic-bezier(0.22, 1, 0.36, 1)），开启 prefers-reduced-motion 时干净禁用
- 在暖色档案浅色模式与碳黑铸造深色模式之间切换时，全部 12 页色彩令牌以 220ms 平滑插值过渡
- 第 08 页内置实时 SVG 三次贝塞尔游标与三轨道动效签名演示舞台，支持 1.0x 常速与 0.5x 慢放重播
- 标志网格开关、色卡选择器、总览缩略图与底部控制坞采用 150ms 细线描边及朱红/钴蓝指示过渡

## 品牌语气
编辑感、建筑感、权威、沉静且结构严密——以瑞士排版清晰度与扎实设计参数说话，零营销空话。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/brand-rebrand-identity-guideline-deck · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
