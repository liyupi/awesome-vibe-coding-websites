---
name: "移动端数字货币转账键盘"
name_en: "Mobile Numeric Currency Transfer Pad"
rounded: "full"
colors:
  obsidian_stage: "#090A0E"
  machined_carbon: "#111319"
  graphite_keycap: "#191C26"
  hairline_steel: "#272C3B"
  volt_lime: "#C8FF2E"
  signal_cyan: "#38BDF8"
  crimson_overlimit: "#FF4D6D"
  glacier_white: "#F8FAFC"
  muted_pewter: "#8B94A7"
typography:
  oversized_rolling_currency_display_ui_labels: { family: "Space Grotesk Variable", weights: [500, 600, 700] }
  tabular_keycaps_balances_code_drawer: { family: "JetBrains Mono Variable", weights: [400, 500, 600] }
spacing: "视口居中单舞台弹性画布（min-h-[100dvh]，390px 移动端 px-4 py-6，1440px 桌面端 p-8），严格 0px 水平溢出。转账键盘容器限宽 max-w-[396px] w-full，内边距 20px，3 列数字键盘间距 10px，触控键帽高度不低于 54px。"
radius: "转账键盘外框 30px（rounded-[30px]），数字键帽 18px，快捷预设芯片全胶囊圆角（9999px），滑动发送轨道与拖拽滑块全胶囊圆角（9999px），角落 Controls/Code 胶囊全胶囊圆角（9999px）。"
---

# 移动端数字货币转账键盘 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **曜石舞台黑** `#090A0E` — 纯净零装饰暗黑陈列舞台背景
- **精加工碳黑** `#111319` — 独立转账键盘卡片主体底色，带细腻内缘高光
- **石墨键帽灰** `#191C26` — 浮起态数字键帽与快捷预设芯片静息底面
- **细钢描边灰** `#272C3B` — 分隔键帽、余额胶囊与滑轨槽的 1px 精密描边
- **电光青柠绿** `#C8FF2E` — 核心金融科技行动强调色，用于滑动转账滑块、进度尾迹与完成徽标
- **信号天青蓝** `#38BDF8` — 次级精密遥测强调色，用于收款人徽标与实时可用余额指示
- **超限绯红** `#FF4D6D` — 余额超限报错高亮、抖动描边环与余额不足警示
- **冰川纯白** `#F8FAFC` — 超大货币数字与高对比度键帽数字
- **雾锡次灰** `#8B94A7` — 收款句柄、余额说明与禁用提示次级文字

## 字体排版
- **超大滚动货币显示与界面标签** — Space Grotesk Variable（OFL），字重 500/600/700。请自托管字体文件。
- **等宽数字键帽、余额与代码抽屉** — JetBrains Mono Variable（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：视口居中单舞台弹性画布（min-h-[100dvh]，390px 移动端 px-4 py-6，1440px 桌面端 p-8），严格 0px 水平溢出。转账键盘容器限宽 max-w-[396px] w-full，内边距 20px，3 列数字键盘间距 10px，触控键帽高度不低于 54px。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码绘制的暗黑金融科技 UI 工艺，包含精密内镜面渐变、激活态滑轨背后的柔和径向微光、锐利 Lucide 矢量图标与动态绘制 SVG 确认对勾。零位图与零外部文件。

## 形状与圆角
- 圆角规范：转账键盘外框 30px（rounded-[30px]），数字键帽 18px，快捷预设芯片全胶囊圆角（9999px），滑动发送轨道与拖拽滑块全胶囊圆角（9999px），角落 Controls/Code 胶囊全胶囊圆角（9999px）。（规范档位：`full`）

## 动效语言
- 每个货币数字以 Motion 弹簧（stiffness 520、damping 34、mass 0.65）自 +18px Y 处淡入（opacity 0 -> 1）并向 -14px Y 处退出，同时容器字号随字符长度在 62px 至 38px 间平滑自适应缩放
- 键帽在按下瞬间压缩（scale 0.94、90ms）并自精准点击坐标向外扩散 320ms 圆形电光青柠半透明涟漪
- 金额超过 [AVAILABLE_BALANCE] 时，货币读数触发 360ms 阻尼水平弹簧抖动（关键帧 0、-10、10、-7、7、-3、0 px），同步闪烁超限绯红（#FF4D6D）描边脉冲
- 滑动发送滑块沿胶囊轨道顺滑移动并展开电光青柠进度尾迹，未达 82% 阈值松手时弹簧回弹，越过阈值后以 280ms 弹簧无缝形变为已确认回执横幅
- 全部动效严格遵循 prefers-reduced-motion，在减弱动效偏好下关闭抖动与滑动位移动画，改用干脆利落的即时透明度与色彩状态切换

## 品牌语气
高精密、富有动能、触感清晰、果断自信、零干扰。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/mobile-numeric-currency-transfer-pad · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
