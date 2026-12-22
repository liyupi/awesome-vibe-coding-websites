---
name: "OKLCH 感知色彩渐变生成器"
name_en: "OKLCH Perceptual Color Ramp Studio"
colors:
  optical_neutral_matte: "#F7F7F8"
  pure_studio_white: "#FFFFFF"
  neutral_graphite_ink: "#141416"
  muted_proofing_border: "#E4E4E7"
  dark_preview_surface: "#111215"
  gamut_warn_indicator: "#D97706"
typography:
  neutral_swiss_headings_labels_live_ui_preview_copy: { family: "Inter", weights: [400, 500, 600, 700] }
  oklch_0_62_0_19_162_0f9d75_wcag_7_4_1_aaa_theme_css: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "利落的 12 列瑞士光学工作台，在 1440x900 桌面端完整呈现 11 级色阶 + 二维色域画布 + 实时 UI 预览；在 390x844 移动端转为清晰的纵向流式布局。"
radius: "精密 8px 卡片与利落 6px 色块瓷砖。"
---

# OKLCH 感知色彩渐变生成器 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **光学中性哑灰** `#F7F7F8` — 零色偏的中性瑞士校色画布
- **纯净工坊白** `#FFFFFF` — 控制托盘、色域卡片与导出面板
- **中性石墨墨** `#141416` — 锐利排版文字与 1px 光学坐标轴
- **柔化校色边框** `#E4E4E7` — 低存在感中性细线边框
- **暗色预览表面** `#111215` — 内嵌暗黑模式 UI 组件测试卡片
- **越界警示琥珀** `#D97706` — 当未裁切色阶超出 sRGB 进入 Display-P3 时的细腻徽标

## 字体排版
- **中性瑞士标题、标签与实时 UI 预览文案** — Inter（OFL），字重 400/500/600/700。请自托管字体文件。
- **oklch(0.62 0.19 162)、#0F9D75、WCAG 7.4:1 AAA、@theme CSS** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：利落的 12 列瑞士光学工作台，在 1440x900 桌面端完整呈现 11 级色阶 + 二维色域画布 + 实时 UI 预览；在 390x844 移动端转为清晰的纵向流式布局。
- 圆角：精密 8px 卡片与利落 6px 色块瓷砖。

## 动效语言
- 拖动色相（`0°–360°`）、峰值彩度或色相偏移滑块时，HTML5 Canvas sRGB/P3 色域边界以 60fps 即时重绘
- 点击任意色块（`50–950`）即可复制 `oklch(...)` 或 `#hex` 并弹出细腻的触感确认徽标

## 视觉与图像风格
纯粹数学驱动的 HTML5 Canvas 二维 OKLCH 色域图、11 级色阶卡片及实时亮/暗色 UI 组件预览。

## 品牌语气
中性瑞士光学实验室——纯净无偏色的白/灰校色画框，让用户调试的品牌色阶拥有 100% 的视觉主导权与清晰度。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/oklch-perceptual-color-ramp-studio · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
