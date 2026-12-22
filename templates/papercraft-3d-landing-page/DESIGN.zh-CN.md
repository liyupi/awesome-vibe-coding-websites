---
name: "纸艺 3D 落地页"
name_en: "Papercraft 3D Landing Page"
colors:
  paper_white: "#F6F1E7"
  terracotta: "#D9653B"
  sage: "#8FA98A"
  ink_navy: "#1F2A44"
  sunshine: "#F2C14E"
  terracotta_deep: "#B24E2A"
  sage_deep: "#6F8C6B"
  navy_deep: "#141C30"
  navy_lift: "#2C3B5E"
  sunshine_pale: "#F8DC8F"
  paper_shade: "#E4DCCB"
typography:
  display_hero_headline_section_headings_prices_the_wordmark_fraunces_variable_with_font_variation_settings_opsz_144_soft_100_wonk_1_so_the_letters_look_cut_from_soft_paper_hero_h1_weight_700_clamp_44px_6_2vw_96px_line_height_0_95_letter_spacing_0_02em_section_h2_weight_650_clamp_32px_3_6vw_52px_line_height_1_02_italic_is_used_for_one_emphasised_word_per_heading_fallback_stack_georgia_serif: { family: "Fraunces Variable", weights: [500, 650, 700] }
  text_body_copy_17px_1_55_16px_on_phones_labels_and_buttons_15px_weight_650_small_caps_labels_12px_weight_700_with_0_12em_letter_spacing_in_uppercase_fallback_stack_system_ui_sans_serif: { family: "Figtree Variable", weights: [400, 500, 650, 700] }
  handwriting_the_sample_letters_24px_1_35_stamp_names_the_clock_chip_in_the_header_and_margin_notes_never_used_for_body_copy_or_anything_under_18px: { family: "Caveat Variable", weights: [500, 700] }
spacing: "以 8px 为基础单位。桌面端内容栏宽 560px（定价区块为 min(920px, 64vw)），距左或右视口边缘 6vw，让场景另一侧留白供纸飞机悬停与飞越。卡片内边距 28px（手机端 20px），间距 20px。每个站点区块由留空飞行间隔（桌面端 70vh、手机端 50vh）紧接内容面板（min-height: 100vh，桌面端垂直居中，手机端自然高度配 16px 左右留白）构成。顶栏纸带高 60px（手机端 52px）。"
radius: "纸张自带棱角：卡片、便笺、输入框与按钮圆角 2px。每张卡片与主按钮右上角设 22px 折角（clip-path 翻页折耳，内侧呈深陶土或鼠尾草绿）。邮票四周使用 radial-gradient 遮罩制作齿孔。仅时钟徽章、音效开关与邮戳为正圆。阴影一律采用硬偏移无模糊：卡片 6px 8px 0 rgba(31,42,68,0.18)，按钮与邮票 3px 4px 0。"
---

# 纸艺 3D 落地页 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **纸白** `#F6F1E7` — 纸张基底色：房屋墙面、太阳与月亮圆盘、云朵、纸飞机外侧，以及所有 HTML 卡片、便笺与顶栏纸带。绝不作为空旷页面或首屏背景使用。
- **陶土红** `#D9653B` — 屋顶、黄金时刻的远山脊、遮阳篷条纹、拱桥、灯塔条纹、承载信封、卡片折角以及主标题下的手绘波浪线。作为文字使用时，仅限在纸白底上且字号不小于 24px。
- **鼠尾草绿** `#8FA98A` — 丘陵、树木、芦苇、日出天空、信纸横线、次级标签与柔和边框。
- **墨海军蓝** `#1F2A44` — 全部正文与标题文字、房门、夜空、河海水面、硬边投影（18% 不透明度）以及焦点外框。
- **暖阳黄** `#F2C14E` — 黄金时刻天空、点亮的窗户、灯塔灯室、三角彩旗、主按钮填充（配墨海军蓝文字）以及推荐定价方案的缎带标签。
- **深陶土** `#B24E2A` — 辅助色阶：屋顶与拱桥的背光面、翻起折角的内侧。
- **深鼠尾草** `#6F8C6B` — 辅助色阶：远景山丘、圆锥松树、前景草丛。
- **深海军蓝** `#141C30` — 辅助色阶：夜空顶部与夜晚最靠近镜头的近景框。
- **亮海军蓝** `#2C3B5E` — 辅助色阶：第二层水带与夜晚地平线。
- **浅暖阳** `#F8DC8F` — 辅助色阶：太阳外围光晕环、云朵底部阴影、正午地平线。
- **纸影灰** `#E4DCCB` — 辅助色阶：纸质卡片的 1px 边缘线、展开便笺的背光半页、邮票齿孔阴影。

