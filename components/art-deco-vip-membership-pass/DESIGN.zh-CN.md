---
name: "装饰艺术鎏金 VIP 会员卡"
name_en: "Art Deco VIP Membership Pass"
rounded: "full"
colors:
  deep_obsidian_emerald: "#0B1211"
  lacquered_emerald_card: "#0F1B18"
  champagne_gold_foil: "#D8B25C"
  antique_brass_accent: "#A9853B"
  luminary_pale_gold: "#F0DCAA"
  ivory_champagne_ink: "#F7F3E8"
  muted_sage_brass: "#96A39B"
  velvet_obsidian_chrome: "#121C1A"
typography:
  brand_title_tier_headlines_engraved_member_name_art_deco_crest_numerals: { family: "Cinzel", weights: [500, 600, 700] }
  member_privileges_list_tier_switcher_pills_flip_pass_button_controls_ui: { family: "Inter", weights: [400, 500, 600] }
  pass_serial_number_verification_token_exported_tsx_code: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "全屏 100dvh 居中弹性画廊舞台，居中呈现纵向装饰艺术会员卡总成：顶部三档等级切换器、居中横向 VIP 卡（宽 clamp(340px, 36vw, 480px)、纵横比 1.586/1）与下方 18px 翻转胶囊，四周留有充裕 #0B1211 留白；390x844 手机端宽 calc(100vw - 24px)、0px 水平溢出；右下角控制胶囊固定于 16px 边距（bottom-4 right-4）。"
radius: "外卡 16px 精密倒角质感圆角包裹锐利阶梯矩形内层装饰艺术双金框；分段等级胶囊、翻转按钮与右下角控制胶囊均为 9999px 全圆角；鎏金 QR 纹章框为 8px 圆角。"
---

# 装饰艺术鎏金 VIP 会员卡 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **深邃黑曜祖母绿** `#0B1211` — 默认 100dvh 均匀纯色画廊舞台画布
- **漆面祖母绿卡底** `#0F1B18` — 装饰艺术会员卡正反双面深邃漆面底色
- **香槟鎏金箔** `#D8B25C` — 阶梯双层装饰艺术边框、日光放射 SVG 纹章、激活等级外环与矢量 QR 点缀
- **古铜黄铜辅色** `#A9853B` — 次级阶梯内细线、角切神庙纵深与克制金属分割线
- **月光浅金高光** `#F0DCAA` — 各向异性黄铜流光峰值、镌刻衬线标题与 Luminary 等级点缀
- **象牙香槟正文** `#F7F3E8` — 持卡人姓名、礼遇文案与激活切换器文字（对比度 >13:1）
- **静谧鼠尾草金** `#96A39B` — 卡面副标题、未激活等级标签与辅助说明（对比度 >5.8:1）
- **丝绒黑曜控件** `#121C1A` — 等级切换器轨道、翻转胶囊与右下角控制胶囊

## 字体排版
- **品牌主标、等级标题、镌刻持卡人姓名与装饰艺术纹章数字** — Cinzel（OFL），字重 500/600/700。请自托管字体文件。
- **会员礼遇清单、等级切换胶囊、翻转按钮与 Controls 界面** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **会员典藏编号、核验口令与导出 TSX 代码** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：全屏 100dvh 居中弹性画廊舞台，居中呈现纵向装饰艺术会员卡总成：顶部三档等级切换器、居中横向 VIP 卡（宽 clamp(340px, 36vw, 480px)、纵横比 1.586/1）与下方 18px 翻转胶囊，四周留有充裕 #0B1211 留白；390x844 手机端宽 calc(100vw - 24px)、0px 水平溢出；右下角控制胶囊固定于 16px 边距（bottom-4 right-4）。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码内联 SVG 装饰艺术阶梯双金边框、原创 16 射线日光放射 SVG 纹章、确定性定制矢量 QR 纹章及 Lucide 矢量图标——零外部图片或 CDN 资源。

## 形状与圆角
- 圆角规范：外卡 16px 精密倒角质感圆角包裹锐利阶梯矩形内层装饰艺术双金框；分段等级胶囊、翻转按钮与右下角控制胶囊均为 9999px 全圆角；鎏金 QR 纹章框为 8px 圆角。（规范档位：`full`）

## 动效语言
- 指针响应 3D 倾斜与各向异性黄铜流光：60fps 阻尼透视倾斜（±8°）同步牵引斜向香槟金各向异性金属箔反光顺滑掠过边框与漆面。
- 3D 透视翻卡：680ms cubic-bezier(0.22, 1, 0.36, 1) Y 轴 180° 翻转，伴随细腻景深微抬与干净背面可见性切换，在日光纹章正面与礼遇+矢量 QR 背面间流畅转换。
- 等级鎏金过渡：320ms 平滑色彩变量插值，在 Patron、Founder 与 Luminary 间同步切换金属箔色温、激活胶囊、编号与礼遇列表。
- 竖琴轻拨 Web Audio：手势解锁轻柔泛音和弦随等级切换奏响，翻卡时伴随丝滑共鸣尾音。
- 减弱动态兼容：遵循 prefers-reduced-motion: reduce，自动关闭指针倾斜与环境扫光，翻卡状态干净利落切换。

## 品牌语气
建筑感装饰艺术奢华、香槟金金属精致工艺、漆面祖母绿深邃质感与仪式感触感克制。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/art-deco-vip-membership-pass · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
