---
name: "网络安全 SaaS 落地页"
name_en: "Cybersecurity SaaS Landing Page"
colors:
  deep_field: "#071114"
  panel_ink: "#0D1C20"
  raised_line: "#173036"
  grid_line: "#28434A"
  mist: "#E8F1EE"
  slate_text: "#93AAA9"
  signal_mint: "#78E0CF"
  alert_coral: "#FF927A"
  button_ink: "#09201F"
typography:
  display_headlines_section_titles_and_large_sample_metrics: { family: "Space Grotesk Variable, self-hosted with @fontsource-variable/space-grotesk", weights: [500, 600, 700] }
  body_copy_navigation_buttons_tabs_and_form_controls: { family: "Inter Variable, self-hosted with @fontsource-variable/inter", weights: [400, 500, 600, 700] }
  eyebrows_map_coordinates_event_metadata_badges_and_small_system_labels: { family: "IBM Plex Mono, self-hosted with @fontsource/ibm-plex-mono", weights: [400, 500] }
spacing: "采用 8px 基准网格。内容区最大宽度 1280px，左右留白桌面端 40px、移动端 20px。主要区块上下内边距桌面端 112px、移动端 76px。顶栏高度 72px。首屏文案与视觉双栏间距 56px；面板内边距桌面端 24–32px、移动端 18–22px。正文行宽保持在 48 至 66 字符之间。"
radius: "小标签与徽章 4px，输入框与按钮 8px，主面板 12px。除极小状态圆点外避免使用胶囊形容器。统一使用 1px 网格线灰边框，仅在首屏地图与演示表单上使用克制的 0 20px 60px rgb(0 0 0 / 0.24) 阴影。"
---

# 网络安全 SaaS 落地页 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **深渊青黑** `#071114` — 页面主背景、顶栏与页脚
- **面板深青** `#0D1C20` — 地图容器、产品视图、表单及抬升区块表面
- **抬升线条** `#173036` — 选中行、输入框底色与克制的色块层
- **网格线灰** `#28434A` — 边框、经纬坐标线、分割线与未激活轨道
- **薄雾白** `#E8F1EE` — 主标题、深底正文与关键数值
- **岩灰字** `#93AAA9` — 次要说明、元信息、标签与未激活控件
- **信号薄荷** `#78E0CF` — 主按钮、激活标签、已处置事件、焦点环与核心数据
- **告警珊瑚** `#FF927A` — 仅用于排查中事件、单个告警节点、校验错误与克制强调
- **按钮深墨** `#09201F` — 信号薄荷按钮上的文字与图标

## 字体排版
- **展示标题、区块标题与大号示例指标** — Space Grotesk Variable, self-hosted with @fontsource-variable/space-grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **正文、导航、按钮、标签与表单控件** — Inter Variable, self-hosted with @fontsource-variable/inter（OFL），字重 400/500/600/700。请自托管字体文件。
- **眉标、地图坐标、事件元数据、徽章与小号系统标签** — IBM Plex Mono, self-hosted with @fontsource/ibm-plex-mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：采用 8px 基准网格。内容区最大宽度 1280px，左右留白桌面端 40px、移动端 20px。主要区块上下内边距桌面端 112px、移动端 76px。顶栏高度 72px。首屏文案与视觉双栏间距 56px；面板内边距桌面端 24–32px、移动端 18–22px。正文行宽保持在 48 至 66 字符之间。
- 圆角：小标签与徽章 4px，输入框与按钮 8px，主面板 12px。除极小状态圆点外避免使用胶囊形容器。统一使用 1px 网格线灰边框，仅在首屏地图与演示表单上使用克制的 0 20px 60px rgb(0 0 0 / 0.24) 阴影。

## 动效语言
- 使用 Motion whileInView 触发一次主要区块入场：opacity 由 0 至 1、translateY(22px) 至 0，时长 480ms，直接子项之间错开 60ms；若浏览器不支持 JS 交叉观察，内容必须保持可见。
- 首屏地图路径虚线偏移周期为 4.5 秒，节点波纹环在 2.4 秒内从缩放 0.75 扩至 1.35 并渐隐。同一时刻仅允许一条路径与一个节点呈现告警珊瑚强调色。
- 每 2800ms 自动推进一条模拟高亮事件，且不增删列表行。点击「暂停动态流」即冻结路径流动、节点脉冲与定时轮换，并将按钮文案切换为「恢复动态流」；恢复后从当前事件继续。
- 产品模块视图在稳定最小高度的容器内使用 AnimatePresence 切换，采用 180ms 透明度与 translateX(10px) 过渡。激活标签指示色在 160ms 内过渡，容器高度不得剧烈跳动。
- 按钮悬停上移 1px、按下回位，时长 140ms。手风琴答案使用 180ms 透明度与高度过渡，移动端菜单采用 160ms 淡入并下移 8px 展开。
- 预约请求预览以 220ms 透明度与 12px 上浮替换原表单，并将焦点移至预览标题。点击「复制请求内容」后按钮文案变为「已复制请求」，持续 1600ms。
- 在 prefers-reduced-motion 模式下，移除区块入场、路径流动、节点脉冲、事件自动轮换、平滑滚动与位移变换，直接呈现完整静态事件流与最终组件状态。

## 视觉与图像风格
不使用任何照片、生成位图、外部地图服务、图库插画或占位图。首屏视觉锚点是一幅大尺寸原创 SVG 作战态势地图：手绘简化的洲际轮廓、细腻点阵、经纬标尺线、六个固定地理节点、弧形连线、准星刻度以及紧凑事件列表条。用 HTML/CSS/SVG 原创绘制四个截然不同的产品模块界面。仅使用抽象的角标、节点、路径、波形与台账意象；严禁出现盾牌、连帽黑客、骷髅、发光挂锁套话、商业商标或认证印章。

## 品牌语气
冷静、精准、务实、笃定。使用具体的产品语言与实用细节，摒弃恐吓营销、电影式黑客套话、空泛最高级吹嘘或缺乏依据的安全承诺。明确将动态活动视为界面示意内容，而非真实防护或实时遥测证据。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/cybersecurity-saas-landing-page · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