## 字体排版
- **展示标题：首屏主标题、区块标题、价格数字、品牌文字标识。Fraunces Variable 设置 font-variation-settings 'opsz' 144, 'SOFT' 100, 'WONK' 1，呈现剪纸般的柔和字形。首屏 h1 字重 700、clamp(44px, 6.2vw, 96px)、行高 0.95、字距 -0.02em；区块 h2 字重 650、clamp(32px, 3.6vw, 52px)、行高 1.02；每句标题用斜体强调一个关键词。回退栈：Georgia, serif。** — Fraunces Variable（OFL），字重 500/650/700。请自托管字体文件。
- **正文与界面：正文 17px/1.55（手机端 16px），标签与按钮 15px 字重 650，小型大写标签 12px 字重 700、字距 0.12em 全大写。回退栈：system-ui, sans-serif。** — Figtree Variable（OFL），字重 400/500/650/700。请自托管字体文件。
- **手写体：示例信件（24px/1.35）、邮票名称、顶栏时钟徽章与页边批注。绝不用于正文或小于 18px 的文字。** — Caveat Variable（OFL），字重 500/700。请自托管字体文件。

## 间距与圆角
- 间距：以 8px 为基础单位。桌面端内容栏宽 560px（定价区块为 min(920px, 64vw)），距左或右视口边缘 6vw，让场景另一侧留白供纸飞机悬停与飞越。卡片内边距 28px（手机端 20px），间距 20px。每个站点区块由留空飞行间隔（桌面端 70vh、手机端 50vh）紧接内容面板（min-height: 100vh，桌面端垂直居中，手机端自然高度配 16px 左右留白）构成。顶栏纸带高 60px（手机端 52px）。
- 圆角：纸张自带棱角：卡片、便笺、输入框与按钮圆角 2px。每张卡片与主按钮右上角设 22px 折角（clip-path 翻页折耳，内侧呈深陶土或鼠尾草绿）。邮票四周使用 radial-gradient 遮罩制作齿孔。仅时钟徽章、音效开关与邮戳为正圆。阴影一律采用硬偏移无模糊：卡片 6px 8px 0 rgba(31,42,68,0.18)，按钮与邮票 3px 4px 0。

