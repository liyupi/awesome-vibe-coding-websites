---
name: "3D 传送门世界之旅"
name_en: "3D Portal Worlds Journey"
colors:
  panel: "#0B0F14"
  panel_text: "#F4EFE6"
  panel_muted: "#A9B0B8"
  panel_hairline: "rgba(255,255,255,0.16)"
  ink_light: "#F6F1E6"
  ink_dark: "#12301F"
  w1_fog: "#F6F2E3"
  w1_sky_mint: "#BFE6DC"
  w1_leaf: "#1F8A4C"
  w1_deep_leaf: "#0F4D2E"
  w1_lemon: "#FFC914"
  w1_orange: "#FF8A1F"
  w1_terracotta: "#C8643C"
  w1_sunlight: "#FFE2A0"
  w1_ink: "#12301F"
  w1_accent: "#E8590C"
  w2_night_indigo: "#0B1340"
  w2_electric_indigo: "#3B4BD8"
  w2_fog: "#1A2470"
  w2_wet_deck: "#101736"
  w2_window_amber: "#FFB347"
  w2_deep_amber: "#FF7A1A"
  w2_foliage: "#1E6B5A"
  w2_rain: "#AFC4FF"
  w2_ink: "#F3EEDF"
  w3_turquoise: "#0FA3C7"
  w3_aqua_haze: "#BFF3EC"
  w3_reef_rock: "#2B6E86"
  w3_coral_pink: "#FF5E8A"
  w3_coral_orange: "#FF8F5C"
  w3_magenta: "#D83A8F"
  w3_sea_teal: "#12C7B2"
  w3_jelly: "#FFD1E8"
  w3_sunlight: "#FFF4E0"
  w3_ink: "#06303F"
  w4_zenith_violet: "#2B1672"
  w4_rose: "#B0387F"
  w4_tangerine: "#FF7A2F"
  w4_sun_glow: "#FFD08A"
  w4_planet_lit: "#E9C9F2"
  w4_planet_shadow: "#5B3FA8"
  w4_fog: "#C24C7A"
  w4_silhouette: "#1C0E3F"
  w4_ink: "#FFF4E6"
  w5_vault: "#2A0508"
  w5_oxblood: "#5C0F14"
  w5_fog: "#3A070B"
  w5_shelf_wood: "#3B0A0D"
  w5_spine_red: "#A3271F"
  w5_gilt: "#C8922E"
  w5_paper: "#FFF1CF"
  w5_candle_gold: "#FFC24B"
  w5_floor: "#1A0305"
  w6_overcast: "#DDE6F0"
  w6_fog: "#8F98A6"
  w6_concrete_light: "#B9BEC6"
  w6_concrete_mid: "#7C838E"
  w6_concrete_dark: "#2E333B"
  w6_cyan: "#00E5FF"
  w6_magenta: "#FF2BD6"
  w6_channel: "#1B1F26"
  w7_night: "#05070F"
  w7_horizon: "#0E1B2E"
  w7_fog: "#070B18"
  w7_aurora_green: "#3DFFA2"
  w7_aurora_teal: "#19D3C5"
  w7_ice_violet: "#B39DFF"
  w7_deep_violet: "#6B4BD8"
  w7_snow: "#DCE8F5"
  w7_whale_glass: "#CFE6FF"
  w8_deep_teal: "#052B33"
  w8_fog: "#0B4A52"
  w8_ground: "#06343B"
  w8_moss: "#0E6B66"
  w8_brass: "#D9A441"
  w8_brass_light: "#FFD98A"
  w8_brass_dark: "#7A5417"
  w8_copper: "#C4683A"
  w8_verdigris: "#3FC1A5"
  w8_bulb: "#FFE6A8"
typography:
  display_wordmark_intro_line_world_names_drawer_headings_fraunces_variable_with_font_variation_settings_opsz_144_soft_100_wonk_0_world_names_at_weight_300_upright_intro_line_at_weight_300_italic_wordmark_at_weight_500: { family: "Fraunces Variable", weights: [300, 500] }
  text_captions_buttons_drawer_body_16px_24px_body_14px_20px_controls_weight_400_500_for_buttons_and_names_in_the_index: { family: "Manrope Variable", weights: [400, 500] }
  mono_world_numbers_countdown_eyebrows_prices_12px_letter_spacing_0_08em_uppercase_for_eyebrows: { family: "DM Mono", weights: [400] }
