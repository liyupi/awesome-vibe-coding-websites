---
name: "暖纸火漆期刊订阅卡片"
name_en: "Warm Paper Newsletter Card"
rounded: "full"
colors:
  warm_linen_parchment: "#F5F1E8"
  cotton_rag_ivory: "#FCFBF7"
  pressed_flax_well: "#F1ECE1"
  deckle_hairline: "#DFD7C8"
  espresso_letterpress_ink: "#211B17"
  warm_umber_secondary: "#6B5F54"
  terracotta_wax_seal: "#C2593F"
  kiln_seal_shadow: "#9B3F28"
  terracotta_blush_tint: "#FAF0EC"
  botanical_sage_valid: "#3F6A52"
typography:
  newsletter_editorial_headline_sealed_confirmation_title: { family: "Cormorant Garamond", weights: [500, 600, 700] }
  topic_chips_email_input_subscribe_cta_controls_ui: { family: "Inter", weights: [400, 500, 600] }
  letter_number_tag_reader_count_cadence_sample_address_tsx_code: { family: "IBM Plex Mono", weights: [400, 500] }
spacing: "全屏 100dvh 居中弹性画廊舞台，将一枚典藏感暖纸期刊订阅卡正中置于充裕 #F5F1E8 亚麻留白中。桌面端宽 clamp(440px, 40vw, 520px)，内边距 28px，顶部配 44px 赤陶火漆，3 枚触感主题芯片（间距 8px），输入与按钮行高 >=46px；390x844 手机端宽 calc(100vw - 24px)、0px 水平溢出；右下角控制胶囊固定于 16px 边距（bottom-4 right-4）。"
radius: "暖纸信笺外壳 18px 圆角配 1px 毛边细线与柔和暖调影棚阴影；邮箱输入框与订阅按钮 10px 圆角；可选主题芯片与右下角控制胶囊均为 9999px 全圆角。"
---

# 暖纸火漆期刊订阅卡片 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **暖亚麻羊皮纸** `#F5F1E8` — 默认 100dvh 均匀纯色画廊舞台画布
- **棉纸象牙信笺** `#FCFBF7` — 居中编排感期刊订阅卡片与角落控制胶囊底面
- **压纹亚麻浅槽** `#F1ECE1` — 邮箱输入框底色、未选主题芯片与信封内衬底色
- **毛边极细纸线** `#DFD7C8` — 1px 信笺卡片边框、编排分隔细线与输入框边框
- **浓缩活版墨** `#211B17` — 编排衬线标题、输入文字与激活芯片文案（对比度 >14:1）
- **暖赭次级墨** `#6B5F54` — 副标题、读者体量说明、占位符与辅助提示（对比度 >5.5:1）
- **赤陶火漆印** `#C2593F` — 标志性火漆 SVG 徽记、订阅主按钮、激活芯片边框与聚焦强调
- **窑烧印影深红** `#9B3F28` — 火漆印凹雕外环层次与主按钮悬停深色
- **赤陶浅晕衬底** `#FAF0EC` — 已选频率/主题芯片柔和暖色填充
- **鼠尾草绿校验** `#3F6A52` — 实时合法邮箱校验绿点与克制已验证提示

## 字体排版
- **期刊编排主标题与火漆封缄确认标题** — Cormorant Garamond（OFL），字重 500/600/700。请自托管字体文件。
- **主题芯片、邮箱输入框、订阅按钮与 Controls 界面** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **信笺期号、读者订阅体量、示例邮箱与 TSX 代码** — IBM Plex Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与布局
- 间距系统：全屏 100dvh 居中弹性画廊舞台，将一枚典藏感暖纸期刊订阅卡正中置于充裕 #F5F1E8 亚麻留白中。桌面端宽 clamp(440px, 40vw, 520px)，内边距 28px，顶部配 44px 赤陶火漆，3 枚触感主题芯片（间距 8px），输入与按钮行高 >=46px；390x844 手机端宽 calc(100vw - 24px)、0px 水平溢出；右下角控制胶囊固定于 16px 边距（bottom-4 right-4）。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码定制赤陶火漆 SVG 徽记、几何 SVG 信封折盖插画、活版分隔细线与 Lucide 矢量图标——零外部图片或 CDN 请求。

## 形状与圆角
- 圆角规范：暖纸信笺外壳 18px 圆角配 1px 毛边细线与柔和暖调影棚阴影；邮箱输入框与订阅按钮 10px 圆角；可选主题芯片与右下角控制胶囊均为 9999px 全圆角。（规范档位：`full`）

## 动效语言
- 主题芯片切换：180ms 柔和赤陶底晕与细线过渡，伴随轻脆卡纸微响。
- 实时邮箱格式校验：邮箱合法瞬间以 160ms 从容显现鼠尾草绿校验徽标。
- 火漆封缄信封确认：提交后 SVG 信封折盖在 280ms 内柔顺合拢，赤陶火漆以 380ms 物理弹簧过冲（scale 1.32 -> 0.96 -> 1.0）稳落封口并奏响柔和 Web Audio 盖章声。
- 减弱动态兼容：遵循 prefers-reduced-motion: reduce，表单与确认态干净切换，不触发火漆弹跳或折盖旋转。

## 品牌语气
暖亚麻信笺工艺、克制编排极简主义、赤陶火漆温润质感与实体活版印刷克制美学。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/warm-paper-newsletter-card · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