## 动效语言
- 首次绘制：首屏海报直接内联在 HTML 中，首帧即呈现完整小镇。WebGL 画布绘出首帧后以 400ms 线性 opacity 淡入覆盖海报，首帧须在导航开始 2 秒内完成；首帧前仅构建小镇，其余五站在空闲分片中逐个构建。无任何加载器、转圈、进度条或开始按钮。
- 折纸开场在首个 WebGL 帧后 400ms 启动，以 2.4s 的单一 GSAP 时间轴完成六个节拍：抬起 300ms power2.out；左顶角 320ms power2.inOut；右顶角 320ms power2.inOut（晚 120ms 启动）；双肩同时折入 420ms power2.inOut；塞入承载物 280ms power1.out；合拢中脊 380ms power3.inOut；展开双翼 360ms back.out(1.6)。随后 700ms power3.out 滑翔退回飞行航道。每次加载仅播放一次；期间触发滚动、滚轮、触摸或按键时将 timeScale 提至 5，在半秒内完成。
- 滚动驱动飞行：五段航程各自绑定 ScrollTrigger，scrub 0.8（0.8s 追随），经由 power2.inOut 映射路径参数，实现出站缓加速、中段极速、进站缓减速。向上滚动沿原路倒飞。
- 相机与纸飞机采用帧率无关阻尼追随：value += (target - value) * (1 - exp(-6 * dt))。纸飞机转弯时按路径曲率侧倾，滚转上限 28 度，俯仰贴合路径切线。
- 到站展开：航段达 92% 时纸飞机在 600ms power2.out 内抬头 8 度后回平，同时卡片在 900px 透视下绕顶边自 rotateX(-88deg) 展开至平整（620ms cubic-bezier(0.22, 1, 0.36, 1)，错峰 90ms）。离场时在 240ms ease-in 内淡出并上浮 12px。触发式播放，回滚倒放。
- 停靠悬停：纸飞机在站点待机时以 2.4s sine.inOut 往复上下浮沉 0.12 单位、3.1s 周期轻倾 2.5 度，并叠加与滚动绑定的 8% 下一航段漂移，确保阅读时画面不僵死。
- 风场律动：彩旗、旗帜、芦苇、炊烟与风车朝前进方向绕根部摆动 2 度（3.2–4.8s 正弦循环），始终顺航线吹拂。波浪以 4s 正弦循环横移 0.3 单位。其余物件不自行运动，无漂浮粒子或自转道具。
- 光标视差（仅精确指针设备）：相机朝指针水平最多偏移 0.5 单位、垂直 0.3 单位，以速率 3.5 阻尼平滑跟随，令各深度纸层错动。
- 天色过渡：三层天空纸片、景物色偏与日月位置随路径参数在六个站点关键帧间线性插值，无独立计时。
- 界面微交互：按钮在 160ms ease-out 内上浮 2px、硬阴影由 3px 4px 增至 5px 6px，按下 80ms 下沉 2px。邮票自 8 度倾角与 1.08 缩放落位（420ms cubic-bezier(0.34, 1.56, 0.64, 1)，错峰 45ms）。切换计费周期时价格数字绕 X 轴翻转（300ms cubic-bezier(0.22, 1, 0.36, 1)）。顶栏纸飞机标记在 500ms power2.out 内滑向当前站点。
- prefers-reduced-motion：不渲染 WebGL、无滚动擦洗、无折纸动画；页面呈现插画海报，面板仅以 200ms 透明度渐变淡入。

## 视觉与图像风格
纯代码绘制的黄金时刻剪纸立体模型。每重地貌由不同景深的平面剪纸轮廓叠合，顶缘呈扇贝波纹或柔和波浪；建筑、纸飞机、拱桥、小船与灯塔由平直折面拼折而成。共享纸张着色器赋予表面约 3% 明度浮动的细纤维颗粒、顶切边极细纸白高光、折痕处一暗一明双线，以及下部吸收前方纸片至多 18% 色彩的暖反光。投影采用墨海军蓝 18% 不透明度的硬偏移副本，无阴影贴图、高光、金属、玻璃、泛光或景深模糊。HTML 卡片沿用纸白颗粒（6% 不透明度内联 SVG turbulence 滤镜）、1px 纸影灰描边、硬偏移阴影与一处折角；邮票、邮戳、折纸飞机徽章与 favicon 均为同套五色手绘扁平 SVG。

## 品牌语气
温暖、从容、具体。短句为主，用词朴实，带着一点关于等待的冷幽默。绝不刻意卖萌，也不讲技术黑话：不要提及 3D、着色器或页面的制作方式。

---
灵感来源：Folded-paper 3D scroll journey landing page for a slow-mail pen-pal app（作者 @thatxliner） — https://news.ycombinator.com/item?id=48548167
— VibeFather 原创提示词 · https://vibefather.ai/t/papercraft-3d-landing-page · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
