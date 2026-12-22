---
name: "独立药房网站"
name_en: "Independent Pharmacy Website"
colors:
  pharmacy_green: "#14A06F"
  green_deep: "#0D7A54"
  tangerine: "#FF8A3D"
  tangerine_tint: "#FFEFE4"
  green_tint: "#E6F6EF"
  white: "#FFFFFF"
  ink: "#1F2A26"
  steel: "#5A6A63"
  hairline: "#E3EBE7"
typography:
  display_and_body_everything: { family: "Rubik", weights: [400, 500, 600, 700] }
spacing: "区块间距桌面端 88px / 移动端 60px；区块标题采用 13px 加宽字距药房绿眉标配 Rubik 700 标题（clamp(28px, 3.2vw, 44px)）；卡片内边距 26px，间距 22px。"
radius: "温和友善的柜台质感：卡片 14px，芯片与输入框 10px，胶囊 CTA，照片 14px。"
---

# 独立药房网站 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **药房绿** `#14A06F` — 主色：页头强调、链接、成功状态与配送区地图
- **深森绿** `#0D7A54` — 深色横幅与页脚底色
- **柑橘橙** `#FF8A3D` — 主 CTA、高亮强调与超区提醒
- **柑橘浅底** `#FFEFE4` — 芯片标签与高亮提示面板
- **浅绿底** `#E6F6EF` — 信息面板与成功状态标签
- **纯白** `#FFFFFF` — 页面主底色与卡片背景
- **墨绿黑** `#1F2A26` — 标题与正文
- **灰青** `#5A6A63` — 次要文字
- **浅细线** `#E3EBE7` — 细分隔线与卡片边框

## 字体排版
- **标题与正文全站统一** — Rubik（OFL），字重 400/500/600/700。请自托管字体文件。

## 间距与圆角
- 间距：区块间距桌面端 88px / 移动端 60px；区块标题采用 13px 加宽字距药房绿眉标配 Rubik 700 标题（clamp(28px, 3.2vw, 44px)）；卡片内边距 26px，间距 22px。
- 圆角：温和友善的柜台质感：卡片 14px，芯片与输入框 10px，胶囊 CTA，照片 14px。

## 动效语言
- 通过 useInView 触发一次性淡入上浮（14px、500ms、错峰 60ms）。
- 续药成功与配送查询结果以 1.05× 轻弹；地图上的配送区色块在进入区块时以 400ms 描边绘出轮廓。
- prefers-reduced-motion 下所有动效立即禁用；无视差、无滚动劫持、无自动播放媒体。

## 视觉与图像风格
同一组明亮清新的药房摄影：白绿配色的现代柜台、陈列素面药瓶与药盒的洁白货架、两位身穿白大褂的虚构多元药剂师人像，以及一辆小巧绿色送药厢车——无可读商品标签、无品牌商标、除人像外无其他人物。

## 品牌语气
如同柜台前的亲切寒暄——干脆、温暖、带一点恰到好处的邻里感。凡涉及用药问题一律引导咨询药剂师，绝不用网页文案代答。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/independent-pharmacy-website · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
