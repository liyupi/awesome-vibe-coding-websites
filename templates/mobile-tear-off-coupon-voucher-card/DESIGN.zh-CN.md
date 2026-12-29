---
name: "移动端撕拉优惠券卡片"
name_en: "Mobile Tear-Off Coupon Voucher Card"
rounded: "full"
colors:
  warm_ivory_stage: "#F6F2EA"
  cotton_ticket_paper: "#FFFDF8"
  burnt_vermilion: "#C8432A"
  brushed_gold_foil: "#C9963B"
  espresso_ink: "#1C1917"
  warm_stone: "#78716C"
  parchment_hairline: "#E5DDD0"
  deep_forest_foil: "#1E4D3B"
  midnight_slate_foil: "#1E293B"
typography:
  headline_discount_figure_editorial_offer_title: { family: "Fraunces", weights: [600, 700] }
  redemption_copy_action_controls_popover_labels: { family: "Inter", weights: [400, 500, 600] }
  serial_numbers_promo_code_stub_label_tsx_snippet: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "全视口居中暖象牙摄影棚舞台（min-h-screen w-full bg-[#F6F2EA] flex flex-col items-center justify-center px-4 py-8 overflow-x-hidden），零外部页眉、导航栏或页脚。独立花边优惠券宽 w-full max-w-[448px]（390px 移动端无缝收束至 358px、0px 溢出）、高约 204px–216px，左主券 70% / 右撕拉副券 30%，下方 16px 设 44px 重置与复制槽位。"
radius: "外缘采用精密 SVG 半圆花边与上下圆形撕口缺口（肩角 12px），显露优惠码胶囊 10px，CLAIMED 双环印章 12px，右下角 Controls 与 Code 胶囊 9999px，Code 弹窗 18px。"
---

# 移动端撕拉优惠券卡片 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **暖象牙舞台** `#F6F2EA` — 纯色全屏零装饰暖纸摄影棚画布底色
- **棉质券面纸** `#FFFDF8` — 左侧主优惠券表面、Controls 浮层与锐利凸版基底
- **焦朱砂印红** `#C8432A` — 右侧可撕领取副券底色、醒目折扣主字与 CLAIMED 印章色
- **拉丝烫金** `#C9963B` — 精致双线烫金内框、微光高光、显露优惠码描边与彩纸微芒
- **浓焙墨褐** `#1C1917` — 主券面正文、竖向条码线条与高对比交互控件
- **暖灰石色** `#78716C` — 次要核销条款、撕拉微提示文案与序列号元信息
- **羊皮纸发丝线** `#E5DDD0` — 虚线撕裂齿孔、细微纸面装饰线与未撕开密码槽描边
- **墨绿烫金** `#1E4D3B` — Controls 内可切换的墨绿黄铜主题副券底色
- **午夜石板** `#1E293B` — Controls 内可切换的午夜古铜主题副券底色

## 字体排版
- **折扣主数字与编辑感礼遇标题** — Fraunces（OFL），字重 600/700。请自托管字体文件。
- **核销说明、操作控件与控制浮层标签** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **序列编号、优惠码、副券竖标与 TSX 代码片段** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：全视口居中暖象牙摄影棚舞台（min-h-screen w-full bg-[#F6F2EA] flex flex-col items-center justify-center px-4 py-8 overflow-x-hidden），零外部页眉、导航栏或页脚。独立花边优惠券宽 w-full max-w-[448px]（390px 移动端无缝收束至 358px、0px 溢出）、高约 204px–216px，左主券 70% / 右撕拉副券 30%，下方 16px 设 44px 重置与复制槽位。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码绘制的 SVG 花边礼券轮廓、细腻 fractalNoise 纸张纹理、内联 SVG 序列条码、做旧 SVG 橡胶印章、拉丝金属 CSS 微光与 Lucide 矢量图标，零外部图片或 CDN 请求。

## 形状与圆角
- 圆角规范：外缘采用精密 SVG 半圆花边与上下圆形撕口缺口（肩角 12px），显露优惠码胶囊 10px，CLAIMED 双环印章 12px，右下角 Controls 与 Code 胶囊 9999px，Code 弹窗 18px。（规范档位：`full`）

## 动效语言
- 实时指针跟手撕拉：向下或向外拖动右侧副券绕顶部齿孔铰链平滑偏转（0deg 至 22deg），撕口张开露出细微锯齿纸毛，迷你剪刀沿虚线下滑并伴随轻脆 Web Audio 棘轮滴答声。
- 阈值撕断（拖拽 > 54% 或单击）：副券以 480ms 抛物线重力翻落分离，触发滤波白噪撕纸声并从撕缝迸发 18 枚拉丝金与焦朱砂几何彩纸火花。
- 油墨印章落印：分离 120ms 后，倾斜焦朱砂 CLAIMED 印章压印主券右上角（scale 1.65 -> 1.0、rotate -11deg），覆膜码条翻转显露可一键复制的 [PROMO_CODE]。
- 点击重置礼券让副券弹性滑回齿孔并淡出印章；全部动效在 prefers-reduced-motion 下优雅降级。

## 品牌语气
手作凸版印刷暖意——棉质象牙纸、焦朱砂印油、拉丝烫金边框与锐利触感齿孔工艺。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/mobile-tear-off-coupon-voucher-card · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
