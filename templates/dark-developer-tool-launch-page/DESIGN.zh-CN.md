---
name: "深色开发者工具发布页"
name_en: "Dark Developer Tool Launch Page"
colors:
  ink: "#0A0B0D"
  panel: "#111317"
  panel_2: "#171A1F"
  line: "#22262D"
  line_strong: "#323842"
  text: "#E7E9EC"
  muted: "#8C939D"
  faint: "#5B626C"
  signal: "#C6F432"
  signal_ink: "#0A0B0D"
  add: "#3DDC97"
  add_bg: "rgba(61,220,151,0.09)"
  del: "#FF6B6B"
  del_bg: "rgba(255,107,107,0.09)"
  warn: "#F5B841"
  info: "#6CB4FF"
typography:
  display_hero_headline_56px_desktop_38px_mobile_weight_600_tracking_0_03em_line_height_1_02_section_headings_36px_28px_weight_600_tracking_0_02em_stat_numbers: { family: "Space Grotesk", weights: [500, 600, 700] }
  text_body_16px_1_6_weight_400_card_titles_16px_weight_500_buttons_14px_weight_500: { family: "Inter", weights: [400, 500, 600] }
  mono_terminal_13_5px_1_7_diff_13px_1_65_install_commands_15px_eyebrows_and_labels_12px_uppercase_tracking_0_08em_all_numbers_kbd_keys_chips_version_tags: { family: "JetBrains Mono", weights: [400, 500, 700] }
spacing: "容器最大宽度 1200px，左右内边距 24px（640px 以下为 16px）。各区块之间以通栏 1px Line 边框分隔，桌面端上下内边距 112px，移动端 72px。网格在 Line 颜色背景上使用 1px 间距，使相邻单元格共享细线边框。卡片内边距 24px。基础单位 4px，节奏紧凑，不留巨大空带。"
radius: "按钮、芯片、kbd 按键、输入框与标签为 6px；终端窗口、Diff 查看器、安装框、快捷键浮层面板与特性网格外框为 10px；仅严重级别圆点与快捷键提示芯片使用 999px。"
---

# 深色开发者工具发布页 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **墨黑 Ink** `#0A0B0D` — 页面背景、终端主体背景
- **面板 Panel** `#111317` — 卡片、Diff 查看器主体、安装框、快捷键浮层面板
- **二级面板 Panel 2** `#171A1F` — 终端与 Diff 标题栏、代码块头行、悬停行、键盘按键
- **细线 Line** `#22262D` — 所有 1px 细边框与分隔线、非激活基准柱状轨道
- **强调线 Line Strong** `#323842` — 悬停边框、非激活基准柱体、kbd 底部边框
- **主文字 Text** `#E7E9EC` — 标题与正文文字
- **次文字 Muted** `#8C939D` — 辅助文案、行号、终端提示符路径、标签
- **弱文字 Faint** `#5B626C` — 脚注、禁用态、Diff 上下文行号槽
- **信号绿 Signal** `#C6F432` — 唯一强调色：主按钮、自身产品基准柱体、激活标签下划线、焦点环、终端光标、提示符中的 git 分支、Latest 标签、字标图形
- **信号绿反色字 Signal Ink** `#0A0B0D` — Signal 按钮与标签上的文字颜色
- **新增绿 Add** `#3DDC97` — 新增行 +/- 槽位符号与文字着色、成功勾选图标、'perf' 与 'fix' 更新日志标签
- **新增行底色 Add BG** `rgba(61,220,151,0.09)` — Diff 新增行背景
- **删除红 Del** `#FF6B6B` — 删除行符号、'high' 严重级别圆点与标签、'breaking' 标签
- **删除行底色 Del BG** `rgba(255,107,107,0.09)` — Diff 删除行背景
- **警告黄 Warn** `#F5B841` — 'medium' 严重级别圆点与标签
- **信息蓝 Info** `#6CB4FF` — 'low' 严重级别圆点与标签、'feat' 更新日志标签、代码关键字