spacing: "以 8px 为基础单位。桌面端浮层四周留白 40px；手机端留白 20px（底部栏为 12px）。标题卡区域最大宽度 620px。控制按钮为 44px 圆形，间距 12px。抽屉宽度 440px，内边距 32px；抽屉内各区块间距 40px 并以 1px 细线分隔。页面永不滚动：html 和 body 设为 100dvh 且 overflow hidden；仅抽屉和底部弹窗内部可滚动。"
radius: "控制按钮与手机端底部栏为全圆角（999px）。面板类元素：抽屉内侧两角与底部弹窗顶部两角为 20px。传送门为胶囊形：宽 2.6 单位、高 4.4 单位的矩形，上下两端各接半径 1.3 的半圆。界面中不再使用其他圆角形状。"
---

# 3D 传送门世界之旅 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **面板底色** `#0B0F14` — 「工作室」抽屉、移动端底部栏与世界列表抽屉的背景色，不透明度 78% 叠加 20px 背景模糊。绝不作为页面主背景使用。
- **面板主文字** `#F4EFE6` — 面板内部所有主文本。
- **面板次文字** `#A9B0B8` — 面板内部次级文本：价格、说明、地址。
- **面板细线** `rgba(255,255,255,0.16)` — 面板内的 1px 边框与分隔线。
- **浅色浮层字** `#F6F1E6` — 暗色世界（世界 2、4、5、6、7、8）的浮层文字颜色。每个世界都会将 --ink 设为专属近白色，此色为兜底值。
- **深色浮层字** `#12301F` — 两个明亮世界的浮层文字颜色（世界 1 与世界 3 使用专属深色）。
- **W1 雾色** `#F6F2E3` — 柑橘玻璃温室：雾效、画布清屏色、首帧渲染前的页面背景色、遮罩色（--shade）。
- **W1 天空薄荷** `#BFE6DC` — 柑橘玻璃温室：天空渐变顶部、玻璃色调。
- **W1 树叶绿** `#1F8A4C` — 柑橘玻璃温室：树冠受光面。
- **W1 深叶绿** `#0F4D2E` — 柑橘玻璃温室：树冠背光面、剪影状铁艺拱肋。
- **W1 柠檬黄** `#FFC914` — 柑橘玻璃温室：60% 的果实颜色、光束色调。
- **W1 柑橘橙** `#FF8A1F` — 柑橘玻璃温室：40% 的果实颜色。
- **W1 陶土色** `#C8643C` — 柑橘玻璃温室：花盆及瓷砖走道收边。
- **W1 阳光** `#FFE2A0` — 柑橘玻璃温室：平行光颜色。
- **W1 墨色** `#12301F` — 柑橘玻璃温室：浮层文字 --ink。
- **W1 强调色** `#E8590C` — 柑橘玻璃温室：进度刻度、传送门边缘与焦点环使用的 --accent。
- **W2 夜靛蓝** `#0B1340` — 蓝调时刻天台：天空顶部。
- **W2 电光靛** `#3B4BD8` — 蓝调时刻天台：天空地平线色带、湿润表面的轮廓反光。
- **W2 雾色** `#1A2470` — 蓝调时刻天台：雾效。
- **W2 湿木平台** `#101736` — 蓝调时刻天台：露台地面、花箱、城市塔楼。
- **W2 窗灯琥珀** `#FFB347` — 蓝调时刻天台：亮灯窗户、灯串；--accent。
- **W2 深琥珀** `#FF7A1A` — 蓝调时刻天台：最近的灯具及其倒影。
- **W2 植物绿** `#1E6B5A` — 蓝调时刻天台：草丛与小型树木。
- **W2 雨丝蓝** `#AFC4FF` — 蓝调时刻天台：雨线与涟漪光环。
- **W2 墨色** `#F3EEDF` — 蓝调时刻天台：--ink。遮罩色（--shade）为 #070B26。
- **W3 绿松石** `#0FA3C7` — 天空珊瑚礁：天空顶部。
- **W3 水雾青** `#BFF3EC` — 天空珊瑚礁：地平线、雾效与云影。
- **W3 礁石蓝** `#2B6E86` — 天空珊瑚礁：浮空岩岛。
- **W3 珊瑚粉** `#FF5E8A` — 天空珊瑚礁：枝状珊瑚与水母光晕。
- **W3 珊瑚橙** `#FF8F5C` — 天空珊瑚礁：脑珊瑚与管状珊瑚簇。
- **W3 洋红** `#D83A8F` — 天空珊瑚礁：扇形珊瑚；--accent。
- **W3 海藻青** `#12C7B2` — 天空珊瑚礁：海草飘带。
- **W3 水母粉** `#FFD1E8` — 天空珊瑚礁：水母伞盖。
- **W3 阳光** `#FFF4E0` — 天空珊瑚礁：平行光颜色。
- **W3 墨色** `#06303F` — 天空珊瑚礁：--ink（深色，因该世界明亮）。遮罩色（--shade）为 #D9F7F2。
- **W4 天顶紫** `#2B1672` — 盐湖之镜：天空顶部。
- **W4 玫瑰紫** `#B0387F` — 盐湖之镜：天空中段色带。
- **W4 橘红** `#FF7A2F` — 盐湖之镜：地平线色带；--accent。
- **W4 日落余晖** `#FFD08A` — 盐湖之镜：日落处辉光、行星光环。
- **W4 行星亮面** `#E9C9F2` — 盐湖之镜：光环行星受光面。
- **W4 行星暗面** `#5B3FA8` — 盐湖之镜：行星背光面。
- **W4 雾色** `#C24C7A` — 盐湖之镜：雾效。
- **W4 剪影紫** `#1C0E3F` — 盐湖之镜：石堆与木桩；遮罩色（--shade）。
- **W4 墨色** `#FFF4E6` — 盐湖之镜：--ink。
- **W5 穹顶暗红** `#2A0508` — 群飞书馆：天花板穹顶。
- **W5 牛血红** `#5C0F14` — 群飞书馆：墙面与长地毯。
- **W5 雾色** `#3A070B` — 群飞书馆：雾效。
- **W5 书架木** `#3B0A0D` — 群飞书馆：书架、木梯、阅览桌。
- **W5 书脊红** `#A3271F` — 群飞书馆：55% 的书脊颜色（另有 30% 使用 #7A1420，5% 使用 #1F3A3A）。
- **W5 鎏金** `#C8922E` — 群飞书馆：10% 的书脊颜色、二层阳台栏杆。
- **W5 纸页米** `#FFF1CF` — 群飞书馆：飞舞的书页；--ink。
- **W5 烛火金** `#FFC24B` — 群飞书馆：烛焰及其光晕；--accent。
- **W5 地面深红** `#1A0305` — 群飞书馆：地毯以外的地面；遮罩色（--shade）。
- **W6 阴天灰** `#DDE6F0` — 光瀑峡谷：头顶窄缝天空。
- **W6 雾色** `#8F98A6` — 光瀑峡谷：雾效。
- **W6 浅混凝土** `#B9BEC6` — 光瀑峡谷：受光混凝土墙面。
- **W6 中混凝土** `#7C838E` — 光瀑峡谷：大部分墙体表面。
- **W6 深混凝土** `#2E333B` — 光瀑峡谷：底部与幽深凹槽。
- **W6 霓虹青** `#00E5FF` — 光瀑峡谷：七道光瀑中的四道；--accent。
- **W6 霓虹品红** `#FF2BD6` — 光瀑峡谷：七道光瀑中的三道。
- **W6 水渠暗灰** `#1B1F26` — 光瀑峡谷：底部水渠。遮罩色（--shade）为 #14171C；--ink 为 #F4F7FA。
- **W7 极夜黑** `#05070F` — 鲸跃极光：夜空；遮罩色（--shade）。
- **W7 地平线蓝** `#0E1B2E` — 鲸跃极光：地平线微光。
- **W7 雾色** `#070B18` — 鲸跃极光：雾效。
- **W7 极光绿** `#3DFFA2` — 鲸跃极光：极光下缘；--accent。
- **W7 极光青** `#19D3C5` — 鲸跃极光：极光中段。
- **W7 冰紫** `#B39DFF` — 鲸跃极光：极光上缘、鲸鱼轮廓光。
- **W7 深紫** `#6B4BD8` — 鲸跃极光：雪地阴影。
- **W7 雪白** `#DCE8F5` — 鲸跃极光：月光照耀的雪面。
- **W7 鲸鱼玻璃** `#CFE6FF` — 鲸跃极光：鲸鱼躯体。--ink 为 #EAF6FF。
- **W8 深鸭青** `#052B33` — 发条果园：天空顶部。
- **W8 雾色** `#0B4A52` — 发条果园：雾效与地平线。
- **W8 地面深青** `#06343B` — 发条果园：地面。
- **W8 苔藓青** `#0E6B66` — 发条果园：黄铜轨道间的苔藓。
- **W8 黄铜** `#D9A441` — 发条果园：树干、齿轮、叶片。
- **W8 黄铜高光** `#FFD98A` — 发条果园：金属高光；--accent。
- **W8 暗黄铜** `#7A5417` — 发条果园：背光黄铜。
- **W8 红铜** `#C4683A` — 发条果园：每隔两个齿轮出现一个红铜齿轮，以及摆锤。
- **W8 铜绿** `#3FC1A5` — 发条果园：树干连接环上的铜绿包浆。
- **W8 玻璃果灯** `#FFE6A8` — 发条果园：发光玻璃果实。--ink 为 #FFF3D6；遮罩色（--shade）为 #031D22。

