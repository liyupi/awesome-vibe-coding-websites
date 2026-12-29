---
name: "口腔诊所预约小程序"
name_en: "Dental Clinic Appointment Mini-App"
rounded: "full"
colors:
  daylight_mist: "#EEF5F8"
  frosted_porcelain: "#FFFFFF"
  glacier_surface: "#E3EFF4"
  clinical_cerulean: "#0284C7"
  botanical_mint: "#0D9488"
  soft_coral_alert: "#E11D48"
  deep_slate_ink: "#0F172A"
  calm_steel: "#475569"
  crystal_hairline: "#CBDCE6"
typography:
  display_app_headers: { family: "Plus Jakarta Sans", weights: [500, 600, 700] }
  body_clinical_controls: { family: "Inter", weights: [400, 500, 600] }
  tooth_codes_wear_telemetry_pass_ids: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "<=640px 移动端采用舒展原生节奏，左右 16px 屏边距、卡片纵间距 12px、点击热区 >=44px、底部固定 68px 磨砂导航栏。>640px 桌面端采用居中双栏日光诊所展示台（max-w-1160px，48px 栏间距），平衡排布 396px x 812px 移动视口框架与 420px 场景控制面板。"
radius: "柔和陶瓷精密几何体系：主磨砂卡片与底部抽屉 20px、牙位图凹槽与医生卡片 14px、症状胶囊与状态标签 9999px、桌面端无品牌视口框 36px。"
---

# 口腔诊所预约小程序 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **晨雾微蓝** `#EEF5F8` — 移动端清透晨光主背景与舒展桌面画布底色
- **磨砂白瓷** `#FFFFFF` — 半透明磨砂卡片、底部抽屉与桌面场景控制台表面
- **冰川浅釉** `#E3EFF4` — 凹陷牙位图托盘、分段切换槽与轻量化信息徽标底色
- **诊疗晴蓝** `#0284C7` — 选中牙位高亮、激活时段、牙套佩戴进度环与主按钮强调色
- **植萃薄荷** `#0D9488` — 空余诊室状态胶囊、连胜徽章与已确认状态辅助强调色
- **柔珊瑚警示** `#E11D48` — 交互牙弓图上敏感或酸痛症状标记点警示色
- **深岩墨色** `#0F172A` — 高对比度临床标题、医生姓名与等宽价格主文字
- **沉静钢灰** `#475569` — 次级诊疗说明、医生职称与耗时标注文字
- **晶透细线** `#CBDCE6` — 1px 磨砂卡片描边、牙弓分隔线与建筑感框体接缝

## 字体排版
- **展示标题与顶栏** — Plus Jakarta Sans（OFL），字重 500/600/700。请自托管字体文件。
- **正文与诊疗控件** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **牙位编码、佩戴遥测与报到码** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：<=640px 移动端采用舒展原生节奏，左右 16px 屏边距、卡片纵间距 12px、点击热区 >=44px、底部固定 68px 磨砂导航栏。>640px 桌面端采用居中双栏日光诊所展示台（max-w-1160px，48px 栏间距），平衡排布 396px x 812px 移动视口框架与 420px 场景控制面板。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码绘制，零外部图片请求：极简解剖美学 SVG 上下牙弓交互图（含 20 颗独立可点选牙位）、几何白瓷棱镜品牌徽标 SVG、原创几何插画风格医生头像徽章、交互式 HTML5 Canvas 牙套佩戴光环、确定性几何 SVG 诊所报到二维码矩阵，以及 Lucide 矢量图标。

## 形状与圆角
- 圆角规范：柔和陶瓷精密几何体系：主磨砂卡片与底部抽屉 20px、牙位图凹槽与医生卡片 14px、症状胶囊与状态标签 9999px、桌面端无品牌视口框 36px。（规范档位：`full`）

## 动效语言
- 症状标签与底部导航切换使用 180ms cubic-bezier(0.22, 1, 0.36, 1) 滑动胶囊指示器
- 打开预约确认单与添加家庭成员抽屉时触发 240ms 阻尼上滑与淡雾半透明遮罩
- 点选交互牙弓图中的任意牙齿时呈现顺滑的 SVG 釉质高亮脉冲与柔光描边
- 隐形牙套佩戴进度环后方运行 60fps HTML5 Canvas 柔光日光光晕，并在 prefers-reduced-motion 下平稳暂停

## 品牌语气
沉静通透、专业克制而令人安心、零冗余且沐浴在柔光日光之中——宛如一座洁净陶瓷质感建筑诊所化身为随身口腔护理助手。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/dental-clinic-appointment-mini-app · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
