---
name: "婚纱精品店网站"
name_en: "Bridal Boutique Website"
colors:
  deep_wine: "#5A1A2B"
  wine_deep: "#471322"
  blush: "#F4C6C6"
  blush_tint: "#FBEDEC"
  champagne: "#E8D3A9"
  champagne_tint: "#F6EEDC"
  ivory: "#FBF8F4"
  white: "#FFFFFF"
  steel: "#7A6670"
  hairline: "#EBDFE0"
typography:
  display_headlines_gown_names_prices: { family: "Playfair Display", weights: [500, 600, 700] }
  body_paragraphs_controls_timeline: { family: "Lato", weights: [400, 700] }
spacing: "舒朗的杂志留白：区块间距桌面端 104px / 移动端 68px；区块标题采用 13px 宽字距深酒红眉标，下接 Playfair 600 clamp(30px, 3.4vw, 48px) 大标题；正文栏最大宽度 620px；卡片内边距 28px、间距 24px。"
radius: "柔和高级定制感：卡片与标签 6px、按钮 2px——克制典雅，绝不圆润幼稚。"
---

# 婚纱精品店网站 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **深酒红** `#5A1A2B` — 字体主色、深色横带与页脚底色
- **醇酒红** `#471322` — 页脚最深层次面板
- **腮红粉** `#F4C6C6` — 浅色强调：标签、测试卡片与丝带元素
- **浅腮红** `#FBEDEC` — 静谧区块底色与选中态
- **香槟金** `#E8D3A9` — 次强调色：价格铭牌与时间轴连线
- **浅香槟** `#F6EEDC` — 说明面板底色
- **象牙白** `#FBF8F4` — 页面主底色
- **纯白** `#FFFFFF` — 卡片底色
- **烟灰** `#7A6670` — 辅助文字色
- **细线** `#EBDFE0` — 细分割线与卡片边框

## 字体排版
- **展示标题：大标题、婚纱名称与价格** — Playfair Display（OFL），字重 500/600/700。请自托管字体文件。
- **正文：段落、控件与时间轴** — Lato（OFL），字重 400/700。请自托管字体文件。

## 间距与圆角
- 间距：舒朗的杂志留白：区块间距桌面端 104px / 移动端 68px；区块标题采用 13px 宽字距深酒红眉标，下接 Playfair 600 clamp(30px, 3.4vw, 48px) 大标题；正文栏最大宽度 620px；卡片内边距 28px、间距 24px。
- 圆角：柔和高级定制感：卡片与标签 6px、按钮 2px——克制典雅，绝不圆润幼稚。

## 动效语言
- 通过 useInView 实现缓慢淡入上浮显现（12px、600ms、错峰 80ms），仅触发一次——杂志般从容节奏。
- 风格测试步骤 240ms 交叉淡入淡出；结果卡片上浮 14px；筛选切换时婚纱网格卡片错峰 40ms。
- 改衣时间轴的香槟金连线历时 800ms 绘制，深酒红节点依次 1.1× 弹出。
- prefers-reduced-motion 下所有动效即刻停用；无视差、无滚动劫持、无自动播放媒体。

## 视觉与图像风格
同一组柔光杂志摄影：人台上的四款廓形婚纱（A 字裙、大蓬裙、鱼尾、直筒修身各一张，无面部）、腮红粉与香槟色调的试纱沙龙，以及头纱与发梳的平拍静物——浪漫、安静、无模特直视镜头、无清晰可读标签文字。

## 品牌语气
杂志般的温润质感——就像一位出色的造型师说话：沉静、笃定、体谅备婚时的紧张。拒绝「人生最重要的一天」之类陈词滥调；用一句恰到好处的话，胜过三个感叹号。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/bridal-boutique-website · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
