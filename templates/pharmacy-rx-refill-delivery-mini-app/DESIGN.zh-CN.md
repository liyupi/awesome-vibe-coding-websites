---
name: "社区药房处方续配与速递小程序"
name_en: "Pharmacy Rx Refill Delivery Mini-App"
rounded: "full"
colors:
  frosted_mist_canvas: "#EEF5F7"
  porcelain_glass_surface: "#FFFFFF"
  deep_apothecary_ink: "#0F2429"
  calm_clinical_slate: "#4E666C"
  apothecary_emerald: "#0E8A6E"
  mint_frost_tint: "#D8F4EA"
  courier_cobalt: "#2563EB"
  dosage_amber: "#D97706"
typography:
  display_and_view_headings: { family: "Plus Jakarta Sans", weights: [500, 600, 700] }
  ui_labels_descriptions_and_chat_bubbles: { family: "Inter", weights: [400, 500, 600] }
  dosage_times_rx_batch_ids_prices_and_eta_countdowns: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "390px 移动外壳内采用紧凑 4px 基准节奏：左右 16px 安全边距、12px 卡片间距、14px 卡片内边距，所有筛选胶囊、步进器与底部导航热区均不小于 44px。桌面端（>640px）采用 48px 展台留白，居中排列 420px 左侧控制台与 390px 建筑感移动视口外壳，栏距 56px。"
radius: "主磨砂卡片 18px、内部图块与药品插画盒 14px、症状筛选胶囊与状态徽章 9999px、上滑抽屉顶部圆角 24px、桌面端展台移动视口外框圆角 36px。"
---

# 社区药房处方续配与速递小程序 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **霜雾晨光画布** `#EEF5F7` — 主体霜感日光背景与桌面端环境展台底色
- **瓷白磨砂表面** `#FFFFFF` — 抬升态半透明磨砂卡片（78-92% 不透明度，配细描边与模糊）
- **深邃药典墨青** `#0F2429` — 主标题、标价、剂量读数与高对比度正文
- **静谧临床岩灰** `#4E666C` — 辅助说明、成分副标、未选中标签与元信息
- **药房翠绿** `#0E8A6E` — 主操作按钮、激活标签指示、续配就绪徽章与依从环进度
- **薄荷霜晕** `#D8F4EA` — 柔和翠绿徽章底色、选中症状胶囊衬底与安全提示横幅
- **配送钴蓝** `#2563EB` — 30 分钟实时骑手路径线、活跃定位标与药师在线指示
- **提醒琥珀** `#D97706` — 晚间待服药提醒标签、低余量续配预警与关注高亮

## 字体排版
- **展示标题与视图标题** — Plus Jakarta Sans（OFL），字重 500/600/700。请自托管字体文件。
- **界面标签、正文说明与聊天气泡** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **服药时间、处方编号、标价与 ETA 倒计时** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：390px 移动外壳内采用紧凑 4px 基准节奏：左右 16px 安全边距、12px 卡片间距、14px 卡片内边距，所有筛选胶囊、步进器与底部导航热区均不小于 44px。桌面端（>640px）采用 48px 展台留白，居中排列 420px 左侧控制台与 390px 建筑感移动视口外壳，栏距 56px。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码绘制的矢量插画与 Lucide 图标，零外部图片请求。每款 OTC 药盒、滴瓶、舒缓膏与处方药瓶均以定制极简 SVG 药房包装插画呈现；配送页内置多层矢量社区街区 SVG 地图与动态骑手路径；药师咨询页采用简洁几何矢量头像徽章。

## 形状与圆角
- 圆角规范：主磨砂卡片 18px、内部图块与药品插画盒 14px、症状筛选胶囊与状态徽章 9999px、上滑抽屉顶部圆角 24px、桌面端展台移动视口外框圆角 36px。（规范档位：`full`）

## 动效语言
- 底部 4 项导航栏激活指示条以 220ms cubic-bezier(0.22, 1, 0.36, 1) 平滑滑动。
- 上滑结账抽屉与新增服药提醒面板以 260ms 弹性滑入并伴随磨砂遮罩淡入。
- 勾选服药时段时，SVG 环形依从进度条以 360ms 平滑过渡 stroke-dashoffset 并伴随勾选缩放回弹。
- 30 分钟实时骑手 ETA 进度条与 SVG 地图骑手标呈现柔和钴蓝光晕脉冲（遵循 prefers-reduced-motion）。
- 症状筛选胶囊以 180ms 轻微 translateY(4px) 淡入切换药品网格卡片，无布局抖动。

## 品牌语气
温和沉静、具备临床专业信赖感、令人安心、清晰克制且易扫读，不带冰冷生硬的医院疏离感。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/pharmacy-rx-refill-delivery-mini-app · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