## 字体排版
- **展示字体：文字标识、导语、世界名称、抽屉标题。Fraunces Variable，设置 font-variation-settings 'opsz' 144、'SOFT' 100、'WONK' 0。世界名称字重 300 正体，导语字重 300 斜体，文字标识字重 500。** — Fraunces Variable（OFL），字重 300/500。请自托管字体文件。
- **正文字体：说明文字、按钮、抽屉正文。正文 16px/24px，控件 14px/20px，常规字重 400，按钮与索引栏名称使用字重 500。** — Manrope Variable（OFL），字重 400/500。请自托管字体文件。
- **等宽字体：世界编号、倒计时、眉标、价格。12px，letter-spacing 0.08em，眉标全大写。** — DM Mono（OFL），字重 400。请自托管字体文件。

## 间距与圆角
- 间距：以 8px 为基础单位。桌面端浮层四周留白 40px；手机端留白 20px（底部栏为 12px）。标题卡区域最大宽度 620px。控制按钮为 44px 圆形，间距 12px。抽屉宽度 440px，内边距 32px；抽屉内各区块间距 40px 并以 1px 细线分隔。页面永不滚动：html 和 body 设为 100dvh 且 overflow hidden；仅抽屉和底部弹窗内部可滚动。
- 圆角：控制按钮与手机端底部栏为全圆角（999px）。面板类元素：抽屉内侧两角与底部弹窗顶部两角为 20px。传送门为胶囊形：宽 2.6 单位、高 4.4 单位的矩形，上下两端各接半径 1.3 的半圆。界面中不再使用其他圆角形状。

