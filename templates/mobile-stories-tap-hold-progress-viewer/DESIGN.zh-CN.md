---
name: "移动端故事点击按住进度查看器"
name_en: "Mobile Stories Tap Hold Progress Viewer"
rounded: "full"
colors:
  studio_obsidian: "#090A0D"
  vessel_glass: "#14161D"
  pure_specular: "#FFFFFF"
  twilight_indigo: "#4338CA"
  solar_amber: "#F97316"
  caustic_teal: "#0D9488"
  electric_sky: "#38BDF8"
  velvet_crimson: "#E11D48"
  muted_frost: "#A1A7B8"
typography:
  editorial_slide_headlines_channel_name: { family: "Plus Jakarta Sans", weights: [500, 600, 700] }
  slide_captions_reaction_bar_controls_popover: { family: "Inter", weights: [400, 500, 600] }
  chapter_indices_optical_tags_tsx_code_drawer: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "全视口居中深色摄影棚舞台（min-h-screen w-full bg-[#090A0D] flex items-center justify-center p-4 overflow-x-hidden），零外部页眉、导航栏或页脚。独立 9:16 竖屏故事卡片宽 w-full max-w-[366px] sm:max-w-[386px]、高 h-[min(680px,calc(100vh-48px))]，在 1440x900 桌面端与 390x844 移动端均实现 0px 横向溢出与均衡上下留白。"
radius: "竖屏故事卡片外框 28px（配 1px rgba(255,255,255,0.14) 玻璃描边），分段进度槽 9999px，发布者头像光球 9999px，磨砂细节芯片与底部互动栏 9999px，右下角 Controls 与 Code 胶囊 9999px，Code 弹窗 18px。"
---

# 移动端故事点击按住进度查看器 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **摄影棚黑曜石** `#090A0D` — 纯色全屏零装饰深色摄影棚画布底色
- **深邃玻璃容器** `#14161D` — 故事卡片阴影托底、深色磨砂控制胶囊与浮层表面
- **纯净镜面高光** `#FFFFFF` — 活跃分段进度条填充、锐利编辑标题与镜面玻璃描边
- **暮光靛蓝** `#4338CA` — 第 1 页极光渐变主核与氛围光晕
- **日晷琥珀** `#F97316` — 第 1 页与第 4 页暖色发光渐变强调色及火焰反应粒子
- **焦散青碧** `#0D9488` — 第 2 页折射棱镜网格渐变与青色焦散微光
- **苍穹电光蓝** `#38BDF8` — 第 2 页镜面高光与掌声/星芒反应粒子点缀
- **丝绒绯红** `#E11D48` — 第 3 页夜幕轨道辉光与红心反应粒子色调
- **雾霜次要** `#A1A7B8` — 相对经过时间、次级元信息与未激活控制项标签

## 字体排版
- **编辑感故事大标题与频道名** — Plus Jakarta Sans（OFL），字重 500/600/700。请自托管字体文件。
- **画面说明文字、底部互动栏与控制浮层** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **章节编号、光学参数标签与 TSX 代码抽屉** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与布局
- 间距系统：全视口居中深色摄影棚舞台（min-h-screen w-full bg-[#090A0D] flex items-center justify-center p-4 overflow-x-hidden），零外部页眉、导航栏或页脚。独立 9:16 竖屏故事卡片宽 w-full max-w-[366px] sm:max-w-[386px]、高 h-[min(680px,calc(100vh-48px))]，在 1440x900 桌面端与 390x844 移动端均实现 0px 横向溢出与均衡上下留白。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码绘制的多阶网格渐变、精密几何 SVG 视觉艺术构图、光学玻璃高光边缘、细腻 SVG 颗粒噪点与 Lucide 矢量图标，零外部图片、视频或 CDN 请求。

## 形状与圆角
- 圆角规范：竖屏故事卡片外框 28px（配 1px rgba(255,255,255,0.14) 玻璃描边），分段进度槽 9999px，发布者头像光球 9999px，磨砂细节芯片与底部互动栏 9999px，右下角 Controls 与 Code 胶囊 9999px，Code 弹窗 18px。（规范档位：`full`）

## 动效语言
- 60fps requestAnimationFrame 增量循环在设定时长内（默认 5.0s）将顶部活跃进度段从 0% 平滑填满至 100%，并自动顺滑切换全部 4 个章节。
- 长按手势（> 170ms）：在精确亚像素处定格进度条，以 220ms 将上下 HUD 叠层淡出至 opacity 0，同时柔和推进底层画幅（scale 1.0 -> 1.022）直至松手恢复。
- 左侧 30% 与右侧 70% 点击区触发瞬时上一页/下一页章节切换，伴随 240ms 方向性交叉淡变、柔和缩放落定与短暂边缘高光。
- 每页纯代码几何 SVG 视觉母题在播放时持续缓慢呼吸/轨道漂移，长按暂停时同步定格。
- 点击任意底部反应按钮释放 5 枚沿随机正弦曲线浮升的粒子图形，伴随弹性缩放与 1050ms 渐隐；全部动画遵循 prefers-reduced-motion。

## 品牌语气
深邃黑曜石之上的通透编辑玻璃感——高饱和多阶渐变视觉艺术悬浮在轻薄深色玻璃容器之内。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/mobile-stories-tap-hold-progress-viewer · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
