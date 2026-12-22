---
name: "客户入驻清单门户"
name_en: "Customer Onboarding Checklist Portal"
colors:
  portal_canvas: "#F7F8FA"
  card_pure: "#FFFFFF"
  ink_slate: "#0F172A"
  muted_slate: "#64748B"
  trust_cobalt: "#2563EB"
  done_emerald: "#059669"
  risk_amber: "#D97706"
typography:
  headings_checklist_tasks_instructions_modals: { family: "Inter", weights: [400, 500, 600, 700] }
  completion_phase_indices_01_04_relative_deadlines_csv_specs: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "均衡的 max-w-6xl 双栏高管门户布局（左侧 8 列分阶段共同行动计划 + 右侧 4 列就绪度圆环、实施联系人、资料库与动态栏），在 390x844 移动端顺畅堆叠。"
radius: "按钮与胶囊采用 8px，阶段容器与预览弹窗采用 12px。"
---

# 客户入驻清单门户 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **门户浅灰底** `#F7F8FA` — 沉静的浅色中性背景
- **卡片纯白** `#FFFFFF` — 浮起的阶段卡片、任务行与资料预览弹窗
- **深板岩墨** `#0F172A` — 主标题、任务名称与完成百分比数字
- **柔板岩灰** `#64748B` — 辅助描述、负责人徽章与截止标签
- **信任钴蓝** `#2563EB` — 当前活跃阶段强调色与交互主按钮
- **完成祖母绿** `#059669` — 已完成里程碑与 SVG 上线就绪度圆环
- **风险琥珀** `#D97706` — 「阻塞 / 需关注」升级预警胶囊

## 字体排版
- **标题、清单任务、操作指引与弹窗内容** — Inter（OFL），字重 400/500/600/700。请自托管字体文件。
- **完成百分比、阶段编号（01/04）、相对截止时间与 CSV 字段规范** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：均衡的 max-w-6xl 双栏高管门户布局（左侧 8 列分阶段共同行动计划 + 右侧 4 列就绪度圆环、实施联系人、资料库与动态栏），在 390x844 移动端顺畅堆叠。
- 圆角：按钮与胶囊采用 8px，阶段容器与预览弹窗采用 12px。

## 动效语言
- 每勾选完成一项入驻里程碑时，SVG 圆形进度环平滑过渡动画
- 任务操作指引与 CSM 内部备注徽章采用利落的手风琴展开动效

## 视觉与图像风格
纯粹代码绘制的高管级 UI：带动画的 SVG 上线就绪度环形仪表、联合品牌几何徽标（[VENDOR_BRAND] × [CLIENT_NAME]）、字母缩略联系人头像及清爽的文档预览页。零外部图片。

## 品牌语气
沉稳、专业高管气质、令人安心且条理分明——洁净纯白表面、克制的祖母绿完成态，以及一目了然的权责分工。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/customer-onboarding-checklist-portal · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