## 动效语言
- 旅程时钟：每个世界运行完全一致的 22.4 s 时间轴。0 至 1.6 s 抵达减速，2.5 s 标题卡入场，12.5 s 标题卡退场，14.0 s 传送门开启，20.0 s 开始加速逼近，22.4 s 穿越切换。八个世界完整循环一轮为 179.2 s，永不停止。
- 镜头漂流：相机沿向心 Catmull-Rom 轨道行进。速度为 baseSpeed 乘以 m(t)。前 1.6 s 内 m 按 easeOutCubic 从 3.0 降至 1.0，保持 1.0 至 20.0 s，随后在 2.4 s 内按 easeInCubic 从 1.0 升至 3.0。baseSpeed 为 railLength / 24.4，约每秒 1.5 单位，确保离开一个世界的速度与进入下一个世界的速度完全衔接。
- 传送门开启：14.0 s 时一道垂直光线在 1600 ms 内以 cubic-bezier(0.16, 1, 0.3, 1) 展开为完整胶囊形态。随后门框边缘光晕以 4 s 正弦波在 70% 至 100% 不透明度间呼吸闪烁，直至穿越。
- 穿越传送门：耗时 2.4 s，按 easeInCubic 加速。同一 2.4 s 内，浮层颜色（--ink、--accent、--shade）、外围雾效色调与环境音效均以 cubic-bezier(0.45, 0, 0.55, 1) 平滑交叉渐变。世界切换发生在距离传送门平面前 0.15 单位处，必须做到肉眼无感：无闪屏、无黑场、无硬切。
- 标题卡入场：编号 400 ms 淡入；名称每行上移 18px 并在 900 ms 内以 cubic-bezier(0.22, 1, 0.36, 1) 淡入，逐行错开 80 ms；说明文字延迟 250 ms 后在 600 ms 内淡入。标题卡退场：700 ms 内上移 8px 并以 cubic-bezier(0.4, 0, 1, 1) 淡出。每次固定在同一位置。
- 界面交互：悬停、按压与切换状态耗时 200 ms，曲线为 cubic-bezier(0.2, 0, 0, 1)。抽屉与底部弹窗滑入耗时 520 ms（cubic-bezier(0.22, 1, 0.36, 1)），滑出耗时 320 ms（cubic-bezier(0.4, 0, 1, 1)）。
- 环视模式：拖拽输入采用 120 ms 指数半衰期平滑处理。关闭环视模式或进入逼近阶段时，视角在 1200 ms 内以 easeOutCubic 回归轨道前进方向。
- 每个世界仅有一种标志性动态，详见各世界说明。世界内其余元素保持静止，或仅因该标志性动态连带变化（雾团掠过带动树叶微颤、雨滴落地激起倒影涟漪）。不做任何装饰性的自转、脉冲或悬浮，除进度刻度外不设任何循环界面动画。
- 减弱动态偏好：相机静止停留在每个世界的静止机位，每 20 s 通过 2500 ms 叠化切换世界，世界内部动态以 40% 速度运行，标题卡仅淡入淡出不位移，胶片颗粒保持静态。

