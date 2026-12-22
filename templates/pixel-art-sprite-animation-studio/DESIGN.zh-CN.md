---
name: "像素画精灵动画工作室"
name_en: "Pixel Art Sprite Animation Studio"
colors:
  darkroom_slate: "#111217"
  chassis_charcoal: "#1A1C24"
  pixel_crisp_white: "#F2F4F8"
  studio_amber: "#F59E0B"
  onion_mint: "#34D399"
  grid_hairline: "#2A2E3B"
typography:
  studio_wordmark_modal_titles: { family: "Space Grotesk", weights: [500, 600, 700] }
  tool_tooltips_layer_labels_palette_titles: { family: "Inter", weights: [400, 500, 600] }
  pixel_cursor_x_y_canvas_dimensions_fps_hex_colors_css_keyframes_code: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "1440x900 触感四区像素画工作站：顶部 50px 工具栏、左侧 230px 绘图工具 + 16 色复古色板选择器、中央主导可缩放像素画布（配实时光标 `(X, Y)` 及对称/网格/洋葱皮悬浮条）、右侧 280px 实时动画预览窗（含 FPS + 缩放 + 背景切换）上下堆叠多图层堆栈面板，以及底部 135px 多帧动画时间轴条。移动端（390x844）顶部配置支持触控绘制的锐利像素画布（44vh）+ 紧凑配色/工具带 + 下方帧/预览/图层/导出标签页。"
radius: "利落的复古现代切角：色块与工具按钮 4px、帧缩略图 6px、预览舞台 8px。"
---

# 像素画精灵动画工作室 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **暗房板岩** `#111217` — 像素画布背后的主工作室背景
- **机身炭黑** `#1A1C24` — 工具栏、图层面板与动画时间轴外框
- **像素纯白** `#F2F4F8` — 主图标、标题与等宽像素坐标
- **工作室琥珀** `#F59E0B` — 当前激活绘图工具、选中帧边框与导出主按钮
- **洋葱薄荷** `#34D399` — 下一帧洋葱皮着色与播放激活状态
- **网格细线** `#2A2E3B` — 1px 面板边框与可开关画布像素网格线

## 字体排版
- **工作室字标与弹窗标题** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **工具提示、图层标签与色板标题** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **像素光标 X:Y 坐标、画布尺寸、FPS、十六进制色值与 CSS @keyframes 代码** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：1440x900 触感四区像素画工作站：顶部 50px 工具栏、左侧 230px 绘图工具 + 16 色复古色板选择器、中央主导可缩放像素画布（配实时光标 `(X, Y)` 及对称/网格/洋葱皮悬浮条）、右侧 280px 实时动画预览窗（含 FPS + 缩放 + 背景切换）上下堆叠多图层堆栈面板，以及底部 135px 多帧动画时间轴条。移动端（390x844）顶部配置支持触控绘制的锐利像素画布（44vh）+ 紧凑配色/工具带 + 下方帧/预览/图层/导出标签页。
- 圆角：利落的复古现代切角：色块与工具按钮 4px、帧缩略图 6px、预览舞台 8px。

## 动效语言
- 右侧实时预览窗中以锐利最近邻逐帧流畅播放精灵动画。
- 用户绘制像素时实现零延迟落笔、镜像对称同步落点与帧缩略图即时联动刷新。
- 复古色板色块与时间轴帧卡片具备细腻悬停高亮反馈。

## 视觉与图像风格
100% 手工编写调色板索引像素画精灵，通过最近邻 Canvas2D 实时渲染并支持洋葱皮叠加与精灵表导出。

## 品牌语气
触感丰沛的独立游戏匠心、锐利无瑕的像素精度、温润复古现代清晰度。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/pixel-art-sprite-animation-studio · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
