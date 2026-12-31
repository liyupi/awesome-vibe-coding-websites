---
name: "移动端长按确认支付胶囊"
name_en: "Mobile Hold-to-Confirm Payment Pill"
rounded: "full"
colors:
  pure_obsidian_stage: "#07090E"
  machined_onyx_chassis: "#0E121B"
  recessed_titanium_well: "#151B28"
  molten_emerald_core: "#10B981"
  brushed_champagne_gold: "#E5B85B"
  luminous_pale_gold_glint: "#FDE68A"
  crisp_alabaster_ink: "#F8FAFC"
  refined_slate_silver: "#94A3B8"
  architectural_rim_hairline: "#1F2937"
typography:
  capsule_brand_title_recipient_line_72px_hold_pill_label_verified_state_headline_and_controls_code_drawer_headings: { family: "Plus Jakarta Sans", weights: [500, 600, 700] }
  44px_tabular_payment_amount_live_countdown_percentage_badge_1_2s_0_5s_58_masked_vault_digits_and_tsx_code_viewer: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "全视口 100dvh 弹性居中画廊舞台，移动端四周保留至少 20px 外边距，1440x900 桌面端呈现充裕展陈留白；独立暗黑奢华支付胶囊固定 max-w-[404px] w-full、24px 内部留白，让 72px 高的长按确认胶囊稳居视觉重心。"
radius: "外层精工黑曜石胶囊 32px，72px 长按确认按钮采用 9999px 全胶囊圆角，内置 44px 圆形生物识别徽章圆环，右下角折叠「参数与代码」角标胶囊采用 9999px 全圆角。"
---

# 移动端长按确认支付胶囊 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **纯粹黑曜石舞台** `#07090E` — 默认零外围干扰的全视口深黑画廊舞台底色（可在控制浮层切换至瓷白奢雅 #FAFAFA）
- **精工玛瑙机壳** `#0E121B` — 居中悬浮支付确认胶囊主体，配细腻顶部镜面倒角高光与深邃悬浮环境阴影
- **内凹钛金滑槽** `#151B28` — 72px 长按确认胶囊的未填充内部轨道，配利落的内凹金属槽阴影
- **熔融祖母绿核心** `#10B981` — 核心翠绿径向进度光浪、已验证对勾光环与授权激活辉光
- **拉丝香槟鎏金** `#E5B85B` — SVG 流光外圈扫掠、前沿微光粒子与待机倒角光泽的奢华金属渐变搭档
- **璀璨浅金高光** `#FDE68A` — 边缘游动高光前沿尖端与对勾迸发核心瞬闪高光
- **净白雪花石墨** `#F8FAFC` — 44px 等宽支付金额、胶囊核心指令文案与确认成功主标题（暗底超高对比度）
- **精雅板岩银灰** `#94A3B8` — 收款方说明、虚构脱敏账户字样（金库账户 •••• 4820）与 12px 长按操作提示（符合 WCAG AA）
- **建筑细线描边** `#1F2937` — 1px 精工胶囊轮廓边框、极简账单分割线与折叠角标描边

## 字体排版
- **胶囊品牌标题、收款方文案、72px 长按胶囊文字、验证状态标题与「控制/代码」抽屉标题** — Plus Jakarta Sans（OFL），字重 500/600/700。请自托管字体文件。
- **44px 等宽支付金额、实时倒计时与百分比徽标（1.2s / 0.5s · 58%）、脱敏账户尾号与 TSX 代码查看器** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：全视口 100dvh 弹性居中画廊舞台，移动端四周保留至少 20px 外边距，1440x900 桌面端呈现充裕展陈留白；独立暗黑奢华支付胶囊固定 max-w-[404px] w-full、24px 内部留白，让 72px 高的长按确认胶囊稳居视觉重心。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码绘制的 SVG 几何金库徽标、圆角胶囊流光进度描边与游动高光、生物识别圆环徽章、动态验证对勾、放射微粒以及 lucide-react 图标。零外部图片，严禁出现任何真实银行或卡组织 Logo。

## 形状与圆角
- 圆角规范：外层精工黑曜石胶囊 32px，72px 长按确认按钮采用 9999px 全胶囊圆角，内置 44px 圆形生物识别徽章圆环，右下角折叠「参数与代码」角标胶囊采用 9999px 全圆角。（规范档位：`full`）

## 动效语言
- 按下物理段落反馈：在 pointerdown/touchstart/keydown 时胶囊微幅收压至 0.978 并加深内凹倒角，100% 确认瞬间以弹簧过冲（1.028 -> 1.0）干脆定格
- 持续 60fps 熔融祖母绿至香槟金径向进度光浪平顺席卷胶囊内部，与 SVG 圆角胶囊外圈扫光描边及前沿游动高光点 1:1 同步推进
- 提前松手阻尼回弹：未达 100% 提前松开时，外圈光轨与径向辉光以弹性阻尼流畅回退至待机态，绝不生硬闪断
- 验证对勾迸发编排：左侧圆形徽章平滑形变为绘制 SVG 对勾，12 颗翠金微光粒子呈放射状按三次缓出衰减四散，胶囊柔和定格于翠金已确认辉光态

## 品牌语气
源自高级制表工艺的私人银行极简美学：哑光深邃黑曜石表面、拉丝钛金倒角、熔融祖母绿与拉丝香槟金流光、清晰等宽数字排版与沉稳触觉分量。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/mobile-hold-to-confirm-payment-pill · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
