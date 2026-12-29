---
name: "新年红金礼封盲盒工坊"
name_en: "New Year Red Gold Gift Packet Studio"
rounded: "full"
colors:
  sunlit_xuan_rice_paper: "#F4EDE2"
  imperial_vermilion_silk: "#9B1C1E"
  deep_cinnabar_lacquer: "#6B1115"
  champagne_hot_foil: "#DFBD72"
  burnished_antique_gold: "#B3873B"
  warm_ivory_cotton: "#FCF8F1"
  obsidian_sumi_ink: "#211917"
  smoked_umber: "#5D4C44"
  celadon_jade_accent: "#3E6B5C"
typography:
  packet_dedication_embossed_gold_foil_blessings_voucher_headlines_ceremonial_display_titles: { family: "Cormorant Garamond", weights: [400, 500, 600, 700] }
  atelier_header_customization_tabs_voucher_editor_controls_action_buttons: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  voucher_serial_codes_auspicious_keepsake_tokens_scratch_progress_readouts_share_link_badges: { family: "IBM Plex Mono", weights: [400, 500, 600] }
spacing: "画廊级暖光礼封工坊布局（`max-w-[1320px] mx-auto px-4 sm:px-6 lg:px-8`），顶部配 60px 暖宣纸主栏，下方为均衡 12 列桌面舞台（7 列承载交互式红金礼封与弹簧展卷舞台，5 列承载紧凑定制台），1440×900 首屏完整呈现，390×844 移动端自然优雅堆叠。"
radius: "新中式建筑纸品几何：高定礼封 10px 利落倒角配如意云头内折盖，内页贺卡与刮箔礼券 4px 档案卡纸边缘，9999px 正圆金属浮雕纹章与青瓷束口玉珠，以及 12px 磨砂宣纸工坊面板。"
---

# 新年红金礼封盲盒工坊 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **暖阳宣纸白** `#F4EDE2` — 主书案温润宣纸桌面与工坊暖光背景画布
- **宫墙朱砂丝锦** `#9B1C1E` — 主高定红金礼封封身、丝棉织纹纸面与主节庆行动色
- **沉香深朱漆** `#6B1115` — 礼封内衬暗影、折口倒角与建筑感景深层次
- **香槟热烫金箔** `#DFBD72` — 浮雕几何纹章、编织金丝抽绳、双细线回纹与刮刮乐金箔涂层
- **锻磨古董金** `#B3873B` — 金属压凹阴刻影调、次级黄铜包边与礼券框线
- **温润象牙棉卡** `#FCF8F1` — 叠层内页贺词卡、揭晓后礼券纸卡与工坊控制面板基底
- **徽墨玄黑** `#211917` — 主高对比衬线大标题、书信正文与礼券核心文案
- **烟熏赭褐** `#5D4C44` — 次级工坊元信息、礼券兑现细则与克制注释（WCAG AA）
- **青瓷玉青** `#3E6B5C` — 丝绳束口玉珠、已兑现礼券印记与温润东方撞色点缀

## 字体排版
- **礼封题献、烫金贺词大字、礼券主标题与仪式展示标题** — Cormorant Garamond（OFL），字重 400/500/600/700。请自托管字体文件。
- **工坊顶栏、定制选项卡、礼券编辑表单与操作按钮** — Plus Jakarta Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **礼券序列编号、吉祥典藏序号、刮箔进度读数与分享链接标牌** — IBM Plex Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：画廊级暖光礼封工坊布局（`max-w-[1320px] mx-auto px-4 sm:px-6 lg:px-8`），顶部配 60px 暖宣纸主栏，下方为均衡 12 列桌面舞台（7 列承载交互式红金礼封与弹簧展卷舞台，5 列承载紧凑定制台），1440×900 首屏完整呈现，390×844 移动端自然优雅堆叠。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯程序化 SVG 与 HTML5 Canvas 高定纸品视觉：内联 SVG feTurbulence 朱红丝棉纸肌理、香槟金细线回纹四角与如意云拱封口、5 款原创建筑感金属浮雕纹章（云莲纹、宫灯纹、盘长结、鹤羽扇、暗香梅章）、配青瓷玉珠与多股流苏的编织金丝抽绳、HTML5 Canvas 拉丝金箔刮刮乐卡片、暖琥珀灯火微粒画布及离线 2x Canvas PNG 典藏合成引擎。

## 形状与圆角
- 圆角规范：新中式建筑纸品几何：高定礼封 10px 利落倒角配如意云头内折盖，内页贺卡与刮箔礼券 4px 档案卡纸边缘，9999px 正圆金属浮雕纹章与青瓷束口玉珠，以及 12px 磨砂宣纸工坊面板。（规范档位：`full`）

## 动效语言
- 交互式编织金丝抽绳顺滑响应纵向指针/触控下拉，配备非线性弹性阻力、流苏钟摆轻晃，未过 65% 回弹，拉过则丝滑解结展开。
- 开启礼封触发 720ms 弹簧编排：金属纹章高光解扣，如意云盖 3D rotateX 透视弹簧掀开，暖琥珀灯火星火升腾，烫金贺卡与 4 张盲盒礼券错落滑出。
- HTML5 Canvas 刮刮乐金箔卡片实时擦除细腻金箔笔触并迸发微光金屑，擦除达 45% 自动消融完整揭晓（亦支持无障碍一键揭晓）。
- 环境暖琥珀灯火星火以 60fps 轻柔漫游于背景并带金色呼吸微光，开启 prefers-reduced-motion: reduce 时沉静驻留。
- 随指针微倾的金属镜面高光轻柔掠过浮雕金章表面，精致而克制。

## 品牌语气
新中式高定纸品工坊——故宫朱砂丝棉织纹、建筑感回纹与如意云纹几何、热烫香槟金箔、温润宣纸日光，以及真挚克制的节庆祝颂。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/new-year-red-gold-gift-packet-studio · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
