---
name: "金融科技应用落地页"
name_en: "Fintech App Landing Page"
colors:
  ink: "#0A1120"
  panel: "#101A2E"
  glass: "#16233C"
  line: "#23324E"
  bone: "#EEF3F8"
  mist: "#8FA0B8"
  mint: "#3DDC97"
  mint_deep: "#22B37A"
  mint_mist: "#12332E"
  gold: "#E5B54B"
  slate_ink: "#08121C"
  good: "#3DDC97"
typography:
  display_h1_h2_rate_figure_card_name_wordmark_space_grotesk_techy_but_warm: { family: "Space Grotesk", weights: [500, 700] }
  text_and_ui_body_transactions_forms_captions_tabular_numerals_for_all_money: { family: "Inter", weights: [400, 500, 600] }
spacing: "以 8px 为基础单位。容器最大宽度 1200px 并居中，侧边内边距桌面端 48px、平板 32px、640px 以下 20px。12 列网格，列间距 24px。区块上下内边距桌面端 104px、1024px 以下 76px、640px 以下 60px。字阶规范：H1 clamp(40px, 5.4vw, 66px) Space Grotesk 700、行高 1.05；H2 clamp(26px, 3.5vw, 42px) Space Grotesk 700；利率大数字 Space Grotesk 700 56px 且 % 占 0.5em；导语 Inter 400 17px / 1.65 骨瓷白 90% 透明度；正文 15.5px / 1.7；眉标 Inter 600 12px 大写、字距 0.16em 雾灰蓝；图注 13px 雾灰蓝。按钮：高 50px，Inter 600 14px；主按钮薄荷绿填充配岩墨深文字，次按钮 1px 细线蓝边框配骨瓷白文字。输入框：高 50px，琉璃蓝填充，1px 细线蓝边框，聚焦态薄荷绿边框 + 2px 外偏聚焦环。"
radius: "卡片与面板 14px，按钮与输入框 10px，胶囊与芯片 999px，手机机身 44px。"
---

# 金融科技应用落地页 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **深海墨** `#0A1120` — 全局页面背景与卡面底色。
- **面板蓝** `#101A2E` — 卡片、区块面板与手机机身底色。
- **琉璃蓝** `#16233C` — 抬升面板、悬停填充、选中填充、玻璃光泽基底。
- **细线蓝** `#23324E` — 1px 分割细线、卡片边框、输入框边框、手机边框。
- **骨瓷白** `#EEF3F8` — 主文字、余额数字与标题色。
- **雾灰蓝** `#8FA0B8` — 次级文字、图注、眉标与交易商户名称。
- **薄荷绿** `#3DDC97` — 唯一鲜活强调色：利率标签、主按钮、圆环进度、聚焦光环、涨跌胶囊。
- **深薄荷** `#22B37A` — 主按钮的悬停与按压态。
- **薄荷雾** `#12332E` — 芯片底色、选中态背景与浅染色面板。
- **暖金** `#E5B54B` — 仅用于卡片金属芯片及卡面一处暖色细节。
- **岩墨深** `#08121C` — 薄荷绿或骨瓷白填充上的文字色。
- **确认绿** `#3DDC97` — 成功状态、候补登记勾选与验证圆点。

## 字体排版
- **展示字体：H1、H2、利率大数字、卡名、字标 —— Space Grotesk，科技感中透出温和质感** — Space Grotesk（OFL），字重 500/700。请自托管字体文件。
- **正文与界面：正文、交易记录、表单、图注；所有金额使用等宽数字（tabular numerals）** — Inter（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：以 8px 为基础单位。容器最大宽度 1200px 并居中，侧边内边距桌面端 48px、平板 32px、640px 以下 20px。12 列网格，列间距 24px。区块上下内边距桌面端 104px、1024px 以下 76px、640px 以下 60px。字阶规范：H1 clamp(40px, 5.4vw, 66px) Space Grotesk 700、行高 1.05；H2 clamp(26px, 3.5vw, 42px) Space Grotesk 700；利率大数字 Space Grotesk 700 56px 且 % 占 0.5em；导语 Inter 400 17px / 1.65 骨瓷白 90% 透明度；正文 15.5px / 1.7；眉标 Inter 600 12px 大写、字距 0.16em 雾灰蓝；图注 13px 雾灰蓝。按钮：高 50px，Inter 600 14px；主按钮薄荷绿填充配岩墨深文字，次按钮 1px 细线蓝边框配骨瓷白文字。输入框：高 50px，琉璃蓝填充，1px 细线蓝边框，聚焦态薄荷绿边框 + 2px 外偏聚焦环。
- 圆角：卡片与面板 14px，按钮与输入框 10px，胶囊与芯片 999px，手机机身 44px。

## 动效语言
- 缓动曲线：--ease-io cubic-bezier(0.65, 0, 0.35, 1) 用于屏幕切换与圆环进度；--ease-out cubic-bezier(0.22, 0.61, 0.36, 1) 用于入场显现，呈现顺滑的产品演示质感。
- 显现：由 <Reveal> 包裹的区块从 opacity: 0、translateY(16px) 起步，进入视口 15% 时经 700ms --ease-out 落位（Motion whileInView 单次触发），同级元素交错 70ms。
- 首屏：手机先平置入场并在 900ms 内旋转至 3D 倾斜姿态；H1 逐行上升显现；利率标签轻弹一次（scale 0.96→1）。
- 手机轮播：如「初始化配置」所述每 3.2s 交叉淡入切换屏幕；该机制在减弱动效下直接回退为静止在余额屏。
- FeatureRail：随各特性激活，手机屏幕在 400ms 内交叉淡入切换对应画面，激活卡片上浮 2px 并点亮左侧 1px 薄荷绿竖条。
- 余额计数：金额数字在首次可见时于 900ms 内平滑递增至目标值（等宽数字，无抖动）。
- GoalRings：可见时 stroke-dashoffset 在 900ms --ease-io 内绘制至对应百分比，百分比数字同步递增。
- NumberMask：悬停或聚焦时掩码圆点在 240ms 宽度缓动中展开为数字，数字展开前带 1px 轻模糊以营造揭晓感。
- 候补名单提交：表单平滑交叉淡化为确认绿勾选提示行「已保存 — 本演示仅在当前浏览器中暂存你的邮箱。」
- 链接：.link-draw 在悬停与 focus-visible 时于 260ms 内绘制出 1px currentColor 下划线。
- prefers-reduced-motion: reduce — 手机冻结在余额屏，关闭数字递增（直接显示终值），圆环静态绘好，取消芯片弹跳；保留色彩与边框悬停反馈。结合 index.css 的 @media 与 Motion 的 useReducedMotion 实现。

## 视觉与图像风格
全站不使用任何照片——所有视觉均由代码绘制：手机模型及三套内置界面、带抽象芯片的 SVG 借记卡、储蓄目标圆环、零钱攒存小票、安全层叠栈以及站点图标。严禁真实卡组织图形（无 Visa/Mastercard/Amex 造型）、无平台商店官方徽章（应用商店按钮使用 lucide 图标通用绘制）、无人物。图标仅用 lucide-react，描边宽度 1.75。

## 品牌语气
坦诚聊钱：精准数字、短句直述、拒绝浮夸吹嘘，只在恰当处放一句关于电子表格的冷幽默。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/fintech-app-landing-page · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
