---
name: "移动端 3D 翻转虚拟金属支付卡"
name_en: "Mobile Card Flip CVV Wallet Tile"
rounded: "full"
colors:
  deep_obsidian_canvas: "#090B10"
  smoked_glass_tile: "#11151F"
  brushed_titanium_core: "#181D2A"
  specular_rim_hairline: "#2C3548"
  porcelain_platinum_ink: "#F6F8FC"
  muted_graphite_silver: "#8E99AD"
  champagne_palladium_gold: "#D6B272"
  crystalline_frost_cyan: "#7DD3FC"
  verified_jade: "#34D399"
typography:
  issuer_wordmark_tier_labels_tactile_action_buttons_spend_telemetry_and_drawer_controls: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  16_digit_pan_numerals_masked_dots_3_digit_cvv_validity_code_08_31_allowance_amounts_and_tsx_css_code_inspector: { family: "JetBrains Mono", weights: [400, 500, 600, 700] }
spacing: "光学居中的零干扰黑曜展台（min-h-[100dvh] w-full flex items-center justify-center p-4 py-8 overflow-x-hidden），无外围顶栏、营销文案或页脚。独立钱包卡组件宽度为 w-[min(416px,calc(100vw-32px))]，内置 20px 烟熏玻璃内边距、符合 ISO 标准比例的 aspect-[1.586/1] 3D 金属卡片核心区、距下方 4 列触感按键区保持 16px 垂直节奏（单枚按键高度 >=48px），底部配精简额度遥测条，在 390x844 移动端与 1440x900 桌面端零纵向裁切。"
radius: "烟熏玻璃钱包壳体 28px（rounded-[28px]），激光蚀刻虚拟金属卡 20px（rounded-[20px]），触感操作按键 16px，状态徽章、复制成功浮条与右下角 Controls/Code 胶囊采用全胶囊圆角（9999px），向上弹层 18px。"
---

# 移动端 3D 翻转虚拟金属支付卡 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **深邃黑曜展台** `#090B10` — 纯净统一、零干扰的全视口暗色展台画布
- **烟熏玻璃卡片** `#11151F` — 独立半透暗色玻璃钱包容器，承托金属卡与交互按键区
- **拉丝钛金卡身** `#181D2A` — 核心激光蚀刻虚拟金属卡身，叠加细腻拉丝微粒金属渐变
- **镜面金属细边** `#2C3548` — 卡片、钱包壳体与触感按键外围的精密 1px 金属倒角描边
- **瓷白铂金墨色** `#F6F8FC` — 16 位镌刻卡号、CVV 数字、持卡人字样与激活态操作文案
- **沉静石墨银灰** `#8E99AD` — 克制微标签（「VALID THRU」「SECURITY CODE」、额度副标）与未激活图标
- **香槟钯金高光** `#D6B272` — 精工 EMV 芯片蚀刻、全息镜面反光高点与月度限额进度条主色
- **晶霜冻结冰青** `#7DD3FC` — 冻卡光学结霜玻璃微染、晶纹裂隙高光与已冻结状态徽章
- **核验翡翠绿** `#34D399` — 正常激活态呼吸圆点与一键复制成功确认胶囊高亮

## 字体排版
- **发卡机构字标、卡片等级标签、触感操作按键、消费遥测与抽屉控件** — Plus Jakarta Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **16 位卡号数字、掩码圆点、3 位 CVV、有效期码「08/31」、消费限额数值与 TSX/CSS 代码检视器** — JetBrains Mono（OFL），字重 400/500/600/700。请自托管字体文件。

## 间距与布局
- 间距系统：光学居中的零干扰黑曜展台（min-h-[100dvh] w-full flex items-center justify-center p-4 py-8 overflow-x-hidden），无外围顶栏、营销文案或页脚。独立钱包卡组件宽度为 w-[min(416px,calc(100vw-32px))]，内置 20px 烟熏玻璃内边距、符合 ISO 标准比例的 aspect-[1.586/1] 3D 金属卡片核心区、距下方 4 列触感按键区保持 16px 垂直节奏（单枚按键高度 >=48px），底部配精简额度遥测条，在 390x844 移动端与 1440x900 桌面端零纵向裁切。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码绘制的奢华金属制卡工艺，零外部图片请求。涵盖矢量拉丝金属细纹质感、带精密触点走线的香槟钯金 EMV 芯片 SVG、非接触感应波浪图标、原创虚构 [BRAND] 几何菱形纹章与双轨发卡组织印记、卡背全息箔防伪标以及冻结模式的晶霜冰裂 SVG 覆层。

## 形状与圆角
- 圆角规范：烟熏玻璃钱包壳体 28px（rounded-[28px]），激光蚀刻虚拟金属卡 20px（rounded-[20px]），触感操作按键 16px，状态徽章、复制成功浮条与右下角 Controls/Code 胶囊采用全胶囊圆角（9999px），向上弹层 18px。（规范档位：`full`）

## 动效语言
- 鼠标悬停或指针滑过金属卡面时，卡片沿 X/Y 轴顺滑倾斜（最高 ±8deg），同时以 60fps 驱动香槟金与紫罗兰全息镜面光带掠过拉丝金属纹理。
- 点击卡面或点按「翻转」按钮时，整张 3D 卡片在 640ms cubic-bezier(0.22, 1, 0.36, 1) 内绕 Y 轴顺滑旋转 180 度，在精工蚀刻正面与磁条 CVV 背面间利落切换。
- 切换「显示/隐藏」眼睛按钮时，16 位卡号与 3 位 CVV 以 180ms 清晰透明度/微模糊交叉过渡同步显隐，并伴随克制的等宽数字微落定感。
- 点按「冻结」按钮时，通透磨砂晶纹覆层（backdrop-blur-[6px]）与径向冰裂 SVG 纹理在 360ms 内席卷卡面，柔和降低饱和度并点亮「已冻结」晶青徽章。
- 一键复制卡号或 CVV 时，顶部柔和浮现暗色玻璃确认微条（「已复制卡号 · •••• [LAST_FOUR]」或「已复制 CVV · 842」）并在 2.2s 后自动淡出；所有动效均优雅遵循 prefers-reduced-motion: reduce。

## 品牌语气
内敛私行奢华气质、拉丝黑曜钛金属、克制香槟钯金镜面高光、烟熏建筑玻璃质感与利落触感反馈。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/mobile-card-flip-cvv-wallet-tile · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
