---
name: "3D 产品配置器页面"
name_en: "3D Product Configurator Page"
colors:
  paper: "#F3F1EC"
  stage: "#FBFAF7"
  stage_edge: "#E3DFD6"
  surface: "#FFFFFF"
  surface_2: "#F8F7F3"
  ink: "#17181B"
  muted: "#6B6A66"
  line: "#DCD8CF"
  line_strong: "#A9A59C"
  accent_graphite_default: "#3557D4"
  footer: "#17181B"
  footer_text: "#ECE9E2"
typography:
  display_h1_product_name_h2s_big_stat_numbers_odometer_total: { family: "Bricolage Grotesque Variable", weights: [600, 700] }
  text_body_buttons_option_names_spec_values_faq: { family: "Inter Variable", weights: [400, 500, 600] }
  mono_eyebrows_step_numbers_price_deltas_part_numbers_readouts_character_counter_uppercase_eyebrows_with_0_14em_tracking: { family: "JetBrains Mono", weights: [400, 500] }
  engraving_style_serif_only_canvas_texture_and_its_segmented_control_label: { family: "Instrument Serif", weights: [400] }
spacing: "8px 基准网格。内容容器最大宽度 1200px，桌面端左右内边距 48px，移动端 20px。舞台以下各区块上下内边距桌面端 128px、移动端 80px。配置器面板内边距 24px，步骤之间间距 28px。页眉高度桌面端 64px、移动端 56px。"
radius: "配置面板与抽屉 20px（抽屉仅左侧双角圆角），评价卡片 16px，选项卡片与输入框 12px，按钮 999px（胶囊形），色板与角标全圆，部件标签胶囊 999px。"
---

# 3D 产品配置器页面 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **纸白** `#F3F1EC` — 页面主背景、滚动后页眉背景（86% 不透明度配 10px 背景模糊）
- **舞台中心** `#FBFAF7` — 舞台径向渐变背景的中心高光色
- **舞台边缘** `#E3DFD6` — 舞台径向渐变背景的外缘色调，接触阴影落在此色之上
- **面板白** `#FFFFFF` — 配置器面板（94% 不透明度）、评价卡片、购物车抽屉、规格表行背景
- **浅灰面** `#F8F7F3` — 输入框、未选中的分段控制器轨道、里程表数字槽、购物车缩略图底槽
- **墨黑** `#17181B` — 标题、正文、主图标、部件标签胶囊文字
- **弱化灰** `#6B6A66` — 辅助文案、图注、规格项名称、等宽眉标
- **细线** `#DCD8CF` — 1px 边框、表格横线、分割线
- **强线** `#A9A59C` — 3D 牵引线、输入框悬停边框、未选中单选圆环
- **主题强调色（默认石墨灰）** `#3557D4` — CSS 变量 --accent。随所选机身涂装动态切换：粉笔白 #96643B、石墨灰 #3557D4、信号橙 #C94A22、泻湖绿 #1E6F6B。用于加入购物车按钮、选中圆环与边框、焦点环、星标、购物车角标、里程表下划线及当前部件序号，切换时 400ms 过渡。
- **页脚深底** `#17181B` — 页脚背景色
- **页脚浅字** `#ECE9E2` — 页脚文字色；链接常态 70% 不透明度，悬停时 100%

## 字体排版
- **展示字体：H1 产品型号名、各区块 H2、大号数据统计、里程表总价** — Bricolage Grotesque Variable（OFL），字重 600/700。请自托管字体文件。
- **正文字体：正文段落、按钮、选项名称、规格数值、FAQ** — Inter Variable（OFL），字重 400/500/600。请自托管字体文件。
- **等宽字体：眉标、步骤编号、加价差额、部件编号、读数、字数统计（全大写眉标字距 0.14em）** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。
- **仅用于镌刻样式「Serif」（画布贴图与对应分段按钮标签）** — Instrument Serif（OFL），字重 400。请自托管字体文件。

## 间距与圆角
- 间距：8px 基准网格。内容容器最大宽度 1200px，桌面端左右内边距 48px，移动端 20px。舞台以下各区块上下内边距桌面端 128px、移动端 80px。配置器面板内边距 24px，步骤之间间距 28px。页眉高度桌面端 64px、移动端 56px。
- 圆角：配置面板与抽屉 20px（抽屉仅左侧双角圆角），评价卡片 16px，选项卡片与输入框 12px，按钮 999px（胶囊形），色板与角标全圆，部件标签胶囊 999px。

