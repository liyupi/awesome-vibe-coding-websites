---
name: "认证考试模拟测试应用"
name_en: "Certification Exam Mock Test App"
colors:
  exam_canvas: "#F6F7F9"
  sheet_white: "#FFFFFF"
  slate_ink: "#0F172A"
  muted_slate: "#64748B"
  focus_cobalt: "#2563EB"
  pass_emerald: "#059669"
  flag_amber: "#D97706"
  miss_crimson: "#DC2626"
typography:
  app_header_score_headlines_section_titles: { family: "Space Grotesk", weights: [600, 700] }
  question_scenarios_answer_choices_rationales: { family: "Inter", weights: [400, 500, 600] }
  countdown_clock_19_42_q_04_20_score_domain_weights: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "无边框移动端优先 PWA，在 390x844 移动端贴边铺满、在 1440x900 桌面端以 max-w-[440px] 居中优雅呈现（绝不绘制虚假 iPhone 边框/刘海），配备舒适的 >= 48px 选项行高与固定 64px 底部导航栏。"
radius: "利落 10px 选项卡片与答题卡方格，14px 考试启动与诊断报告卡片。"
---

# 认证考试模拟测试应用 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **考场浅灰画布** `#F6F7F9` — 低视觉疲劳的明快日光学习画布
- **试卷纯白** `#FFFFFF` — 题目卡片、选项行与底部导航栏
- **板岩题干墨** `#0F172A` — 高对比度题干正文与技术解析
- **沉稳板岩灰** `#64748B` — 领域标签、题号计数与计时器元数据
- **专注钴蓝** `#2563EB` — 选中选项边框、主操作 CTA 与当前激活标签
- **通过祖母绿** `#059669` — 正确答案揭晓与就绪通过徽标
- **标记琥珀** `#D97706` — 标记待查指示与预警薄弱域
- **失分绯红** `#DC2626` — 错选提示与低分知识域警示

## 字体排版
- **应用顶栏、分数主标题与分区标题** — Space Grotesk（OFL），字重 600/700。请自托管字体文件。
- **试题场景描述、选项文本与详细解析** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **倒计时（19:42）、题号 Q 04/20、得分百分比与领域权重** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：无边框移动端优先 PWA，在 390x844 移动端贴边铺满、在 1440x900 桌面端以 max-w-[440px] 居中优雅呈现（绝不绘制虚假 iPhone 边框/刘海），配备舒适的 >= 48px 选项行高与固定 64px 底部导航栏。
- 圆角：利落 10px 选项卡片与答题卡方格，14px 考试启动与诊断报告卡片。

## 动效语言
- 切题时的利落进度条步进与细腻滑动过渡
- 顺滑上拉的答题卡导航抽屉，以及交卷后带动画效果的 SVG 备考就绪度圆环

## 视觉与图像风格
纯粹利落的学术界面图形：动画 SVG 备考就绪度圆环、内联 SVG 四大知识域掌握度横向柱状图与 4x5 答题卡导航网格。零外部照片。

## 品牌语气
利落的瑞士学术精密感——超高可读性、作答过程中零杂乱干扰，以及有理有据的工程级解析。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/certification-exam-mock-test-app · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
