---
name: "求职追踪与简历定制应用"
name_en: "Job Search Tracker Resume Tailor App"
colors:
  workspace_alabaster: "#F6F7F9"
  clean_card_white: "#FFFFFF"
  slate_carbon_ink: "#111827"
  focus_indigo: "#4338CA"
  ats_match_emerald: "#059669"
  gap_alert_amber: "#D97706"
typography:
  app_navigation_column_headings_and_ats_resume_header: { family: "Plus Jakarta Sans", weights: [500, 600, 700] }
  application_details_jd_input_prep_checklists_and_cv_bullets: { family: "Inter", weights: [400, 500, 600] }
  ats_match_salary_ranges_keyword_pills_and_status_counts: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "1440x900 桌面端呈舒展全视口应用布局（4 栏看板或分屏 JD 分析器）；390x844 移动端切换为清爽纵向标签与单栏卡片列表，零横向溢出。"
radius: "利落 8px-10px SaaS 卡片，搭配清晰的 1px 边框与整洁的胶囊标签。"
---

# 求职追踪与简历定制应用 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **工作区雪花石膏** `#F6F7F9` — 主外层求职工作台画布底色
- **纯净卡片白** `#FFFFFF` — 看板卡片、关键词分析面板与可打印简历纸面
- **板岩碳墨** `#111827` — 核心展示排版、标题与打印墨色
- **专注靛蓝** `#4338CA` — 选中视图标签、简历定制按钮与「面试中」阶段点缀
- **ATS 匹配翡翠绿** `#059669` — 已匹配关键词芯片、「已获 Offer」列与高匹配得分环
- **缺口提示琥珀** `#D97706` — 缺失关键词胶囊与待办准备提醒

## 字体排版
- **应用导航、看板列标题与 ATS 简历页眉** — Plus Jakarta Sans（OFL），字重 500/600/700。请自托管字体文件。
- **投递详情、JD 输入区、面试准备清单与简历要点** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **ATS 匹配度 %、薪资区间、关键词标签与状态计数** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：1440x900 桌面端呈舒展全视口应用布局（4 栏看板或分屏 JD 分析器）；390x844 移动端切换为清爽纵向标签与单栏卡片列表，零横向溢出。
- 圆角：利落 8px-10px SaaS 卡片，搭配清晰的 1px 边框与整洁的胶囊标签。

## 动效语言
- 顺滑的阶段流转过渡、勾选经历要点时动态重绘的 SVG ATS 匹配得分环、滑出式岗位准备抽屉，并严格尊重 prefers-reduced-motion。

## 视觉与图像风格
纯代码绘制的 SVG ATS 匹配仪表圆环、看板阶段进度条、关键词缺口标签，以及清晰的可打印 A4/Letter 简历画布。

## 品牌语气
专注、赋能、结构清晰、一目了然——从容推进求职节奏。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/job-search-tracker-resume-tailor-app · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
