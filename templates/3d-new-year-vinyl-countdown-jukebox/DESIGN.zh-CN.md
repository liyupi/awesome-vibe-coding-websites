---
name: "3D 新年黑胶倒计时点唱机"
name_en: "3D New Year Vinyl Countdown Jukebox"
rounded: "full"
colors:
  warm_linen_paper: "#F5EFE4"
  toasted_cream_vellum: "#EAE0CF"
  oiled_american_walnut: "#4A2B18"
  espresso_mahogany_ink: "#211510"
  brushed_champagne_brass: "#C89B49"
  luminous_amber_glow: "#E6B85C"
  burgundy_wax_velvet: "#8E2B2A"
  warm_umber_slate: "#625144"
typography:
  warm_mid_century_optical_serif_for_brand_emblem_lp_sleeve_headlines_dedication_titles_and_2x_cover_artwork: { family: "Fraunces", weights: [500, 600, 700] }
  expressive_personal_handwriting_for_sender_signatures_and_heartfelt_lp_sleeve_dedications: { family: "Caveat", weights: [500, 600, 700] }
  crisp_modernist_sans_for_console_buttons_track_switcher_pills_atelier_form_inputs_and_mobile_sheets: { family: "DM Sans", weights: [400, 500, 600, 700] }
  tabular_monospace_for_dynamic_midnight_countdown_numerals_33_rpm_speed_indicator_track_time_and_webm_timer: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "全屏 100vw x 100dvh 暖光亚麻 3D 唱机与斜倚唱片封套舞台，桌面端 HUD 外边距 16px（390px 移动端 12px），顶部 52px 奶油羊皮纸悬浮栏，底部居中点唱机控制坞，右侧 380px 可折叠封套工坊抽屉，移动端触控目标 >= 44px。"
radius: "HUD 悬浮胶囊、题献卡与工坊抽屉采用 14px 暖纸编辑圆角；曲目选择与镜头切换胶囊采用 9999px 拉丝黄铜细边圆角；封套艺术预览与黑胶色片采用 8px 利落圆角。"
---

# 3D 新年黑胶倒计时点唱机 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **暖亚麻纸** `#F5EFE4` — 沐浴暖光的试听室主画布背景、棉纸唱片封套底材与温暖纸感表面。
- **烘焙奶油羊皮纸** `#EAE0CF` — 半透明暖纸 HUD 导航栏、可折叠封套工坊抽屉底面与触感控制台边框。
- **油润胡桃木** `#4A2B18` — 雕塑感中世纪唱机底座、斜倚唱片画架与温润木质器物层次。
- **深焙红木墨** `#211510` — 高对比度主衬线标题、倒计时数字与清晰界面正文（在暖亚麻纸上满足 WCAG AAA 对比度）。
- **拉丝香槟黄铜** `#C89B49` — S 形机械唱臂、配重转盘外缘、精密拨杆开关、激活边框与封套烫金压印。
- **温润琥珀光晕** `#E6B85C` — 3D 实时均衡器光环、电子管暖光灯罩、香槟大理石纹黑胶脉络与庆典金箔星点。
- **酒红封蜡天鹅绒** `#8E2B2A` — 黑胶中心碟标徽印、红宝石唱针高光、激活曲目指示灯与午夜旋转主强调色。
- **暖褐岩灰** `#625144` — 次级状态读数、曲目速度标注与辅助说明文字，在奶油纸面上保持 >= 5.5:1 的 WCAG AA 可读性。

## 字体排版
- **中世纪现代光学衬线展示体，用于品牌徽标、黑胶封套标题、题献卡主标题与 2x 封面艺术字** — Fraunces（OFL），字重 500/600/700。请自托管字体文件。
- **表现力个人手写体，用于送礼人签名与真挚黑胶封套题献寄语** — Caveat（OFL），字重 500/600/700。请自托管字体文件。
- **利落现代无衬线体，用于控制台按钮、曲目切换胶囊、工坊表单输入与移动端抽屉** — DM Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **等宽数据字体，用于动态午夜倒计时数字、33⅓ RPM 转速指示、音轨时长与 WebM 录制计时** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：全屏 100vw x 100dvh 暖光亚麻 3D 唱机与斜倚唱片封套舞台，桌面端 HUD 外边距 16px（390px 移动端 12px），顶部 52px 奶油羊皮纸悬浮栏，底部居中点唱机控制坞，右侧 380px 可折叠封套工坊抽屉，移动端触控目标 >= 44px。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 程序化 Three.js 油润胡桃木唱机、拉丝黄铜唱臂、带自定义径向高光着色器的大理石黑胶微纹贴图、实时 Canvas2D 中心碟标与斜倚中世纪黑胶封套画作、实时发光均衡器光环与 Lucide 图标 —— 零外部媒体链接。

## 形状与圆角
- 圆角规范：HUD 悬浮胶囊、题献卡与工坊抽屉采用 14px 暖纸编辑圆角；曲目选择与镜头切换胶囊采用 9999px 拉丝黄铜细边圆角；封套艺术预览与黑胶色片采用 8px 利落圆角。（规范档位：`full`）

## 动效语言
- 机械黄铜唱臂编排：0.85s 平滑从臂托旋至所选黑胶音轨带，伴随红宝石唱针垂直落轨与清脆机械咔嗒反馈。
- 香槟大理石纹黑胶持续以 33⅓ RPM 恒速旋转，具备真实启停惯性过渡与微纹径向各向异性高光流转。
- 悬浮于黄铜转盘外圈的 3D 发光均衡器光环实时响应 Web Audio FFT 频段，在低音节拍下温润脉动扩散（静音或待机时切换为柔和琥珀呼吸光）。
- 5 秒午夜旋转倒数仪式编排，联动唱臂落针、香槟金与酒红纸箔碎屑飘散、光环绽放与题献典藏卡滑入。
- 1.1s 阻尼镜头平滑切换于唱机全景、唱针微距、封套特写与俯视旋转四个视角；遵循 prefers-reduced-motion 柔化纸箔飘动与过渡速度。

## 品牌语气
温暖的中世纪模拟奢华感：沐浴暖光的奶油棉纸、油润胡桃木器物工艺、拉丝香槟黄铜、温润电子管琥珀光晕、惬意黑胶底噪与真挚亲密的新年心意。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/3d-new-year-vinyl-countdown-jukebox · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
