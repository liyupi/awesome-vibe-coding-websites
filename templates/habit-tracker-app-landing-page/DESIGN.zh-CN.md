---
name: "习惯追踪应用落地页"
name_en: "Habit Tracker App Landing Page"
colors:
  cream: "#FFF8F3"
  ink: "#2B2340"
  muted: "#6E6585"
  line: "#EFE6F5"
  peach: "#FFC9B5"
  lilac: "#D9C8FF"
  mint: "#BDEBD8"
  butter: "#FFE9A8"
  violet: "#7C5CFF"
  violet_deep: "#5B3FE0"
  coral: "#FF7A59"
  white: "#FFFFFF"
  frame: "#1E1A2B"
typography:
  display_h1_h2_h3_big_numbers: { family: "Fraunces Variable", weights: [500, 600] }
  body_ui_buttons_and_in_phone_text: { family: "Plus Jakarta Sans Variable", weights: [400, 500, 600, 700] }
spacing: "8px 基础网格。内容容器 max-w-6xl（1152px），移动端 px-6 / 桌面端 px-8。区块上下内边距移动端 py-20、桌面端 py-28。卡片内边距移动端 p-6、桌面端 p-8。h1 桌面端 64px/1.05、移动端 42px/1.08，Fraunces 600，字距 -0.02em；h2 桌面端 48px/1.1、移动端 34px，Fraunces 600；h3 为 26px Fraunces 500；正文桌面端 18px/1.6、移动端 16px。顶眉标签为 13px Plus Jakarta 600 大写、字距 0.12em、「紫罗兰」文字，置于带「浅丁香线」边框的白色胶囊内（px-3 py-1）。"
radius: "卡片 28px；内部小卡与日历格 14px；按钮、胶囊标签、切换开关与顶眉胶囊均为全圆角（9999px）。手机外框在 300px 宽度下外圆角 48px、屏幕圆角 38px，并按比例缩放。"
---

# 习惯追踪应用落地页 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **奶油白** `#FFF8F3` — 页面背景与手机屏幕背景
- **暮紫墨** `#2B2340` — 标题、正文与主下载按钮填充
- **淡紫灰** `#6E6585` — 次要文字、说明与禁用态日历数字
- **浅丁香线** `#EFE6F5` — 卡片边框、分隔线与日历格边框
- **蜜桃粉** `#FFC9B5` — 渐变光斑、拉伸习惯色与头像底色
- **淡丁香** `#D9C8FF` — 渐变光斑、阅读习惯色与头像底色
- **薄荷青** `#BDEBD8` — 渐变光斑、喝水习惯色与头像底色
- **奶油黄** `#FFE9A8` — 渐变光斑、连胜火焰底衬与头像底色
- **紫罗兰** `#7C5CFF` — 主强调色：CTA 按钮、切换滑块、激活圆点、今日外环与焦点环
- **深紫罗兰** `#5B3FE0` — 紫罗兰元素的悬停与按压态
- **珊瑚橙** `#FF7A59` — 连胜火焰图标、省钱角标、彩屑圆点与星级评分
- **纯白** `#FFFFFF` — 卡片表面、次级下载按钮与手机通知卡片
- **机身深紫** `#1E1A2B` — CSS 手机机身外框与摄像头药丸

## 字体排版
- **展示标题（h1、h2、h3、大号数字）** — Fraunces Variable（OFL），字重 500/600。请自托管字体文件。
- **正文、界面控件、按钮与手机屏幕内文字** — Plus Jakarta Sans Variable（OFL），字重 400/500/600/700。请自托管字体文件。

## 间距与圆角
- 间距：8px 基础网格。内容容器 max-w-6xl（1152px），移动端 px-6 / 桌面端 px-8。区块上下内边距移动端 py-20、桌面端 py-28。卡片内边距移动端 p-6、桌面端 p-8。h1 桌面端 64px/1.05、移动端 42px/1.08，Fraunces 600，字距 -0.02em；h2 桌面端 48px/1.1、移动端 34px，Fraunces 600；h3 为 26px Fraunces 500；正文桌面端 18px/1.6、移动端 16px。顶眉标签为 13px Plus Jakarta 600 大写、字距 0.12em、「紫罗兰」文字，置于带「浅丁香线」边框的白色胶囊内（px-3 py-1）。
- 圆角：卡片 28px；内部小卡与日历格 14px；按钮、胶囊标签、切换开关与顶眉胶囊均为全圆角（9999px）。手机外框在 300px 宽度下外圆角 48px、屏幕圆角 38px，并按比例缩放。

## 动效语言
- 背景光斑：四个绝对定位的大圆（520–720px，filter blur(80px)，opacity 0.7），配色分别为「蜜桃粉」「淡丁香」「薄荷青」「奶油黄」，均应用 animate-drift 并错开动画延迟（0s、-6s、-11s、-16s），置于内容背后固定且 pointer-events-none 的图层。
- 区块显现：每个区块标题与卡片在可见 20% 时触发一次，从 opacity 0、y 24 缓动至 opacity 1、y 0，时长 0.6s，缓动曲线 [0.22, 1, 0.36, 1]。卡片网格子元素依次错开 0.08s。
- 首屏载入：顶眉、h1、副标题、按钮与评分行按 0.1s 间隔依次入场（每项 0.7s，y 20 → 0）。手机样机用 0.9s 从 y 60、rotate -4deg、opacity 0 进入至 y 0、rotate -4deg、opacity 1，随后循环播放 animate-float。
- 功能演示屏：当激活步骤变化时，使用 AnimatePresence mode 'wait'，旧屏幕 0.25s 淡出（opacity 1 → 0），新屏幕 0.45s 从 opacity 0、y 12、scale 0.98 淡入至 opacity 1、y 0、scale 1；手机背后的光斑以 0.6s 平滑过渡 background-color。
- 微交互：按钮悬停 0.2s 上浮 -2px 并加深阴影，按下缩放至 0.97。日历格点击时执行弹簧缩放至 1.12 再回弹（stiffness 500，damping 20）。定价切换滑块通过共享 layoutId 以弹簧动效滑动（stiffness 400，damping 30）。
- 价格数值以纵向滚动方式切换：旧数字 0.3s 向 y -12 淡出，新数字从 y 12 滚入。
- 里程碑彩屑：12 枚 6–8px 小圆点（「珊瑚橙」「紫罗兰」「薄荷青」「奶油黄」）从统计圆环向外沿随机角度飞散（40–90px），0.8s 内淡出。
- prefers-reduced-motion：停止光斑漂移、悬浮与跑马灯滚动（胶囊改为静态居中换行排布），禁用彩屑与入场位移（内容直接可见），功能屏幕无过渡即时切换。

## 视觉与图像风格
全站零照片、零位图。全部视觉均由代码绘制：CSS 粉彩模糊光斑、HTML/CSS 绘制手机机身与应用内四屏、内联 SVG 标志与 favicon、彩色首字圆形头像、lucide-react 图标与 div 彩屑。光斑之上覆盖一层微弱颗粒质感层（内联 SVG feTurbulence data URI，不透明度 0.04，fixed，pointer-events-none）。

## 品牌语气
温暖、鼓励、带一点轻快俏皮。句式简短，不制造愧疚感，不使用内卷或鸡血口号，宛如一位贴心帮你记事的好友。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/habit-tracker-app-landing-page · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
