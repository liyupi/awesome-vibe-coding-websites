---
name: "触感番茄钟专注计时器桌面版"
name_en: "Tactile Pomodoro Focus Timer Desk"
colors:
  studio_desk_linen: "#E4E0D6"
  ceramic_putty: "#F3F0E8"
  anodized_charcoal: "#1C1D20"
  signal_tangerine: "#FF5722"
  phosphor_sage: "#2E7D32"
  warm_brass: "#B08D57"
  graphite_hairline: "#CFC9BC"
typography:
  chassis_wordmark_section_labels: { family: "Space Grotesk", weights: [500, 600, 700] }
  task_list_items_ui_hints: { family: "Inter", weights: [400, 500, 600] }
  large_countdown_clock_engraved_scale_telemetry: { family: "JetBrains Mono", weights: [400, 500, 600, 700] }
spacing: "居中触感工作台布局（max-w-[1160px]），桌面端将主旋钮硬件模块（左 7 列）与环境声景调音台 + 任务队列与专注圆环机架（右 5 列）左右并置；390x844 移动端整洁纵向堆叠。"
radius: "精密工业模压造型：20px 外层硬件机壳、12px 内嵌子模块、6px 触感键帽以及正圆形旋钮表盘。"
---

# 触感番茄钟专注计时器桌面版 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **书桌亚麻灰** `#E4E0D6` — 外层宁静工作台桌面背景
- **陶瓷腻子白** `#F3F0E8` — 主模压硬件机身表面，配细腻倒角阴影
- **阳极氧化炭黑** `#1C1D20` — 内嵌计时显示屏边框、触感旋钮与主墨色
- **信号橘红** `#FF5722` — 标志性工业强调色：旋钮指针、开始/暂停主键与激活进度弧
- **荧光鼠尾草绿** `#2E7D32` — LED 运行指示灯、已完成冲刺圆点与环境音激活刻度
- **暖黄铜** `#B08D57` — 细腻金属滚花点缀与次级圆环刻度
- **石墨细线** `#CFC9BC` — 模压面板接缝、铭刻刻度槽与发丝分割线

## 字体排版
- **机身字标与模块标签** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **任务清单项与界面提示** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **大号倒计时时钟、铭刻刻度与遥测读数** — JetBrains Mono（OFL），字重 400/500/600/700。请自托管字体文件。

## 间距与圆角
- 间距：居中触感工作台布局（max-w-[1160px]），桌面端将主旋钮硬件模块（左 7 列）与环境声景调音台 + 任务队列与专注圆环机架（右 5 列）左右并置；390x844 移动端整洁纵向堆叠。
- 圆角：精密工业模压造型：20px 外层硬件机壳、12px 内嵌子模块、6px 触感键帽以及正圆形旋钮表盘。

## 动效语言
- 每枚触感开关与按键按下时均呈现干脆的物理下沉反馈（translateY(2px) + 阴影压缩）
- 指针拖拽旋转 SVG 专注表盘，吸附至 5 分钟刻度档位并同步触发 Web Audio 机械微棘轮声
- 所有动态弧线与弹性过渡均干净遵循 prefers-reduced-motion

## 视觉与图像风格
雕塑感 CSS + SVG 工业硬件渲染：带 60 道精密径向刻度的滚花铝制计时旋钮、信号橘红指针、内嵌 LED 矩阵状态条以及垂直开槽录音室推子滑轨——零外部图片。

## 品牌语气
沉静、克制、富有触感、经典德系工业明晰美学——每枚开关都具备清晰的物理操作隐喻，零数字冗余。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/tactile-pomodoro-focus-timer-desk · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
