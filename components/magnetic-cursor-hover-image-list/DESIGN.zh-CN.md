---
name: "磁吸光标悬停画报列表"
name_en: "Magnetic Cursor Hover Image List"
rounded: "none"
colors:
  bone_paper: "#F4F1EB"
  gallery_mat: "#FAF8F4"
  stark_ink: "#141413"
  graphite_muted: "#6B6860"
  signal_vermilion: "#D94326"
  atelier_cobalt: "#1D4ED8"
  botanical_pine: "#134E4A"
  warm_ochre: "#C87D28"
typography:
  editorial_row_titles_poster_display_numerals: { family: "Cormorant Garamond", weights: [500, 600] }
  discipline_pills_controls_monograph_captions: { family: "Plus Jakarta Sans", weights: [400, 500, 600] }
  ordinal_indices_plate_numbers_code_drawer: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "全视口 Flex 居中零外框舞台（min-h-screen w-full px-4 py-8 md:px-12 md:py-12）。独立列表容器最大宽度 max-w-[980px] w-full；5 条索引行均拥有充裕纵向留白（py-5 md:py-7）并以锐利 1px #141413 细线分隔。桌面端悬浮预览卡尺寸为宽 288px × 高 368px（4:5 展馆海报 + 32px 底部图版注记条）。移动端（< 768px）在 max-w-[358px] 内清爽适配，零横向溢出并切换为行内展开海报卡。"
radius: "列表行 0px（刀锋般建筑感网格），悬浮预览卡外框 6px / 内部画窗 2px，学科标签 9999px（利落胶囊），角标控制胶囊 9999px。"
---

# 磁吸光标悬停画报列表 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **骨白画纸** `#F4F1EB` — 全视口零外框编辑工作室舞台背景底色
- **展馆衬卡** `#FAF8F4` — 悬浮预览卡片画框卡纸、代码抽屉表面与激活行微弱底色
- **极简墨黑** `#141413` — 1px 建筑感细分割线、衬线标题文字与激活态学科胶囊填充色
- **石墨次灰** `#6B6860` — 作品序号、非聚焦行降暗文字与等宽图版元数据
- **信号朱砂** `#D94326` — 激活行指示圆点、01 号海报建筑旭日圆盘与视觉焦点强调色
- **雅坊钴蓝** `#1D4ED8` — 02 号海报器皿雕塑浓郁底色与核心色彩锚点
- **植物松青** `#134E4A` — 04 号海报温室建筑立面底色与次级颜料色调
- **暖窑赭石** `#C87D28` — 02 与 05 号海报陶艺及织物几何高光点缀

## 字体排版
- **索引行衬线标题与海报展示数字** — Cormorant Garamond（OFL），字重 500/600。请自托管字体文件。
- **学科胶囊、控件与图录说明** — Plus Jakarta Sans（OFL），字重 400/500/600。请自托管字体文件。
- **作品序号、图版编号与代码抽屉** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与布局
- 间距系统：全视口 Flex 居中零外框舞台（min-h-screen w-full px-4 py-8 md:px-12 md:py-12）。独立列表容器最大宽度 max-w-[980px] w-full；5 条索引行均拥有充裕纵向留白（py-5 md:py-7）并以锐利 1px #141413 细线分隔。桌面端悬浮预览卡尺寸为宽 288px × 高 368px（4:5 展馆海报 + 32px 底部图版注记条）。移动端（< 768px）在 max-w-[358px] 内清爽适配，零横向溢出并切换为行内展开海报卡。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：五幅展馆级现代主义矢量艺术海报全部以纯内联 SVG 代码绘制（零外部 URL 或位图）：分层建筑几何、雕塑器皿剪影、编辑字体标本、植物温室穹顶与交织光感织带，每幅均配有内联 SVG 细腻纸纹与目录套准刻度。

## 形状与圆角
- 圆角规范：列表行 0px（刀锋般建筑感网格），悬浮预览卡外框 6px / 内部画窗 2px，学科标签 9999px（利落胶囊），角标控制胶囊 9999px。（规范档位：`none`）

## 动效语言
- 60fps requestAnimationFrame 弹簧物理循环驱动悬浮预览卡顺滑追随光标坐标，支持可调刚度（默认 0.14）并严格钳制在视口安全边界内。
- 实时水平速度驱动卡片动态旋转倾角（clamp(-12deg, vx * 0.11, 12deg)），进出视域时伴随轻微缩放浮现（0.96 -> 1.0）。
- 切换激活行时，遮罩画窗内垂直堆叠的 5 张海报胶片卷以 420ms cubic-bezier(0.22, 1, 0.36, 1) 丝滑上下滚动，亦可在控制面板切换为带微缩定格（1.06 -> 1.0）的光学叠化。
- 悬停行衬线标题向右平移 16px 并以斜体微强调，其余非悬停行在 240ms 内柔暗至 38% 不透明度，右侧箭头斜向右上微移 4px。
- 静息自动预览态在首屏即于第 02 行稳定悬浮呈现，附带轻柔正弦上下呼吸浮动（±4px，周期 3.8s）与可选缓慢轮播，指针移入列表瞬间无缝移交实时光标物理控制；完整遵循 prefers-reduced-motion。

## 品牌语气
建筑专著画册——克制、锐利如刀的 1px 细线、温润展纸触感与果敢的现代主义颜料点缀。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/magnetic-cursor-hover-image-list · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
