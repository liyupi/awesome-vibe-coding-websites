---
name: "WebGL 视频转场 Shader Lab"
name_en: "WebGL Video Transitions Shader Lab"
colors:
  optical_obsidian: "#0C0D12"
  console_graphite: "#151821"
  anamorphic_cyan: "#06B6D4"
  film_burn_amber: "#F59E0B"
  lab_alabaster: "#F1F5F9"
  grid_steel: "#262B38"
typography:
  technical_display_studio_title_and_transition_labels: { family: "Space Grotesk", weights: [500, 600, 700] }
  catalog_tabs_clip_pickers_and_uniform_descriptions: { family: "Inter", weights: [400, 500, 600] }
  glsl_code_viewer_bezier_coords_0_76_0_00_0_24_1_00_progress_fps: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "精密 3 栏 1440x900 着色器工作台布局：顶部 48px 模式/Clip-A/Clip-B/导出栏、左侧 272px 分类 16 转场目录、中央主导型 16:9 WebGL2 视口（含手动 `0% → 100%` 划像滑块与 A/B 分屏对比徽章）、右侧 304px 可拖拽贝塞尔曲线与着色器 Uniform 检查器，以及底部 100px 转场 / 6 镜头样片串烧时间轴。390x844 移动端将实时 WebGL 舞台置顶于「转场 / 缓动 / 代码」标签页上方。"
radius: "工程锐利感：转场磁贴与滑块 4px，视口外框与代码弹窗 8px。"
---

# WebGL 视频转场 Shader Lab — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **光学黑曜** `#0C0D12` — 主暗房画布背景
- **控制台石墨** `#151821` — 16 种转场目录、贝塞尔检查器与时间轴轨道
- **变形宽银幕青** `#06B6D4` — 当前选中转场胶囊、贝塞尔曲线描边与进度播放头
- **胶片灼烧琥珀** `#F59E0B` — 控制柄、音效峰值提示与导出 WebM/GLSL 行动按钮
- **实验室雪花石膏** `#F1F5F9` — 主高可读性排版文字
- **网格钢灰** `#262B38` — 1px 技术边框与坐标系网格线

## 字体排版
- **技术展示风实验室名称与转场标签** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **目录选项卡、画面源选择器与 uniform 参数说明** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **GLSL 代码查看器、贝塞尔坐标（0.76, 0.00, 0.24, 1.00）、进度值与 FPS 读数** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：精密 3 栏 1440x900 着色器工作台布局：顶部 48px 模式/Clip-A/Clip-B/导出栏、左侧 272px 分类 16 转场目录、中央主导型 16:9 WebGL2 视口（含手动 `0% → 100%` 划像滑块与 A/B 分屏对比徽章）、右侧 304px 可拖拽贝塞尔曲线与着色器 Uniform 检查器，以及底部 100px 转场 / 6 镜头样片串烧时间轴。390x844 移动端将实时 WebGL 舞台置顶于「转场 / 缓动 / 代码」标签页上方。
- 圆角：工程锐利感：转场磁贴与滑块 4px，视口外框与代码弹窗 8px。

## 动效语言
- 60fps GPU 加速光学扭曲、色散棱镜分离、胶片灼烧与流体涟漪，在两路实时动画画面之间流畅切换。
- 拖拽贝塞尔曲线控制柄即时反馈，在每次转场播放中实时重塑速度体感。
- 同步触发 Web Audio 呼啸/灼烧扫频音效，精准在 t=0.50 达到峰值。

## 视觉与图像风格
100% 实时 WebGL2 片元着色器渲染，在 6 个程序化动画 Canvas2D 影院场景之间进行混合转场。

## 品牌语气
精密外科手术般的动态工程实验室——经过校准的贝塞尔样条曲线、锐利真实的光学伪影、零延迟的触控响应。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/webgl-video-transitions-shader-lab · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
