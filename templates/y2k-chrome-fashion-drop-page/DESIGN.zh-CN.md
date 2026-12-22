---
name: "Y2K 金属质感时装发售页"
name_en: "Y2K Chrome Fashion Drop Page"
colors:
  void: "#07060D"
  ultraviolet: "#160B36"
  electric_cyan: "#27F2FF"
  hot_pink: "#FF2FB3"
  lilac: "#B79CFF"
  acid_yellow: "#E8FF3A"
  chrome_light: "#F2F5FC"
  steel: "#A9B0C6"
typography:
  display_section_headlines_product_names_marquee_and_the_outlines_of_the_3d_wordmark_uppercase_with_0_02em_tracking_h2_is_clamp_34px_5vw_72px_at_1_02_line_height: { family: "Unbounded", weights: [700, 900] }
  text_body_at_17px_1_55_buttons_at_15px_weight_600_form_inputs: { family: "Hanken Grotesk", weights: [400, 500, 600] }
  mono_countdown_digits_stickers_prices_size_chips_spec_labels_ticket_labels_are_uppercase_at_12px_with_0_08em_tracking: { family: "Martian Mono", weights: [500, 700] }
spacing: "8px 基础单位。区块纵向内边距桌面端 120px、移动端 72px。内容最大宽度 1320px，水平留白桌面端 40px、移动端 16px。卡片间距 24px。"
radius: "通篇采用胶囊与柔和视窗形态：按钮、尺码芯片与倒计时面板 999px，单品卡片 28px，胶囊视窗 20px，输入框 16px。贴纸保留各自模切异形轮廓。"
---

# Y2K 金属质感时装发售页 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **虚空黑 Void** `#07060D` — 页面底色、首屏、轮播、画册、页脚；全息表面上的文字色
- **紫外暗调 Ultraviolet** `#160B36` — 单品详情与发售规则区块底色，使页面随滚动呈现色温切换
- **电光青 Electric Cyan** `#27F2FF` — 首屏扫光、线框地球、焦点环、有货圆点、青色贴纸
- **霓虹粉 Hot Pink** `#FF2FB3` — 首屏扫光、库存告急态、粉色贴纸、画册色块
- **丁香紫 Lilac** `#B79CFF` — 全息渐变中段、地面透视网格、次级边框
- **酸黄 Acid Yellow** `#E8FF3A` — 全息渐变尾段与最抢眼的贴纸，仅小面积点缀
- **镀铬白 Chrome Light** `#F2F5FC` — 深色背景上的主文字、贴纸外描边
- **钢灰 Steel** `#A9B0C6` — 深色背景上的次要文字与标签

## 字体排版
- **展示字体：区块大标题、单品名、跑马灯及 3D 艺术字轮廓。全大写，字距 -0.02em。H2 为 clamp(34px, 5vw, 72px)、行高 1.02** — Unbounded（OFL），字重 700/900。请自托管字体文件。
- **正文字体：正文 17px/1.55、按钮 15px 字重 600、表单输入框** — Hanken Grotesk（OFL），字重 400/500/600。请自托管字体文件。
- **等宽字体：倒计时数字、贴纸、价格、尺码芯片、规格标签、凭证票根。标签为 12px 大写、字距 0.08em** — Martian Mono（OFL），字重 500/700。请自托管字体文件。

## 间距与圆角
- 间距：8px 基础单位。区块纵向内边距桌面端 120px、移动端 72px。内容最大宽度 1320px，水平留白桌面端 40px、移动端 16px。卡片间距 24px。
- 圆角：通篇采用胶囊与柔和视窗形态：按钮、尺码芯片与倒计时面板 999px，单品卡片 28px，胶囊视窗 20px，输入框 16px。贴纸保留各自模切异形轮廓。

## 动效语言
- 3D 艺术字通过着色器持续流动涟漪，并随鼠标做阻尼倾斜（rotation y 最大 0.22 rad，x 最大 0.14 rad，THREE.MathUtils.damp 阻尼系数 lambda 4）；触屏设备上改为按 sin(t*0.4) 缓慢摇曳。
- 首屏扫光：三层径向渐变以 CSS 在 18s 内交替漂移最多 6%。
- 倒计时数字：每位变动数字借由 Motion AnimatePresence 在 200ms 内自 y: -12px 滑入。
- 跑马灯：CSS translateX(0 to -50%) 28s 匀速循环，悬停暂停。
- 单品卡片：最高 6deg 透视倾角，以及跟随指针移动的全息光泽，过渡 120ms。
- 贴纸：悬停时弹簧弹出（scale 1.14、stiffness 520、damping 14）并浮现折角细节。
- 区块显现：内容通过 Motion whileInView（仅一次）在 500ms 内上浮 24px 淡入，子项交错 60ms。
- 像素星以 steps(3) 每 2.4s 闪烁一次。线框地球经线在 14s 内交错执行 scaleX 1 至 -1 动画，视觉上形成自转。
- prefers-reduced-motion 下：3D 艺术字采用 frameloop='demand' 仅渲染一次且无涟漪或倾斜；跑马灯静止；光晕漂移、星芒闪烁、地球旋转、礼花爆发与淡入上浮全部关闭；倒计时数字瞬切；卡片光泽静置于 25% 不透明度。

## 视觉与图像风格
全站保持统一棚拍质感：服装与模特置于近黑无缝幕布前，以青色与品红轮廓光照亮，高光、高对比度，使照片边缘自然融入页面底色。共六张生成实拍图（四张单品图与两张画册图）。其余视觉均以代码绘制：3D 艺术字、渐变、贴纸、线框地球、像素星、透视网格、锁定状态的第五张卡片。

## 品牌语气
张扬、高光且略带桀骜，句式简短、数字确凿。听起来像一支对自己限量件数了然于胸的小团队，而非传统零售商。禁用感叹号，禁用「提升格调」「甄选」等套话。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/y2k-chrome-fashion-drop-page · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
