---
name: "宠物医院预约与远程分诊小程序"
name_en: "Veterinary Telehealth Triage Mini-App"
rounded: "full"
colors:
  frosted_sage_daylight: "#F1F5F2"
  porcelain_glass_card: "#FFFFFF"
  warm_oat_sand: "#F5ECE0"
  deep_spruce_ink: "#152B28"
  soft_cedar_slate: "#556A65"
  care_teal_emerald: "#0F7A68"
  triage_amber: "#D97706"
  urgent_coral_rose: "#D64545"
typography:
  view_titles_pet_names_and_urgency_headings: { family: "Plus Jakarta Sans", weights: [500, 600, 700] }
  checklist_symptoms_care_instructions_and_chat_bubbles: { family: "Inter", weights: [400, 500, 600] }
  pet_weight_kg_lb_medication_dosages_queue_eta_and_clinic_km_distance: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "390px 移动视口内采用柔和舒展的 4px 间距节奏：屏幕左右留白 16px，卡片垂直间距 12px，卡片内边距 14px，所有症状勾选芯片、宠物切换胶囊、体重步进器与底部导航热区均 >=44px。桌面端（>640px）保留 40px 舞台外边距，将 410px 建筑感侧栏与 390px 移动展台以 52px 间距居中并排。"
radius: "主磨砂分诊卡与剂量计算卡 20px，症状切换卡与诊所列表行 14px，宠物切换胶囊、紧急等级徽章与急诊距离条 9999px，预约与护理抽屉顶部圆角 24px，桌面展台极简外框圆角 36px。"
---

# 宠物医院预约与远程分诊小程序 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **磨砂鼠尾草日光** `#F1F5F2` — 移动画布与桌面展示台的宁静磨砂日光主底色
- **陶瓷玻璃卡片** `#FFFFFF` — 半透明磨砂悬浮卡片、症状标签与抽屉面板（86-96% 不透明度配柔和模糊）
- **暖燕麦沙色** `#F5ECE0` — 温暖人文强调底色，用于宠物档案徽章、安抚贴士与当前照护卡
- **深云杉墨色** `#152B28` — 主标题、用药剂量数值、兽医姓名与高对比度正文墨色
- **柔雪松石板** `#556A65` — 次级护理指引、诊所距离、宠物品种标签与未选中导航
- **照护青翠绿** `#0F7A68` — 核心可信医疗主操作色、兽医在线指示点、居家观察安全档与已预约确认态
- **分诊琥珀** `#D97706` — 中度当日视频问诊等级与用药提醒高亮
- **急诊珊瑚红** `#D64545` — 紧急红旗症状警示条、急诊距离标点与高危症状标识

## 字体排版
- **视图标题、宠物名称与紧急等级标题** — Plus Jakarta Sans（OFL），字重 500/600/700。请自托管字体文件。
- **症状清单项、护理指引与问诊气泡** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **宠物体重 kg/lb、用药剂量、候诊时长与诊所公里距离** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：390px 移动视口内采用柔和舒展的 4px 间距节奏：屏幕左右留白 16px，卡片垂直间距 12px，卡片内边距 14px，所有症状勾选芯片、宠物切换胶囊、体重步进器与底部导航热区均 >=44px。桌面端（>640px）保留 40px 舞台外边距，将 410px 建筑感侧栏与 390px 移动展台以 52px 间距居中并排。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码绘制的温暖极简 SVG 矢量插画与 Lucide 图标，零外部图片请求。包含 [BRAND] 爪心十字几何标识、麦洛（金毛犬）与海苔（短毛猫）以及 [LEAD_VET] 的温暖极简矢量头像、三档 SVG 分诊紧急度标尺、多图层急诊路线矢量地图与模拟视频诊室音频波形。

## 形状与圆角
- 圆角规范：主磨砂分诊卡与剂量计算卡 20px，症状切换卡与诊所列表行 14px，宠物切换胶囊、紧急等级徽章与急诊距离条 9999px，预约与护理抽屉顶部圆角 24px，桌面展台极简外框圆角 36px。（规范档位：`full`）

## 动效语言
- 勾选或取消症状项时，实时紧急度评估仪表条与徽章底色在 260ms ease-out 内平滑过渡（青翠绿 -> 琥珀 -> 珊瑚红），零布局抖动。
- 通过步进器或滑块调整宠物体重时，重算后的护理剂量数值立即平滑刷新并触发 160ms 翡翠高亮扫光。
- 进入模拟 24/7 视频问诊室时，候诊卡平滑淡入为带柔和 SVG 语音波形条的在线诊室界面。
- 底部导航激活胶囊以 220ms cubic-bezier(0.22, 1, 0.36, 1) 顺滑滑动，视图切换 160ms 柔和过渡。
- 所有动态仪表、波形与呼吸指示灯均严格遵循 prefers-reduced-motion: reduce。

## 品牌语气
温暖、沉静、专业临床可信、富有同理心，在焦虑时刻依然一目了然、绝无制造恐慌的杂乱感。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/veterinary-telehealth-triage-mini-app · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
