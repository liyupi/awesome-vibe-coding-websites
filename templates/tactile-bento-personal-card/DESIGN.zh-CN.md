---
name: "触感 Bento 个人名片"
name_en: "Tactile Bento Personal Card"
colors:
  warm_studio_canvas: "#F7F5F0"
  porcelain_tile: "#FFFFFF"
  obsidian_ink: "#14161B"
  cobalt_craft: "#2563EB"
  tangerine_spark: "#F97316"
  live_emerald: "#10B981"
  stone_border: "#E6E2D8"
typography:
  name_display_tile_headings_and_large_kpi_numerals: { family: "Plus Jakarta Sans", weights: [600, 700, 800] }
  bio_summary_project_descriptions_and_timeline_items: { family: "Inter", weights: [400, 500, 600] }
  live_digital_clock_09_42_18_pst_handle_years_and_vcard_tag: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "在 max-w-[1120px] 容器内严密编排对称 12 列 Bento 网格（杜绝底部参差空洞——每一行均严丝合缝收束为工整矩形！）。顶部配备严格对齐 max-w-[1120px] 的纤细工具栏，集成音效开/静音开关、打印简介 PDF 按钮与下载 .vcf 主按钮。在 390x844 移动端平顺折叠为单列/双列触感 Bento 堆叠且零横向溢出。"
radius: "饱满柔和的触感 Bento 弧度：Bento 磁贴 22px 圆角、内嵌 UI 预览与按钮 12px 圆角、可拖拽技能标签与在线状态胶囊 999px 全圆角。"
---

# 触感 Bento 个人名片 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **温润画室纸面** `#F7F5F0` — 主背景触感纸面桌面底色
- **瓷白磁贴** `#FFFFFF` — 带细腻触感描边的悬浮 Bento 卡片表面
- **黑曜墨黑** `#14161B` — 主展示标题文字、深色对比地图/时钟磁贴及打印油墨色
- **钴蓝匠心** `#2563EB` — 「预约交流」主行动按钮、激活技能高亮与交互式 UI 预览点缀色
- **橘焰火花** `#F97316` — 可把玩作品高亮、地图呼吸信标与贴纸风点缀徽章
- **在线翠绿** `#10B981` — 可承接项目实时脉冲圆点与 vCard 下载成功轻提示
- **砂石描边** `#E6E2D8` — 利落 1px 触感卡片边缘分隔线

## 字体排版
- **姓名大字标、磁贴标题与核心 KPI 数字** — Plus Jakarta Sans（OFL），字重 600/700/800。请自托管字体文件。
- **个人简介、项目说明与履历时间轴条目** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **实时电子时钟（09:42:18 CST）、社交账号、履历年份与 vCard 标签** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：在 max-w-[1120px] 容器内严密编排对称 12 列 Bento 网格（杜绝底部参差空洞——每一行均严丝合缝收束为工整矩形！）。顶部配备严格对齐 max-w-[1120px] 的纤细工具栏，集成音效开/静音开关、打印简介 PDF 按钮与下载 .vcf 主按钮。在 390x844 移动端平顺折叠为单列/双列触感 Bento 堆叠且零横向溢出。
- 圆角：饱满柔和的触感 Bento 弧度：Bento 磁贴 22px 圆角、内嵌 UI 预览与按钮 12px 圆角、可拖拽技能标签与在线状态胶囊 999px 全圆角。

## 动效语言
- Bento 磁贴悬停时呈现弹性轻抬（translateY -3px + 利落投影），标签点击触发俏皮触感缩放，技能芯片支持拖拽与点击重排。
- 平滑的「预约交流」侧滑抽屉与实时跳动时钟（在 prefers-reduced-motion 下优雅降级为干净静态展示）。

## 视觉与图像风格
拒绝简陋首字母圆圈头像：在主简介磁贴中绘制温润定制编辑风 SVG 人物肖像（表现 [PERSON_NAME]），在两张精选作品磁贴中内嵌丰富的代码绘制微型可交互 UI 控件（例如实时微型配色对比度试色组件 + 微型音频/滑块控制面板），并配备带发光脉冲定位标的极简矢量建筑风城市地图磁贴。

## 品牌语气
温润、富有触感、轻快俏皮又不失犀利精准的设计工程师工艺质感。

---
灵感来源：Tactile Bento Personal Card — https://bencho.dev/
— VibeFather 原创提示词 · https://vibefather.ai/t/tactile-bento-personal-card · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
