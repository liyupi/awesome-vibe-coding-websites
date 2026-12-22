---
name: "眼镜店网站"
name_en: "Eyewear Store Website"
colors:
  paper: "#F5F1E8"
  paper_deep: "#EDE7DA"
  ink: "#211F1B"
  graphite: "#6B665D"
  accent_persimmon: "#E8582D"
  accent_deep_persimmon: "#C24420"
  accent_cobalt: "#2749C6"
  accent_deep_cobalt: "#1D3BA6"
  rule: "#DCD4C5"
typography:
  display_wordmark_h1_h2_frame_names_prices_space_grotesk_headlines_sentence_case_with_tight_0_01em_eyebrows_and_labels_uppercase_with_0_18em_tracking: { family: "Space Grotesk", weights: [500, 700] }
  text_body_copy_quiz_options_buttons_uppercase_0_1em_tracking_at_13px_captions: { family: "Karla", weights: [400, 700] }
spacing: "通透的画册编辑感：桌面端区块节奏 120px（移动端 72px），容器宽 1240px，内边距 32px。网格间距 24px；商品详情页采用 7/5 分栏配 64px 栏间距。"
radius: "柔和而考究：卡片与测试面板 14px，标签芯片与按钮 999px，输入框与图片 4px。"
---

# 眼镜店网站 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **纸白** `#F5F1E8` — 全站页面底色——带一缕细腻纹理的暖米白色。
- **深纸白** `#EDE7DA` — 卡片、测试面板、筛选标签与页脚区块底色。
- **墨黑** `#211F1B` — 主文字：标题、价格、纸白底按钮、镜架卡片悬停边框。
- **石墨灰** `#6B665D` — 次要文字：眉标、图注、未选标签、规格标签。
- **强调色（柿红）** `#E8582D` — 当 [ACCENT]=persimmon 时的唯一鲜明强调色：主行动按钮填充、测试进度条、选中色板圆环、筛选激活态与链接。
- **深强调色（柿红）** `#C24420` — 柿红强调色的悬停与按压态。
- **强调色（钴蓝）** `#2749C6` — 当 [ACCENT]=cobalt 时的强调色——用于完全相同的位置。
- **深强调色（钴蓝）** `#1D3BA6` — 钴蓝强调色的悬停与按压态。
- **细线灰** `#DCD4C5` — 1px 细分割线：网格分隔、规格表行线、标签边框。

## 字体排版
- **展示标题 — 字标、H1、H2、镜架名、价格。采用 Space Grotesk；标题句首大写且紧缩 -0.01em 字距，眉标与标签全大写配 0.18em 字距** — Space Grotesk（OFL），字重 500/700。请自托管字体文件。
- **正文字体 — 段落文案、测试选项、按钮（13px 大写配 0.1em 字距）、图注** — Karla（OFL），字重 400/700。请自托管字体文件。

## 间距与圆角
- 间距：通透的画册编辑感：桌面端区块节奏 120px（移动端 72px），容器宽 1240px，内边距 32px。网格间距 24px；商品详情页采用 7/5 分栏配 64px 栏间距。
- 圆角：柔和而考究：卡片与测试面板 14px，标签芯片与按钮 999px，输入框与图片 4px。

## 动效语言
- 利落不拖沓：入场显现淡入并上浮 20px，耗时 300ms，错峰 60ms——一拍落定。
- 筛选时通过 Motion layout 动画以 280ms 平滑重排网格，卡片滑移归位而非生硬跳变。
- 切换配色与镜片时，商品图后方的纸色调底衬以 240ms 交叉淡变，价格数字以 200ms 纵向微移滚动更新。
- 测试步骤水平滑动 24px（260ms），上方进度条以强调色逐段填满。
- prefers-reduced-motion：以上全部动画均切换为瞬时状态变更。

## 视觉与图像风格
同一次纸面棚拍系列：每张照片均是一副原创设计、无任何熟知品牌轮廓的镜架，静置于柔和定向自然光下的暖米白肌理纸面上，拖出轻柔修长的投影。微距质感，留白充裕，无人物、无可辨识文字、无 Logo。

## 品牌语气
时尚杂志编辑般的从容淡定：短句笃定，不用感叹号，明码标价毫不拐弯。店主深知自己的审美主张，一口气娓娓道来。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/eyewear-store-website · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
