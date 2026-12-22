---
name: "复古桌面系统作品集"
name_en: "Retro Desktop OS Portfolio"
colors:
  desktop: "#4F7E7A"
  desktop_dot: "#46716D"
  chrome: "#CBC5B7"
  highlight: "#FFFCF3"
  shade: "#6E695F"
  edge: "#24211C"
  cream: "#F3ECDD"
  cream_dim: "#E4DBC8"
  ink: "#1F1D1A"
  slate: "#24323A"
  stage: "#1A2228"
  idle: "#8F8A80"
  tangerine: "#FF6A2B"
  tangerine_deep: "#C94A16"
  plum_tint: "#6E5F78"
  olive_tint: "#6F7656"
typography:
  display_window_titles_about_headline_goodbye_screen_start_menu_banner: { family: "Pixelify Sans", weights: [400, 500, 700] }
  tiny_ui_labels_icon_labels_clock_tray_boot_progress_caption: { family: "Silkscreen", weights: [400] }
  body_text_tables_fields_boot_log_buttons: { family: "IBM Plex Mono", weights: [400, 500, 600] }
spacing: "4px 基础网格。窗口内容区内边距 16px，标题栏高 26px，任务栏桌面端高 40px、移动端高 52px，图标单元格 96×88px。正文 14px、行高 1.55。表格行高 28px。按钮高 28px、水平内边距 12px。"
radius: "全站 0px。所有边角均为直角。层次感仅来自 2px 斜面边框与 4px 硬偏移窗口阴影，绝不使用模糊阴影或圆角。"
---

# 复古桌面系统作品集 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **桌面青灰** `#4F7E7A` — 壁纸底色（默认色调）
- **桌面点阵** `#46716D` — 壁纸纹理的 2px 像素点
- **暖灰边框** `#CBC5B7` — 窗口外框、任务栏、按钮、开始菜单（暖灰）
- **高光边缘** `#FFFCF3` — 顶部与左侧斜面亮边
- **内侧阴影** `#6E695F` — 斜面内层暗影
- **外框深边** `#24211C` — 斜面外层深边、像素图标描边
- **奶油白** `#F3ECDD` — 窗口内页、文本框背景
- **浅暖米** `#E4DBC8` — 列表行悬停、表头、状态栏
- **墨炭** `#1F1D1A` — 正文文字
- **石板深灰** `#24323A` — 激活态标题栏、开始菜单竖幅、开机与关机画面背景（搭配 #141816）
- **预览舞台** `#1A2228` — 所有循环预览画布的背景
- **闲置灰** `#8F8A80` — 非激活态标题栏
- **橘红** `#FF6A2B` — 唯一的炽热强调色：选中态、主按钮、关闭按钮悬停、REC 红点、进度格、预览高亮
- **深橘红** `#C94A16` — 强调色按钮按下态
- **梅子灰紫** `#6E5F78` — 备选壁纸色调 2
- **橄榄灰绿** `#6F7656` — 备选壁纸色调 3

## 字体排版
- **展示标题：窗口标题、关于页主标题、关机画面、开始菜单竖幅** — Pixelify Sans（OFL），字重 400/500/700。请自托管字体文件。
- **微型界面标签：桌面图标名称、时钟、托盘、开机进度提示** — Silkscreen（OFL），字重 400。请自托管字体文件。
- **正文、表格、输入框、开机日志、按钮** — IBM Plex Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：4px 基础网格。窗口内容区内边距 16px，标题栏高 26px，任务栏桌面端高 40px、移动端高 52px，图标单元格 96×88px。正文 14px、行高 1.55。表格行高 28px。按钮高 28px、水平内边距 12px。
- 圆角：全站 0px。所有边角均为直角。层次感仅来自 2px 斜面边框与 4px 硬偏移窗口阴影，绝不使用模糊阴影或圆角。

## 动效语言
- 开机过程：日志逐字打印，每字符 10ms，行间停顿 80ms（总计约 2s）；随后 24 格橘红进度条每 20ms 填满一格，开机画面在 250ms 内淡出。点击任意处或按任意键可立即跳过进入桌面。每次会话仅播放一次（sessionStorage 键名 'shell-booted'），在减弱动态效果下永不播放。
- 窗口打开：Motion 在 180ms 内以缓动 [0.2,0.8,0.2,1] 从 opacity 0, scale 0.92 过渡至 opacity 1, scale 1。关闭：借助 AnimatePresence 在 120ms 内过渡至 opacity 0, scale 0.96。最小化：160ms 内过渡至 opacity 0, scale 0.6, y +60，还原时反向播放。
- 开始菜单：从任务栏上方弹出，140ms 内使用 CSS steps(4) 执行 opacity 0→1 与 y 8→0，营造复古步进手感。关闭瞬间完成。
- 时钟冒号每秒以 steps(1) 闪烁一次。托盘 REC 圆点每 1.2s 在 opacity 1 与 0.25 之间脉冲闪烁。
- 图标选中：标签背景瞬间切换为橘红色，无缓动。按钮按下时 .bevel-out 切换为 .bevel-in，文字向右下偏移 1px。
- 清空废纸篓：列表行间隔 40ms 依次折叠消失（高度归 0、x +24px、opacity 0，每行 200ms），随后空态提示淡入。
- 项目预览在其窗口打开、未最小化且浏览器标签页可见时以 60fps 无限循环播放，其余情况暂停。
- prefers-reduced-motion：跳过开机动画，窗口开关瞬间完成，每个预览停留在 t = 1.2s 静态帧并附带一个供访客主动点击的播放按钮，同时停止时钟闪烁与 REC 脉动。

## 视觉与图像风格
不使用任何位图。全部视觉均以代码绘制：壁纸是叠加在桌面底色上、按 8px 网格排布的 2px #46716D CSS 点阵；桌面图标为 3 倍放大的 16×16 像素风 SVG；关于页头像为根据 OWNER_NAME 首字母生成的 12×12 像素字标方砖（石板灰、奶油白与橘红方块组成，不含人脸）；六个项目预览均为绘制在 #1A2228 舞台上的 SVG、CSS 或 Canvas 动效作品。图标仅采用有限色板：外框深边 #24211C、奶油白 #F3ECDD、暖灰边框 #CBC5B7、石板深灰 #24323A 与橘红 #FF6A2B。

## 品牌语气
俏皮、带点极客味且温暖亲切。用简短句式对帧率、缓动曲线与渲染耗时展现冷幽默。文案绝不模仿任何真实操作系统的提示信息。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/retro-desktop-os-portfolio · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
