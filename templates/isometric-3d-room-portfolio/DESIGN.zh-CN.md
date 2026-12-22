---
name: "等距 3D 房间作品集"
name_en: "Isometric 3D Room Portfolio"
colors:
  day_backdrop_top: "#FDE8D7"
  day_backdrop_bottom: "#E4E0F6"
  night_backdrop_top: "#121836"
  night_backdrop_bottom: "#2B2459"
  wall_left_day_night: "#F6E6D3 / #3A3F6E"
  wall_right_day_night: "#EFD7C0 / #30355F"
  floor_day_night: "#D8B28C / #3C3452"
  rug: "#9DCBB6"
  wood: "#C98D5E"
  shelf_blue: "#8FA7D6"
  coral: "#F08A6B"
  butter: "#FFD27A"
  lilac: "#C8B6FF"
  guitar_amber: "#E9A23B"
  leaf: "#6FAF7E"
  screen_ink: "#1E2238"
  screen_glow: "#7CE0D3"
  lamp_light: "#FFC873"
  panel_day: "#FFF9F2"
  panel_night: "#1B2047"
  ink: "#2C2433"
  ink_muted: "#6E6475"
  night_text: "#F3EEFF"
  hairline: "#EADBCB"
typography:
  display_name_chip_panel_titles_hover_labels_intro_line: { family: "Fredoka (Fontsource variable)", weights: [500, 600] }
  text_bios_card_copy_buttons_nav: { family: "Figtree (Fontsource variable)", weights: [400, 500, 600] }
  mono_eyebrows_stack_chips_track_durations_contact_values: { family: "JetBrains Mono (Fontsource)", weights: [400, 500] }
spacing: "浮层距视口边缘桌面端 24px / 移动端 16px。面板内边距桌面端 28px / 移动端 20px，面板模块间距 20px，列表内部间距 10–14px。采用 4px 基础阶梯（4、8、10、12、14、16、20、24、28、40）。"
radius: "浮层胶囊 999px；面板 24px；卡片与图片 18px；缩略图 12px；3D RoundedBox 圆角半径 0.06–0.12 世界单位，营造柔和的微缩玩具质感。"
---

# 等距 3D 房间作品集 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **昼间背景顶色** `#FDE8D7` — 画布后方白天页面渐变的顶部色标（蜜桃色）。
- **昼间背景底色** `#E4E0F6` — 画布后方白天页面渐变的底部色标（薰衣草紫）。
- **夜间背景顶色** `#121836` — 夜间背景渐变的顶部色标。
- **夜间背景底色** `#2B2459` — 夜间背景渐变的底部色标。
- **左侧墙面 昼 / 夜** `#F6E6D3 / #3A3F6E` — 左墙（x = -5 平面）的白天与夜晚配色。
- **右侧墙面 昼 / 夜** `#EFD7C0 / #30355F` — 右墙（z = -5 平面），略深于左墙。
- **地板 昼 / 夜** `#D8B28C / #3C3452` — 地板顶面；地板侧边与厚缘使用 #B98F69 / #2A2440。
- **地毯** `#9DCBB6` — 圆形地毯；夜间色调 #4A6B78。
- **原木** `#C98D5E` — 桌面、书架外框、画框、椅面；桌腿使用更深的木色 #A26C43。
- **书架蓝** `#8FA7D6` — 书架柜体与墙面信箱主体。
- **珊瑚橙** `#F08A6B` — 主强调色：信箱小旗、激活导航项、播放按钮、主行动按钮、白天模式焦点环。
- **奶油黄** `#FFD27A` — 台灯灯罩、书脊、飘浮音符粒子。
- **丁香紫** `#C8B6FF` — 书脊、豆袋沙发、项目缩略图色偏。
- **吉他琥珀** `#E9A23B` — 吉他面板；侧板与背板 #B86B2A，琴颈 #7A4A2A。
- **绿叶** `#6FAF7E` — 绿植叶片；花盆 #E7C9B0。
- **屏幕深墨** `#1E2238` — 显示器屏幕底色与夜间浅色徽章上的文字色。
- **屏幕荧光青** `#7CE0D3` — 显示器上的代码色条、夜间显示器点光源、夜间模式焦点环。
- **台灯暖光** `#FFC873` — 夜间台灯点光源与串灯自发光颜色。
- **昼间面板** `#FFF9F2` — 白天模式下的面板与徽章表面（94% 不透明度配 12px 背景模糊）。
- **夜间面板** `#1B2047` — 夜间模式下的面板与徽章表面（92% 不透明度配 12px 背景模糊）。
- **墨灰** `#2C2433` — 白天模式主文字色。
- **柔墨灰** `#6E6475` — 白天模式次级文字色；夜间次级文字色为 #A9A6CC。
- **夜间主文** `#F3EEFF` — 夜间模式主文字色。
- **细线灰** `#EADBCB` — 白天边框与分割线；夜间边框为 #343B72。