## 视觉与图像风格
不使用任何图片、模型、贴图或音频文件。每个世界都在运行时由 three.js 基础几何体、实例化网格、噪声置换几何、点云与轻量 GLSL 着色器实时构建；所有精灵图或 matcap 纹理均在启动时通过内存 canvas 绘制。不使用阴影贴图、透射材质与后处理通道：发光靠叠加混合几何体实现，纵深靠雾效营造。所有天空与雾效渐变均加入一步哈希抖动，杜绝暗部色带断层。画布上方覆有一层胶片颗粒：启动时在 canvas 上绘制 128px 噪点平铺图，作为 CSS 背景以 6% 不透明度配合 mix-blend-mode overlay 呈现，每秒切换 8 次偏移位置。浮层文字下方覆有一层柔和暗角（径向渐变，中心透明至四角 22% 黑色）。左下角文字背后设有局部暗罩：以当前世界 --shade 色为中心的径向渐变，从角落 72% 不透明度渐变至 60% 视口宽度处的 0，确保说明文字在每个世界中保持至少 4.5:1 的对比度。

## 品牌语气
沉静、精准、略带克制的冷峻感。使用包含具体名词与数字的短句。不使用感叹号、不使用浮夸营销词汇、表面上不谈论技术本身：文案只谈论空间、光线与时间。

---
灵感来源：Hands-off journey through code-drawn 3D worlds linked by portals, with synthesized ambient sound（作者 @Ethan Mollick） — https://www.oneusefulthing.org/p/fable-52-and-jagged-agi
— VibeFather 原创提示词 · https://vibefather.ai/t/3d-portal-worlds-journey · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
