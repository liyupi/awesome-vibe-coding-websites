---
name: "交互式 3D 地球旅行日志"
name_en: "Interactive 3D Globe Travel Journal"
colors:
  ink: "#0A1220"
  navy: "#0F1B2D"
  panel: "#131F33"
  hairline: "#24324A"
  chalk: "#E8E2D4"
  muted: "#8E9AAE"
  amber: "#F2A541"
  amber_soft: "#FFD08A"
  atmosphere: "#7FA8D9"
  night: "#050A14"
typography:
  display_hero_h1_city_names_section_titles_wordmark_italic_hero_300_at_clamp_44px_6_2vw_96px_line_height_1_02_letter_spacing_0_02em_city_names_400_at_56px_desktop_38px_mobile_italics_carry_emphasis_words_in_amber: { family: "Fraunces", weights: [300, 400, 600] }
  text_body_17px_1_7_desktop_and_16px_mobile_ui_labels_14px_600_buttons_15px_600: { family: "Manrope", weights: [400, 500, 600] }
  mono_coordinates_trip_day_labels_kickers_stat_units_legend_chips_12px_uppercase_with_letter_spacing_0_12em: { family: "IBM Plex Mono", weights: [400, 500] }
spacing: "8px 基准单位。页面容器最大宽度 1360px，左右内边距桌面端 40px（移动端 20px）。区块上下内边距桌面端 120–140px、移动端 72–88px。日志条目最小高度桌面端 92vh、移动端 80vh。正文行宽 60–66ch。"
radius: "按钮与胶囊标签 999px；卡片、弹窗与作者人像 10px（缩略图 6px）；输入框 8px。其余元素保持直角。"
---

# 交互式 3D 地球旅行日志 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **深墨** `#0A1220` — 页面背景与渲染器清屏色
- **海军蓝** `#0F1B2D` — 地球海洋昼面、滚动后的顶栏背景（78% 不透明度配 14px 背景模糊）
- **面板蓝** `#131F33` — 故事卡、札记卡片、统计横带与输入框背景
- **细线蓝** `#24324A` — 1px 分隔线、卡片描边、未激活图例胶囊与平面地图经纬网
- **粉笔白** `#E8E2D4` — 陆地点阵、标题与正文文字
- **柔灰蓝** `#8E9AAE` — 次级文案、图注、经纬坐标与未激活坐标钉
- **琥珀** `#F2A541` — 唯一强调色：航线弧、坐标钉、脉冲光环、主按钮、激活态图例胶囊与焦点环
- **柔琥珀** `#FFD08A` — 弧线前沿光点、夜面城市灯火与琥珀元素悬停态
- **大气蓝** `#7FA8D9` — 地球边缘菲涅尔光晕（叠加混合，最大强度 35%）
- **暗夜蓝** `#050A14` — 海洋球体夜面与平面地图夜影多边形（55% 不透明度）

## 字体排版
- **展示体：首屏 H1、城市名、区块标题、文字标（斜体）。首屏 H1 字重 300、clamp(44px, 6.2vw, 96px)、行高 1.02、字距 -0.02em；城市名字重 400、桌面端 56px / 移动端 38px；斜体用于琥珀色强调词** — Fraunces（OFL），字重 300/400/600。请自托管字体文件。
- **正文体：正文桌面端 17px/1.7、移动端 16px，界面标签 14px 600，按钮 15px 600** — Manrope（OFL），字重 400/500/600。请自托管字体文件。
- **等宽体：经纬度、旅途天数标签、眉标、统计单位、图例胶囊；12px 大写、字距 0.12em** — IBM Plex Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：8px 基准单位。页面容器最大宽度 1360px，左右内边距桌面端 40px（移动端 20px）。区块上下内边距桌面端 120–140px、移动端 72–88px。日志条目最小高度桌面端 92vh、移动端 80vh。正文行宽 60–66ch。
- 圆角：按钮与胶囊标签 999px；卡片、弹窗与作者人像 10px（缩略图 6px）；输入框 8px。其余元素保持直角。