## 字体排版
- **展示标题：姓名徽章、面板标题、悬停标签、开场白主句** — Fredoka (Fontsource variable)（OFL），字重 500/600。请自托管字体文件。
- **正文：个人简介、卡片文案、按钮、导航** — Figtree (Fontsource variable)（OFL），字重 400/500/600。请自托管字体文件。
- **等宽字体：眉标、技术栈徽章、曲目时长、联系方式数值** — JetBrains Mono (Fontsource)（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：浮层距视口边缘桌面端 24px / 移动端 16px。面板内边距桌面端 28px / 移动端 20px，面板模块间距 20px，列表内部间距 10–14px。采用 4px 基础阶梯（4、8、10、12、14、16、20、24、28、40）。
- 圆角：浮层胶囊 999px；面板 24px；卡片与图片 18px；缩略图 12px；3D RoundedBox 圆角半径 0.06–0.12 世界单位，营造柔和的微缩玩具质感。

## 动效语言
- 单一共享状态库驱动全站：{ focus: null | 'about' | 'projects' | 'music' | 'contact', hovered: string | null, night: boolean, playing: boolean, trackIndex: number }。悬停 HTML 导航项同步设置 hovered，使 3D 物件与导航联动高亮。
- 缓动：相机移动用 GSAP 'power3.inOut'，悬停抬升用 'power2.out'，开场落位用 'back.out(1.6)'；CSS 过渡用 cubic-bezier(0.22, 1, 0.36, 1)。
- 开场入场（每次加载仅一次）：房间组在 1.2s power3.out 内自 y -1.2 升至 0 且缩放 0.92→1；随后五个交互物件自 y +1.5 以 70ms 错峰、0.6s back.out(1.6) 弹落就位；浮层徽章 300ms 后淡入。
- 闲置生机：房间组 6s 正弦浮沉 y ±0.06；绿植叶片 3.4s 正弦摇曳 ±0.05 rad；40 颗微尘（drei Sparkles，size 2.5、speed 0.25、opacity 0.5，白天 #FFFFFF、夜间 #FFC873）缓慢漂浮；显示器光标每 530ms 闪烁；窗外白天飘过两朵白云（40s 循环），夜间 30 颗星点微闪。
- 悬停（仅指针设备）：物件组在 0.25s power2.out 内抬升 y +0.15，网格获 #FFFFFF 自发光 0.16（夜间 #FFC873 强度 0.22），光标变 pointer，物件上方 0.5 单位弹出 drei <Html> 标签（Fredoka 500 15px，180ms 淡入上浮 6px）。信箱旗上翻 70 度，吉他轻倾 3 度。
- 聚焦：GSAP 在 1.1s power3.inOut 内补间代理 { px, py, pz, tx, ty, tz, zoom }，每帧更新正交相机位置、注视点与缩放。面板在镜头移动 350ms 后自右侧滑入（桌面端 translateX(100%)→0，450ms）或自底部升起（移动端）。返回/关闭或 Escape 逆序退出：先关面板，再回全景。
- 昼夜切换：GSAP 在 0.9s power2.inOut 内补间单一 nightMix（0↔1），每帧通过 THREE.Color.lerpColors 插值材质颜色与光照强度，背景双层渐变交叉淡变。台灯灯泡自发光 0→2.5、点光源 0→18、串灯 0→1.8；界面开关滑块平移 24px 且日月图标旋转 90 度切换。
- 音乐播放：黑胶唱片以每 2.4s 旋转 360 度匀速转动，进度条实时推进，同时三枚奶油黄音符自音箱飘升并在 2.2s 内淡出，以 0.7s 错峰循环。
- prefers-reduced-motion：镜头与昼夜切换变为即时（时长 0），关闭开场、浮沉、摇曳、Sparkles、飘浮音符与唱片旋转，面板仅 120ms 透明度显现；悬停保留高亮与标签，取消抬升。

## 视觉与图像风格
首屏主角为高密度精致 3D 房间本身，无首屏照片。所有物件均用代码基础几何体（drei RoundedBox、方盒、圆柱、球体、THREE.ExtrudeGeometry）配哑光 meshStandardMaterial（roughness 0.85，metalness 0）与柔和阴影搭建。挂画、显示器屏幕与项目缩略图由 CanvasTexture 或内联 SVG 代码绘制为同色系抽象几何，无真实海报、专辑封面、Logo 或品牌标志。全站仅有的两张照片为「关于我」面板内 AI 生成的虚构主人半身人像与办公照，色调与房间的柔和蜜桃与薰衣草粉彩统一。

## 品牌语气
温暖、俏皮且精准：一座整洁的微缩玩具模型，配以真诚、具体的第一人称文案。句式简短、数字扎实，杜绝空洞热词。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/isometric-3d-room-portfolio · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
