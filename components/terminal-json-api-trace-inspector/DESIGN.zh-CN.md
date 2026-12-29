---
name: "终端 JSON 与 API 链路检视器"
name_en: "Terminal JSON & API Trace Inspector"
rounded: "full"
colors:
  deep_obsidian_canvas: "#05080D"
  console_chassis_surface: "#0B1018"
  console_strip_surface: "#0F1622"
  hairline_console_border: "#1E293B"
  frost_primary_ink: "#E2E8F0"
  slate_muted_ink: "#8B9BB4"
  emerald_string_200_ok: "#34D399"
  electric_amber_number_match: "#FBBF24"
  ice_cyan_boolean_method: "#38BDF8"
  signal_coral_slow_span: "#FB7185"
  phosphor_crt_finish: "#040B07"
  daylight_console_finish: "#F8FAFC"
typography:
  json_tree_keys_values_jsonpath_pills_span_bars_code_drawer: { family: "JetBrains Mono", weights: [400, 500, 600] }
  filter_placeholder_status_badges_controls_popover_labels: { family: "IBM Plex Sans", weights: [400, 500, 600] }
spacing: "全屏 100dvh 居中 Flexbox 工作室舞台，在纯净 #05080D 深黑曜石负空间正中央独立陈列单一开发者级 JSON 与 API 链路检视器窗口。在 1440×900 桌面端，检视器宽 clamp(660px, 60vw, 860px)，包含 48px 紧凑链路顶栏（请求方法胶囊、接口路径、HTTP 状态徽章、Trace ID、总毫秒徽章）、44px 实时过滤与展开/折叠工具栏、结构化等宽树视口（最大高度 520px，带细腻自定义滚动条，行高 28px，每层缩进 20px）以及 34px 微状态底栏（展示可见节点数、当前路径预览与快捷键提示）。在 390×844 移动端，检视器宽 calc(100vw - 24px)，延迟标签紧凑适配且严格 0px 横向溢出。右下角外缘浮层控件胶囊固定在 16px 边角留白处（bottom-4 right-4）。"
radius: "主终端检视器机身采用 16px 精密建筑圆角；实时过滤输入框与行内复制 JSONPath 胶囊采用 8px 圆角；HTTP 方法、状态与缓存徽章采用 6px 圆角；右下角默认收起的 Controls | Code 边角胶囊与行内耗时条轨道采用 9999px 全胶囊圆角；浮动 Controls 气泡采用 18px 圆角；右侧滑出 Code 抽屉左侧采用 16px 圆角。"
---

# 终端 JSON 与 API 链路检视器 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **深黑曜石画布** `#05080D` — 默认全屏 100dvh 纯净控制台工作室背景，零视觉干扰
- **控制台机身表面** `#0B1018` — 主体悬浮终端检视器壳体，配精密 1px 微光边缘与顶部细微高光棱线
- **控制台功能条表面** `#0F1622` — 检视器顶栏、实时过滤条与细腻的行悬停高亮底带
- **控制台细线描边** `#1E293B` — 锐利 1px 结构边框、树状缩进参考线与胶囊分隔线
- **霜白主墨色** `#E2E8F0` — JSON 属性键名、路由路径、主标签与抽屉标题（在 #0B1018 上对比度 >14:1）
- **岩板次级墨色** `#8B9BB4` — 括号标点、折叠节点计数摘要、行元信息与 null 标记（WCAG AA 对比度 >6.2:1）
- **翠绿字符串与 200 OK** `#34D399` — JSON 字符串字面量、HTTP 200 OK 状态徽章微光、低延迟耗时条（<10ms）与复制 JSONPath 成功确认
- **电光琥珀数值与高亮** `#FBBF24` — JSON 数值字面量、毫秒耗时数字、中段延迟条与实时筛选高亮荧光底色
- **冰青布尔与请求方法** `#38BDF8` — JSON 布尔字面量、POST HTTP 方法胶囊、激活聚焦边框环与悬停 JSONPath 复制胶囊点缀
- **信号珊瑚高耗时条** `#FB7185` — 瓶颈高延迟阶段条（>18ms）及备选预设中的 429/告警 HTTP 状态徽章变体
- **磷光 CRT 皮肤** `#040B07` — 可选暗夜绿磷终端画布，搭配 #09150F 壳体与 #4ADE80 单色终端荧光点缀
- **日光工程控制台皮肤** `#F8FAFC` — 可选清透浅色工程画布，搭配 #FFFFFF 壳体、#0F172A 深墨与 #059669/#D97706/#0284C7 语义语法令牌