## 动效语言
- 缓动曲线变量：--ease-out cubic-bezier(0.22, 0.61, 0.36, 1) 用于抽屉、入场浮现与淡入淡出；--ease-io cubic-bezier(0.65, 0, 0.35, 1) 用于 FAQ 手风琴；GSAP 'power2.inOut' 用于拆解曲线。除 240ms 购物车角标弹跳外无回弹。
- 模型待机自转：当阶段为 'configure' 且用户连续 6 秒未触碰画布时，偏航角以 0.18 rad/s 缓慢递增；pointerdown 时立即停止。
- 拖拽旋转（自定义 Hook useDragRotate，不使用 OrbitControls，保留触屏滚屏）：拖拽画布容器更新 yaw += dx × 0.008 与 pitch += dy × 0.005（pitch 限 [-0.35, 0.35] rad），松手后按 velocity *= exp(-dt × 4) 衰减；touch-action: pan-y，光标 grab/grabbing，聚焦时左右方向键旋转 15°。
- 选项切换：所有材质颜色、roughness、sheen 与 bumpScale 以 value += (target - value) × (1 - exp(-dt × 9)) 阻尼过渡（约 350ms 稳定）；--accent 颜色以 400ms 过渡。
- 价格里程表：每位数字为 1em 高 overflow-hidden 的 0–9 纵向列，380ms cubic-bezier(0.2, 0.8, 0.2, 1) 平移至 -digit × 10%；总价变化时下方 2px 主题色下划线 500ms 内完成 opacity 0 → 1 → 0 闪烁。
- 爆炸拆解视图（桌面端）：#product 绑定 GSAP ScrollTrigger（start 'top top', end 'bottom bottom', scrub 0.6）向 sceneRef 写入 p ∈ [0, 1]，按分段 power2.inOut 曲线计算全局 e 及各部件错峰系数 e_i，在 useFrame 中更新位移。
- 由 p 驱动的阶段过渡：0–0.15 为配置期；0.15–0.25 面板与主标题右移 24px 淡出，模型从 x -0.7 滑至 0，相机 z 从 6.2 推至 7.6；0.25–0.75 显示内部构造标题；0.55–0.75 额外旋转 0.44 rad；0.95–1 进入 'after'，内部阶段姿态以 smoothstep 混合，上滚可还原用户手动旋转。
- 部件标注：随 e_i 通过 0.6 → 1.0 淡入并上浮 8px，回退时反向淡出；牵引线同步透明度。
- 舞台以下入场：data-reveal 元素初始 opacity 0、translateY(24px)，顶部越过视口 85% 时（ScrollTrigger.batch，仅一次）以 700ms --ease-out 归位，同级错峰 80ms。
- 购物车抽屉：translateX(100%) → 0 耗时 380ms --ease-out，遮罩 #17181B 在 300ms 内 0 → 35%；加入商品时角标 scale 1 → 1.25 → 1 耗时 240ms。
- 拖拽提示胶囊图标循环旋转 -12° → 12°（1.6s ease-in-out），首次拖拽后淡出；滚动引导箭头 2s 内循环上下轻跳 6px。
- prefers-reduced-motion：关闭待机自转、拖拽惯性、滑动里程表、入场浮现与图标摆动，选项即时切换，抽屉仅 150ms 淡入；拆解视图退化为阶跃静态图（0.25 ≤ p ≤ 0.75 时 e = 1，否则 0），无错峰与额外旋转，面板在 p = 0.2 瞬间切换。

## 视觉与图像风格
无照片、无外部 3D 文件。耳机由 three.js 基础几何体（LatheGeometry、TorusGeometry、沿 CatmullRomCurve3 的 TubeGeometry、CylinderGeometry、drei RoundedBox）与 MeshPhysicalMaterial 程序化构建；镌刻铭牌与针织凹凸贴图通过 CanvasTexture 绘制；色板与耳罩预览为 CSS。采用四个 drei Lightformer 柔光阵列加环境光与定向光布光，配 ContactShadows 接触阴影与径向渐变舞台背景。图标使用 Lucide（1.75px 描边）。除访客镌刻外，模型不含任何 Logo 或文字。

## 品牌语气
冷静、精准、务实，如同一间标注清晰的工坊。短句表达、真实数字、杜绝浮夸修饰词；技术标签使用等宽字体，用户评价保留生活温度。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/3d-product-configurator-page · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
