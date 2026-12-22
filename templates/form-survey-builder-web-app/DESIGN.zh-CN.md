---
name: "表单问卷搭建 Web 应用"
name_en: "Form Survey Builder Web App"
colors:
  warm_studio_white: "#FAF9F6"
  porcelain_surface: "#FFFFFF"
  crisp_ink: "#18181B"
  royal_indigo: "#4F46E5"
  warm_tangerine: "#F97316"
  mint_complete: "#10B981"
  studio_hairline: "#E7E5DF"
typography:
  brand_mark_conversational_question_headlines_and_kpi_numbers: { family: "Plus Jakarta Sans", weights: [600, 700] }
  inspector_fields_choice_options_and_submission_table_rows: { family: "Inter", weights: [400, 500, 600] }
  question_numbers_01_keyboard_hints_press_enter_logic_badges_and_nps_scores: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "1440x900 桌面端采用利落的 3 栏 SaaS 工作室外壳：56px 顶栏（品牌、表单切换下拉菜单、3 个模式标签“搭建 | 预览 | 答卷 (12)”、“发布 / 复制链接”按钮）、268px 左侧题目列表与添加题型栏、宽敞居中的实时题目画布（以答卷人真实视角渲染当前选中题目，并附带条件逻辑胶囊！）以及 320px 右侧题目与逻辑检查器。390x844 移动端呈现清爽单行分段视图切换器（“搭建”、“预览”、“答卷”），零横向溢出。"
radius: "现代亲和 SaaS 曲线：居中实时题目卡片与分析组件 16px，题型卡片与逻辑卡片 10px，按钮与输入框 8px。"
---

# 表单问卷搭建 Web 应用 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **暖白工作室底色** `#FAF9F6` — 主通透画布背景
- **瓷白面板** `#FFFFFF` — 题目预览卡、左侧大纲栏与右侧属性检查器
- **锐利墨黑** `#18181B` — 主标题、当前题目正文与高对比度控件
- **皇家靛蓝** `#4F46E5` — 主预览/发布操作按钮、选中字段边框与选项徽章
- **活力暖橘** `#F97316` — 条件逻辑分支标识、评分星标与次级图表强调色
- **薄荷完成绿** `#10B981` — NPS 推荐者区间、已发布状态胶囊与 CSV 导出确认
- **工作室发丝线** `#E7E5DF` — 利落 1px 面板分隔线

## 字体排版
- **品牌标识、对话式题目标题与 KPI 数字** — Plus Jakarta Sans（OFL），字重 600/700。请自托管字体文件。
- **检查器表单项、选项文案与答卷表格行** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **题目编号（01）、快捷键提示（按 Enter ↵）、逻辑徽章与 NPS 分值** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：1440x900 桌面端采用利落的 3 栏 SaaS 工作室外壳：56px 顶栏（品牌、表单切换下拉菜单、3 个模式标签“搭建 | 预览 | 答卷 (12)”、“发布 / 复制链接”按钮）、268px 左侧题目列表与添加题型栏、宽敞居中的实时题目画布（以答卷人真实视角渲染当前选中题目，并附带条件逻辑胶囊！）以及 320px 右侧题目与逻辑检查器。390x844 移动端呈现清爽单行分段视图切换器（“搭建”、“预览”、“答卷”），零横向溢出。
- 圆角：现代亲和 SaaS 曲线：居中实时题目卡片与分析组件 16px，题型卡片与逻辑卡片 10px，按钮与输入框 8px。

## 动效语言
- 对话式预览播放器内题目切换采用顺滑纵向滑动过渡（遵循 prefers-reduced-motion 时即时切换）。
- 用户在预览中完成作答提交时，触发动态 SVG 完成进度条与 NPS 图表实时刷新。

## 视觉与图像风格
利落交互式 SaaS 质感：精致排版的实时表单题目预览卡，配备富有触感的 NPS 0–10 分按钮、交互式星级/量表打分、可视化条件逻辑规则连线卡片（“若评分 <= 6 → 跳转至第 4 题”），以及清爽的 SVG 数据分析图表（NPS 半圆仪表盘 + 评分分布直方图 + 完成率漏斗）。

## 品牌语气
明亮现代工作室工艺、亲和清晰的信息层级，点缀富有活力的靛蓝与暖橘色。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/form-survey-builder-web-app · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
