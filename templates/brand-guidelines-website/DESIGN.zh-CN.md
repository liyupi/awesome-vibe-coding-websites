---
name: "品牌规范网站"
name_en: "Brand Guidelines Website"
colors:
  ink: "#0D1B3D"
  signal: "#FFE14D"
  harbor: "#1F4E8C"
  white: "#FFFFFF"
  mist: "#F4F6FA"
  cloud: "#DDE3EE"
  steel: "#5B6478"
typography:
  display_wordmark_page_titles_specimens: { family: "Unbounded Variable", weights: [500, 700] }
  body_ui: { family: "Outfit Variable", weights: [400, 500, 600] }
  mono_values_sizes_code: { family: "Space Mono", weights: [400] }
spacing: "侧边栏宽 264px；内容区 max-w-[960px] 配 px-10；区块上下 py-16 并以 1px 细线分隔；卡片 14px 圆角配 1px 边框；8px 节奏基准。"
radius: "卡片 14px；按钮 8px；色块 10px；品牌标志方块为 6px 圆角。"
---

# 品牌规范网站 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **深海蓝 ink** `#0D1B3D` — 浅色模式下的主文字与侧边栏、深色模式下的页面底色及品牌主色
- **信号黄 signal** `#FFE14D` — 高亮强调、焦点环、激活导航项与标志色；始终搭配深海蓝文字
- **港湾蓝 harbor** `#1F4E8C` — 浅色模式下的链接与次要元素中蓝色
- **纯白 white** `#FFFFFF` — 浅色模式下的页面底色与卡片背景
- **浅雾灰 mist** `#F4F6FA` — 轻底面板与代码块背景
- **云纹灰 cloud** `#DDE3EE` — 边框与分隔线
- **钢蓝灰 steel** `#5B6478` — 浅色模式下的次要文字

## 字体排版
- **展示 / 字标、页面标题与字样标本** — Unbounded Variable（OFL），字重 500/700。请自托管字体文件。
- **正文 / 界面文字** — Outfit Variable（OFL），字重 400/500/600。请自托管字体文件。
- **等宽 / 色值、字号与代码** — Space Mono（OFL），字重 400。请自托管字体文件。

## 间距与圆角
- 间距：侧边栏宽 264px；内容区 max-w-[960px] 配 px-10；区块上下 py-16 并以 1px 细线分隔；卡片 14px 圆角配 1px 边框；8px 节奏基准。
- 圆角：卡片 14px；按钮 8px；色块 10px；品牌标志方块为 6px 圆角。

## 动效语言
- 搜索结果与复制反馈在 150ms 内淡入；复制色值后显示「已复制」标签持续 1.5 秒。
- 动效演示：点击「播放」后方块按所选缓动与时长沿 240px 轨道移动，曲线圆点同步沿路径滑行。
- 错峰演示：六块方砖以 40ms 错峰上移 16px 并淡入。
- 主题切换时色彩 200ms 交叉淡变；锚点高亮子区块获信号黄轮廓并在 1.2 秒内淡出。
- prefers-reduced-motion：演示播放时直接跳至终态，主题与高亮即时切换，页面本身无动画。

## 视觉与图像风格
无照片。标志、图标、插画示例、双色调场景、组件预览与模板微缩图全部以 SVG、CSS 与 HTML 代码绘制。深海蓝、信号黄、中蓝与中性灰白排布在严整网格之上。

## 品牌语气
精准务实，宛如写得极好的技术文档：简明条文、具体正反例，杜绝玄乎的品牌空话。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/brand-guidelines-website · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