## 动效语言
- 缓动曲线：--ease-out cubic-bezier(0.22, 1, 0.36, 1) 用于入场显现与卡片；--ease-io cubic-bezier(0.65, 0, 0.35, 1) 用于地球旋转。整体缓慢而具电影感，绝无弹跳。
- 首屏入场：地球在 1800ms 内自不透明度 0、缩放 0.92 淡入放大至 1；陆地点阵按纬度扫掠显现（着色器 uniform uReveal 在 2200ms 内由 0 增至 1，低于阈值的点 alpha 为 0）；H1 各行以 120ms 交错上浮 24px；滚动提示的箭头每 2.4s 轻摆 6px。
- 待机自转：在首屏期间地球绕 Y 轴以 0.045 rad/s 自转并带 12deg X 轴倾角；一旦进入日志区块，自转在 600ms 内缓停。
- 昼夜交替：uniform uSunDir 在世界空间中每 120s 绕 Y 轴完整旋转一周（独立于地球自身旋转），保持固定 18deg 赤纬角；晨昏线采用柔和过渡带 smoothstep(-0.12, 0.12, dot(normal, sunDir))。
- 日志滚动联动（桌面端）：对每个 i >= 1 的条目，ScrollTrigger（触发器为条目 article，start 'top 80%'，end 'top 30%'，scrub 0.8）将进度 p 映射为 arcProgress[i-1] = p，并按经 --ease-io 曲线处理的 p 在第 i-1 站与第 i 站间插值旋转地球；当 0 < p < 1 时光点停留在弧线前端；当 p 达到 1 时，该站坐标钉由柔灰蓝切换为琥珀色并触发一次 700ms 光环扩散。第 0 条在相同滚动区间内将地球从待机自转平稳转至首站。向上回滚时一切精确逆向还原。
- 地球画布布局：全视口固定画布铺于内容之后。首屏中地球居中于视口宽度 62% 处、半径为视口高度的 40%；在日志区块前 30% 的滚动进程中（scrub）滑移至宽度 70% 处并微缩至半径 34%；日志结束后画布在统计横带下方淡至 18% 不透明度，并在关于作者区块前淡至 0。
- 坐标钉：半径 0.012 的琥珀圆盘；激活态坐标钉发射双层脉冲环（缩放 1 至 2.6，不透明度 0.8 至 0，2.2s 循环，错相 1.1s）；悬停时圆盘放大至 1.4 倍并在一旁投影显示 HTML 标签（城市名与等宽经纬度），鼠标变为手型。
- 故事卡：打开时遮罩在 240ms 内淡入 72% 深墨色，卡片以 420ms --ease-out 上浮 24px 并渐显；地球同时以 1.2s --ease-io 转向所选站点；切换上一站/下一站时照片 300ms 交叉淡变，文字沿行进方向滑移 16px。
- 内容显现：日志文字块、统计数据与关于作者内容自 opacity: 0、translateY(18px) 出发，在到达 'top 85%' 时以 800ms --ease-out 落位（仅触发一次），同级元素交错 80ms。统计数字使用等宽数字在 1400ms 内递增计数。
- 平面地图（移动端与减少动态模式）：当对应条目越过视口 60% 处时，弧线通过 stroke-dashoffset 在 1200ms --ease-out 内绘出；坐标钉以 CSS 关键帧脉动；夜影多边形以每秒 1deg 经度缓缓推移。开启 prefers-reduced-motion 时：禁用 Lenis、脉动、夜影漂移、数字递增与入场显现；所有弧线初始即绘制完毕，所有坐标钉初始呈琥珀色，故事卡无位移直接打开。

## 视觉与图像风格
共七张照片，作为统一视觉系列处理：六张旅途实景照呈现低饱和青灰与琥珀交织的 35mm 胶片质感（暮色、蓝调时刻与暖调弱光、细腻颗粒、无人物近景正脸、无清晰招牌或商标），外加一张同光影风格的虚构作者人像。所有照片在 CSS 中套用统一滤镜 filter: saturate(0.9) contrast(1.05)，叠加由内联 SVG feTurbulence（baseFrequency 0.9，numOctaves 2）data URI 构成的 ::after 胶片颗粒蒙层（14% 不透明度、mix-blend-mode: overlay），以及 8% 粉笔白 1px 内描边。其余一切皆由代码绘制：点阵地球、航线弧、坐标钉、大气层、星点、平面 SVG 地图、网站图标与图例色标。不使用地图瓦片、地球贴图或卫星影像。

## 品牌语气
安静、细腻、温暖；善用具体人名、数字与微小的人情瞬间；绝不使用浮夸的旅游宣传册腔调。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/interactive-3d-globe-travel-journal · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