## 字体排版
- **展示标题：首屏主标题（桌面端 56px / 移动端 38px，字重 600，字距 -0.03em，行高 1.02）、区块标题（36px / 28px，字重 600，字距 -0.02em）、统计数字** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **正文与界面：正文 16px/1.6 字重 400、卡片标题 16px 字重 500、按钮 14px 字重 500** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **等宽文本：终端（13.5px/1.7）、Diff（13px/1.65）、安装命令（15px）、眉标与标签（12px 大写，字距 0.08em）、所有数字、kbd 按键、芯片、版本标签** — JetBrains Mono（OFL），字重 400/500/700。请自托管字体文件。

## 间距与圆角
- 间距：容器最大宽度 1200px，左右内边距 24px（640px 以下为 16px）。各区块之间以通栏 1px Line 边框分隔，桌面端上下内边距 112px，移动端 72px。网格在 Line 颜色背景上使用 1px 间距，使相邻单元格共享细线边框。卡片内边距 24px。基础单位 4px，节奏紧凑，不留巨大空带。
- 圆角：按钮、芯片、kbd 按键、输入框与标签为 6px；终端窗口、Diff 查看器、安装框、快捷键浮层面板与特性网格外框为 10px；仅严重级别圆点与快捷键提示芯片使用 999px。

## 动效语言
- 区块显现：每个区块标题与内容块在 20% 进入视口时淡入上移一次（opacity 0 至 1，y 16px 至 0，0.5s，缓动 [0.22, 1, 0.36, 1]）；子元素错峰 0.06s。
- 首屏终端：命令按每字符 32ms 逐字输入，配闪烁块状光标（Signal，1s steps）；输出行间隔 110ms 逐行出现；旋转器按 80ms 轮播盲文帧 ⠋⠙⠹⠸⠼⠴⠦⠧⠇⠏ 共 900ms 后替换为结果行。会话 2 结束后等待 2.6s，主体 0.3s 淡出并重播会话 1。仅在视口内运行，离屏或标签页隐藏时暂停。
- Diff 查看器：35% 进入视口时，三条批注按序间隔 1.1s 展开。每条锚定行先触发 1.2s pulse-line 高亮，随后批注卡片由高度 0 展开至 auto 且透明度 0 至 1（0.45s）；右侧问题清单对应项从空心圆点变为实心严重级别圆点。
- 基准柱状竞速：图表 40% 进入视口时，柱条从宽度 0 增长至目标值（1.1s，缓动 [0.22, 1, 0.36, 1]，自上而下错峰 0.12s），数字通过 Motion animate() 同步计数，秒数保留一位小数、数量取整数。切换标签页时从 0 重播。
- 微交互：复制按钮将 Lucide Copy 切换为 Check 并伴随 0.15s 缩放弹跳，底部居中展示 Toast「已复制：<command>」1.8s；按钮悬停上移 1px 并提亮；芯片和卡片悬停边框变为 Line Strong；激活标签下划线通过共享 layoutId 平滑滑动。
- 快捷键浮层：遮罩 0.2s 淡入至 rgba(10,11,13,0.72) 并叠加 backdrop-blur 6px；面板 0.2s 从 0.97 缩放至 1 并淡入；按 Esc 或点击遮罩反向收起。
- 更新日志展开：较早版本条目在 0.35s 内由高度 0 展开至 auto 并淡入。
- prefers-reduced-motion：禁用打字、旋转器与循环（终端静态完整渲染会话 1 并提供重播按钮切换会话 2），Diff 批注默认全开，柱体与数字直达终态，显现立即生效，关闭平滑滚动。浮层与 Toast 保持可见但移除缩放与位移。

## 视觉与图像风格
不使用照片与插画。全部视觉张力来自代码绘制的界面：终端窗口、Diff 查看器、柱状图、细线网格、首屏下方带径向淡出遮罩的极淡 48px 背景网格，以及覆盖全页的 3.5% SVG 噪点层。字标图形为内联 SVG：20x20 Signal 圆角正方形（圆角 5），内置两条长度不等的 Ink 横杠（如两条 Diff 行），下方横杠右偏 4px。图标使用 Lucide 18–20px，描边 1.75。

## 品牌语气
精炼、技术化且自信，宛如一份撰写精良的 README。短句、具体数字、真实命令名，杜绝浮夸营销词（不得出现「革命性」「极速飙升」「超级赋能」「魔法」等词）。凡是开发者会在终端中输入或阅读的内容均使用等宽字体。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/dark-developer-tool-launch-page · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
