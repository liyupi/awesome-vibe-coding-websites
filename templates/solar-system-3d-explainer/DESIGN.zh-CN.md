---
name: "太阳系 3D 科普演示"
name_en: "Solar System 3D Explainer"
colors:
  void: "#05070D"
  panel: "rgba(11,15,26,0.78)"
  hairline: "rgba(200,210,230,0.16)"
  ink: "#E8ECF4"
  muted: "#8E99AD"
  solar: "#FFB454"
typography:
  display_hero_headline_body_names_section_headings: { family: "Instrument Serif", weights: [400] }
  text_paragraphs_captions_buttons: { family: "IBM Plex Sans", weights: [400, 500] }
  data_readouts_and_instrument_labels_uppercase_11px_with_0_08em_tracking_for_labels_tabular_numbers_for_values: { family: "IBM Plex Mono", weights: [400, 500] }
spacing: "4px 基准。页面边距桌面端 32px、移动端 16px。面板内边距 20 至 24px。界面保持克制纤薄并贴靠边缘，把屏幕中央完全留给 3D 场景。"
radius: "面板与卡片 8px，按钮 6px，比例切换开关与天体圆点全圆。UI 不使用投影，仅以极细线勾边。"
---

# 太阳系 3D 科普演示 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **深空黑 Void** `#05070D` — 页面与画布背景，带蓝调的深黑
- **仪器灰 Panel** `rgba(11,15,26,0.78)` — 仪器栏、侧边面板与导览解说卡，始终配 backdrop-filter blur(14px)
- **极细线 Hairline** `rgba(200,210,230,0.16)` — 所有 1px 边框、分隔线与滑块轨道
- **星白 Ink** `#E8ECF4` — 标题与主要文字
- **星尘灰 Muted** `#8E99AD` — 标签、次要文字与静息轨道线
- **日耀琥珀 Solar** `#FFB454` — 唯一强调色：主按钮、激活态、滑块旋钮、选中轨道与当前导览刻度。界面其他元素一律不上彩。

## 字体排版
- **展示字体（首屏主标题、天体名称、章节标题）** — Instrument Serif（OFL），字重 400。请自托管字体文件。
- **正文字体（段落、解说、按钮）** — IBM Plex Sans（OFL），字重 400/500。请自托管字体文件。
- **数据读数与仪器标签，标签 11px 大写字距 0.08em，数值强制等宽数字** — IBM Plex Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：4px 基准。页面边距桌面端 32px、移动端 16px。面板内边距 20 至 24px。界面保持克制纤薄并贴靠边缘，把屏幕中央完全留给 3D 场景。
- 圆角：面板与卡片 8px，按钮 6px，比例切换开关与天体圆点全圆。UI 不使用投影，仅以极细线勾边。

## 动效语言
- 开场镜头：在 2.4s 内（power2.out）相机围绕太阳从距离 40 拉远至 82，UI 在最后 0.8s 内缓缓淡入。
- 比例切换：单一参数 s 在 2.4s 内（power3.inOut）由 0 过渡至 1。所有轨道距离与星球半径均在对数空间插值，即 exp(lerp(ln readable, ln true, s))，确保缩放视觉匀速顺滑，而非在末尾突然坍缩。
- 聚焦飞行：耗时 1.6s（power3.inOut）。目标位置线性插值，相机距离在对数空间插值，即便在真实比例下飞抵也依然丝滑。
- 面板动效：侧边面板在 0.32s（power2.out）内由 x 24px 滑至 0 并淡入；移动端底部抽屉 0.36s 上滑；导览解说卡在 0.35s 内由 y 16px 淡入归位。
- 视口偏移：聚焦天体绝不被面板遮挡，通过 view-offset 比例在 0.9s 内平滑补间移位（详见「3D 场景」）。
- 控件微交互：滑块旋钮悬停放大 1.15 倍，开关圆钮 0.2s 滑动切换，按钮边框与颜色 0.15s 过渡。
- prefers-reduced-motion：时间默认暂停，太阳表面停止扰动且行星停止自转，相机飞行改为瞬切，比例切换通过 0.2s 淡黑至 Void 再淡回完成，导览吸附至最近站点并采用同等淡切，跳过开场拉远镜头。

## 视觉与图像风格
无位图照片或外部贴图。所有星球表面均在加载时由着色器程序化生成，其余所有图形均由 WebGL、SVG 或 CSS 绘制。地表外观仅为示意效果，并在页脚如实声明。

## 品牌语气
冷静、准确且略带冷幽默，像一位优秀的科学老师。短句为主，优先采用真实数值，不用感叹号，杜绝「浩瀚无垠」「震撼人心」「宇宙漫游」等浮夸太空套话。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/solar-system-3d-explainer · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