## 字体排版
- **JSON 树键值、JSONPath 胶囊、耗时条与代码抽屉** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。
- **过滤框占位符、状态徽章与控制浮层标签** — IBM Plex Sans（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：全屏 100dvh 居中 Flexbox 工作室舞台，在纯净 #05080D 深黑曜石负空间正中央独立陈列单一开发者级 JSON 与 API 链路检视器窗口。在 1440×900 桌面端，检视器宽 clamp(660px, 60vw, 860px)，包含 48px 紧凑链路顶栏（请求方法胶囊、接口路径、HTTP 状态徽章、Trace ID、总毫秒徽章）、44px 实时过滤与展开/折叠工具栏、结构化等宽树视口（最大高度 520px，带细腻自定义滚动条，行高 28px，每层缩进 20px）以及 34px 微状态底栏（展示可见节点数、当前路径预览与快捷键提示）。在 390×844 移动端，检视器宽 calc(100vw - 24px)，延迟标签紧凑适配且严格 0px 横向溢出。右下角外缘浮层控件胶囊固定在 16px 边角留白处（bottom-4 right-4）。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码精绘的精密终端表面、1px 细线树状参考线、行内 SVG/CSS 瀑布流耗时条、语义化语法高亮与锐利 Lucide 矢量图标——零位图、零外部图片 URL。

## 形状与圆角
- 圆角规范：主终端检视器机身采用 16px 精密建筑圆角；实时过滤输入框与行内复制 JSONPath 胶囊采用 8px 圆角；HTTP 方法、状态与缓存徽章采用 6px 圆角；右下角默认收起的 Controls | Code 边角胶囊与行内耗时条轨道采用 9999px 全胶囊圆角；浮动 Controls 气泡采用 18px 圆角；右侧滑出 Code 抽屉左侧采用 16px 圆角。（规范档位：`full`）

## 动效语言
- 嵌套树弹簧高度折叠：点击任意对象或数组节点时，通过胡克定律弹簧求解器（默认刚度 340、阻尼 28）平滑驱动子树的垂直高度展开与收起，同步将展开箭头旋转 90deg 并柔顺淡入子行，全程零突兀重排。
- 悬停 JSONPath 胶囊滑入：鼠标悬停或键盘聚焦任意树行时，右侧以 120ms 不透明度与位移过渡浮现一枚清晰等宽胶囊，展示该节点的精确 JSONPath（如 $.spans[1].duration_ms）；点击即复制路径并切换为翠绿对勾徽章保持 1600ms。
- 实时筛选高亮与自动展开：在过滤框键入字符时瞬时筛选或高亮匹配的键名、值与路径，以发光琥珀底色（#FBBF24/25 底色 + #FEF08A 文字）醒目标注，并自动弹簧展开包含命中项的祖先分支。
- 行内毫秒耗时瀑布流条：链路阶段行按总耗时 42.8ms 比例绘制带偏移与宽度的瀑布流耗时条，并在切换链路预设时呈现流畅宽度过渡。
- 手势门控 Web Audio 机械轻响：严格在首次指针或键盘交互后初始化，在节点展开/折叠时播放低于 12ms 的利落深沉机械咔哒声，复制 JSONPath 时奏出清脆双音确认提示（可在 Controls 中随时开关）。
- 动态减弱无障碍兼容：在 prefers-reduced-motion: reduce 环境下，弹簧高度插值与胶囊显现均利落降级为 90ms 直接不透明度/高度切换。

## 品牌语气
精密外科手术般利落、极具触感、暗夜终端通透感——犹如一台精密硬件逻辑分析仪凝练为深蓝黑曜石玻璃与锐利等宽墨迹。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/terminal-json-api-trace-inspector · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
