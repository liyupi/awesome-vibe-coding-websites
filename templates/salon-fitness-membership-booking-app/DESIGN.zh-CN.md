---
name: "精品健身与沙龙会员预约 App"
name_en: "Salon Fitness Membership Booking App"
colors:
  warm_alabaster: "#FAF7F2"
  porcelain_surface: "#FFFFFF"
  soft_charcoal: "#1A1917"
  warm_terracotta: "#C85A32"
  calm_sage: "#4A6B5D"
  linen_tint: "#F0EAE0"
  warm_hairline: "#E4DDD2"
typography:
  studio_brand_masthead_class_sanctuary_titles_and_membership_pass_heading: { family: "Instrument Serif", weights: [400] }
  schedule_list_instructor_bios_booking_policies_and_navigation: { family: "Inter", weights: [400, 500, 600] }
  class_times_08_30_am_spot_counts_2_spots_left_credits_8_left_and_pass_id: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "真正的全宽响应式 PWA（绝无虚假手机外框！）。桌面端 1440x900：232px 沉静左侧边栏（品牌标识、4 个视图切换、有效课次徽章、[MEMBER_NAME] 会员卡摘要）+ 均衡的 8:4 预约工作区（左侧：工作室空间视觉画廊 + 互动式 7 日团课与 1 对 1 私教课表；右侧：粘性数字会员卡预览 + 下一场已预约课程摘要，让桌面首屏同时呈现质感待客空间摄影与实时会员卡实用功能！）。移动端 390x844：紧凑的 56px 纯不透明顶栏、横向工作室空间精选 + 日期选择条 + 课程列表，以及原生感 64px 4 标签底部导航栏（预约、日程、会籍卡、我的），四项在同一基线上齐平对齐。"
radius: "温润的待客空间建筑曲线：工作室摄影卡片与数字会员卡采用 18px，课表行与预约抽屉采用 12px，课程类别胶囊与预约按钮采用 999px。"
---

# 精品健身与沙龙会员预约 App — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **暖雪花石膏** `#FAF7F2` — 宁静柔和的全宽工作室主背景色
- **温润瓷白表面** `#FFFFFF` — 课表行、工作室空间卡片与预约确认面板
- **柔炭黑** `#1A1917` — 主标题、数字会员卡深色卡面与激活态图标
- **暖陶土红** `#C85A32` — 主「预约席位」行动按钮、当前选中日期高亮与余位紧张徽章
- **静谧鼠尾草绿** `#4A6B5D` — 已预约/已确认徽章、剩余课次强调色与恢复课程标签
- **亚麻浅底** `#F0EAE0` — 筛选胶囊填充、日期选择栏与柔和卡片底色
- **温润细线** `#E4DDD2` — 利落的 1px 结构分隔边框

## 字体排版
- **工作室品牌刊头、课程空间标题与会员卡标题** — Instrument Serif（OFL），字重 400。请自托管字体文件。
- **课表列表、教练简介、预约政策与导航栏** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **课程时间（08:30 AM）、余位计数（「仅剩 2 席」）、课次点数（「剩余 8 次」）与会员卡编号** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：真正的全宽响应式 PWA（绝无虚假手机外框！）。桌面端 1440x900：232px 沉静左侧边栏（品牌标识、4 个视图切换、有效课次徽章、[MEMBER_NAME] 会员卡摘要）+ 均衡的 8:4 预约工作区（左侧：工作室空间视觉画廊 + 互动式 7 日团课与 1 对 1 私教课表；右侧：粘性数字会员卡预览 + 下一场已预约课程摘要，让桌面首屏同时呈现质感待客空间摄影与实时会员卡实用功能！）。移动端 390x844：紧凑的 56px 纯不透明顶栏、横向工作室空间精选 + 日期选择条 + 课程列表，以及原生感 64px 4 标签底部导航栏（预约、日程、会籍卡、我的），四项在同一基线上齐平对齐。
- 圆角：温润的待客空间建筑曲线：工作室摄影卡片与数字会员卡采用 18px，课表行与预约抽屉采用 12px，课程类别胶囊与预约按钮采用 999px。

## 动效语言
- 移动端采用顺滑上滑的预约确认抽屉（桌面端为居中弹窗），清晰展示余位数量、提前 12 小时免费取消政策与一键「确认预约」。
- 利落的课次余额实时刷新与候补队列切换反馈（在 prefers-reduced-motion 下改为即时状态切换）。

## 视觉与图像风格
6 张风格统一的精品工作室建筑室内实拍照片（reformer-studio、mat-movement-loft、infrared-recovery、strength-sanctuary、botanical-lounge、stretch-equipment）——每张照片在精选工作室空间与课程横幅中各自独立呈现，绝不在相邻卡片中重复出现；同时为全部 4 位教练与 [MEMBER_NAME] 绘制温润定制的 SVG 编辑风人像头像（绝不使用单调的纯字母圆圈！）。

## 品牌语气
建筑庇护所般的温润感、从容自在的待客之道、克制利落的编辑排版气质。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/salon-fitness-membership-booking-app · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
