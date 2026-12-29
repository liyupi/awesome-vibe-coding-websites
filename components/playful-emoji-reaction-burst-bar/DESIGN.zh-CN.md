---
name: "俏皮表情互动爆发条组件"
name_en: "Playful Emoji Reaction Burst Bar"
rounded: "full"
colors:
  pure_studio_white: "#FFFFFF"
  porcelain_capsule_surface: "#FFFFFF"
  cloud_pill_hover: "#F4F6FA"
  crisp_hairline_border: "#E4E7EE"
  obsidian_ink_primary: "#111827"
  cool_slate_secondary: "#64748B"
  joyful_coral_rose: "#FF4D6D"
  sunburst_tangerine: "#FF7A2F"
  electric_iris_violet: "#7C3AED"
  cobalt_sky_accent: "#2563EB"
typography:
  reaction_labels_popover_header_combo_burst_badge: { family: "Plus Jakarta Sans", weights: [500, 600, 700] }
  controls_popover_options_status_copy: { family: "Inter", weights: [400, 500, 600] }
  tabular_reaction_counts_combo_multipliers_tsx_code_snippet: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "全视口 100dvh 居中弹性布局摄影棚舞台，在均一纯色 #FFFFFF 上将单一悬浮表情互动胶囊条严格居中并保留充裕纯白画廊留白。1440x900 桌面端悬浮胶囊条宽约 580px-640px、高 62px（8px 内边距包裹 46px 高胶囊、6px 间距，右侧 1px 竖线与 42px 圆形「+ 更多」按钮），上方留足悬浮标签、连击徽章、粒子与 276px 浮层空间。390x844 移动端优雅折行为均衡双排 rounded-[26px] 容器，宽度不超 calc(100vw - 24px)，触控目标 >=44px 且 0px 横向溢出。右下角舞台控件容器严格距边 16px（bottom-4 right-4）。"
radius: "悬浮表情胶囊条 9999px 全圆角（窄屏折行容器 26px），单个表情计数胶囊与圆形「+ 更多」按钮 9999px，连击倍率胶囊与悬停提示气泡 9999px，快捷表情浮层 20px（内部格子 12px），右下角舞台控件条 9999px，Controls 浮层 16px，Code 抽屉左侧 14px。"
---

# 俏皮表情互动爆发条组件 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **纯净摄影棚白** `#FFFFFF` — 满屏 100dvh 均一纯色摄影棚画布底色，零背景渐变或图案干扰
- **瓷白胶囊表面** `#FFFFFF` — 悬浮表情互动胶囊条与可扩展快捷选择浮层主体底面
- **轻云悬停浅灰** `#F4F6FA` — 未激活表情胶囊与浮层格子悬停时的柔和微灰底色
- **清晰细线描边** `#E4E7EE` — 悬浮胶囊条、浮层与右下角舞台控件条的 1px 精致外框线
- **深曜石主墨黑** `#111827` — 高对比度表情计数数字、悬浮名称提示气泡与清晰按钮文字
- **清冷岩灰次级字** `#64748B` — 未激活胶囊数字、分隔线与浮层微型标题
- **欢愉珊瑚玫红** `#FF4D6D` — 心动红心徽章主填充、激活态粉红高亮环（#FFF1F4 底）与连击粒子
- **旭日活力橘橙** `#FF7A2F` — 炽热火焰与赞赏拍手暖色高光、中段连击渐变与彩纸火花
- **电光鸢尾紫** `#7C3AED` — 脑洞星爆徽章强调色、激活态浅紫高亮环（#F5F3FF 底）与高连击流光
- **钴蓝晴空强调** `#2563EB` — 上线火箭强调色、键盘聚焦环与浮层已选勾选微标

## 字体排版
- **表情名称标签、浮层标题与连击爆发徽章** — Plus Jakarta Sans（OFL），字重 500/600/700。请自托管字体文件。
- **控制浮层选项与辅助状态文案** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **等宽数字计数、连击倍率与 TSX 代码片段** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：全视口 100dvh 居中弹性布局摄影棚舞台，在均一纯色 #FFFFFF 上将单一悬浮表情互动胶囊条严格居中并保留充裕纯白画廊留白。1440x900 桌面端悬浮胶囊条宽约 580px-640px、高 62px（8px 内边距包裹 46px 高胶囊、6px 间距，右侧 1px 竖线与 42px 圆形「+ 更多」按钮），上方留足悬浮标签、连击徽章、粒子与 276px 浮层空间。390x844 移动端优雅折行为均衡双排 rounded-[26px] 容器，宽度不超 calc(100vw - 24px)，触控目标 >=44px 且 0px 横向溢出。右下角舞台控件容器严格距边 16px（bottom-4 right-4）。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 原创手绘多色内联 SVG 表情徽章（14 枚高光分明、线条精致的原创矢量图标）配合实时 HTML5 Canvas 几何爆发粒子与 Lucide 控件图标（零系统 Unicode Emoji、零照片、零外部网络资源）。

## 形状与圆角
- 圆角规范：悬浮表情胶囊条 9999px 全圆角（窄屏折行容器 26px），单个表情计数胶囊与圆形「+ 更多」按钮 9999px，连击倍率胶囊与悬停提示气泡 9999px，快捷表情浮层 20px（内部格子 12px），右下角舞台控件条 9999px，Controls 浮层 16px，Code 抽屉左侧 14px。（规范档位：`full`）

## 动效语言
- 指针靠近弹簧放大：指针掠过桌面端互动条时以 60fps 高斯衰减曲线柔和托举（-7px）并放大悬停徽章至 1.38x、带动相邻胶囊联动抬升，指针离开后归位 1.0x。
- 弹性点击挤压回弹 + 数字滚动跳增：点击时 SVG 徽章瞬间蓄力压缩（scale 0.86）再弹性跃出（1.24 -> 1.0），等宽计数同步平滑向上滚动更新。
- 递进式多击连击倍率徽章：1.4 秒内连点在对应表情正上方弹出跃动连击胶囊（x2、x3、x5、x10+），随连击递增色彩热力与俏皮微倾，停歇后柔和淡出。
- 无裁切 60fps Canvas 物理粒子爆发：每次点击喷射 14-24 枚精绘精灵（四角星、迷你红心、圆角彩纸、扩散涟漪环与飘浮 '+1'），具轻盈上扬初速、重力弧线、旋转与平滑衰减。
- 弹簧弹出「+ 更多」快捷表情浮层：点击 '+' 于 200ms cubic-bezier(0.22, 1, 0.36, 1) 内自右下角弹出 4x2 额外 SVG 表情网格；点选图标即刻顺滑加入主栏并爆发粒子。
- 手势门控 Web Audio 五声音阶波普音效：音高随连击递升的气泡/马林巴点击声，x5/x10 节点触发星光泛音和弦与浮层轻响，尊重静音开关与 prefers-reduced-motion。

## 品牌语气
俏皮灵动、干净利落、极简纯白摄影棚质感，兼具弹性弹簧趣味与锐利精致的矢量细节。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/playful-emoji-reaction-burst-bar · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
