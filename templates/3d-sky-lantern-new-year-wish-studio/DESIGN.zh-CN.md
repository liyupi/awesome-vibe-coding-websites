---
name: "3D 孔明灯新年祈愿放飞工坊"
name_en: "3D Sky Lantern New Year Wish Studio"
rounded: "full"
colors:
  warm_obsidian_valley: "#090C14"
  ink_wash_mist_slate: "#151B29"
  mulberry_paper_ivory: "#F4E6CC"
  amber_candlelight: "#F6A442"
  champagne_gold: "#ECC878"
  festive_vermilion_seal: "#C93B36"
  parchment_silk_text: "#F7F0E4"
  moonlit_silver_mist: "#A8B3C5"
typography:
  display_serif_for_brand_masthead_poetic_overlay_titles_and_2x_keepsake_poster_headings: { family: "Cormorant Garamond", weights: [500, 600, 700] }
  expressive_handwritten_script_rendered_onto_the_glowing_translucent_mulberry_paper_lantern_facets: { family: "Caveat", weights: [500, 600, 700] }
  clean_ui_sans_for_studio_controls_wish_editor_fields_breeze_sliders_and_mobile_sheet_actions: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  tabular_monospace_for_dynamic_live_midnight_countdown_released_lantern_counter_and_export_timer: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "全屏满幅 100vw x 100dvh 3D 月色山谷画布，桌面端外侧 HUD 留白 16px（390px 移动端 12px），顶栏高度 52px，右侧可收起暖黑曜石与桑皮纸工作室抽屉宽 372px，移动端可点控件触控区 >= 44px。"
radius: "磨砂 HUD 面板与桑皮纸手绘板卡片使用柔和有机 14px 圆角，机位与仪式操作胶囊使用 9999px 全圆胶囊，文本输入框与灯纸色卡使用 8px 圆角。"
---

# 3D 孔明灯新年祈愿放飞工坊 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **暖黑曜石幽谷** `#090C14` — 月夜天幕画布、河谷远景暗部与视口底层背景。
- **水墨雾霭板岩** `#151B29` — 半透明磨砂 HUD 胶囊、工作室抽屉表面与远山墨影层次。
- **桑皮暖纸象牙** `#F4E6CC` — 实体感桑皮纸手绘板底色、透光天灯宣纸高光与主展示字色。
- **琥珀烛火** `#F6A442` — 摇曳灯芯烛焰核心、次表面透纸暖光、萤火微光与江面烛影。
- **香槟鎏金** `#ECC878` — 精致细线描边、激活态机位/灯纸边框、月色勾边与书画微芒。
- **节庆朱砂印** `#C93B36` — 传统朱砂吉印色、绢红灯面与「点燃并放飞」主按钮温暖点睛。
- **绢帛暖白文字** `#F7F0E4` — 高对比度 HUD 正文排版、倒计时数字与表单标签。
- **月华银雾** `#A8B3C5` — 满足 WCAG AA 对比度的辅助遥测信息、风向提示与非激活态标签。

## 字体排版
- **品牌刊头、诗意浮层标题与 2x 纪念海报主标题展示衬线体** — Cormorant Garamond（OFL），字重 500/600/700。请自托管字体文件。
- **透映于发光桑皮纸天灯四面的手写书信花体** — Caveat（OFL），字重 500/600/700。请自托管字体文件。
- **工作室控件、心愿表单、风力滑块与移动端抽屉无衬线体** — Plus Jakarta Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **动态零点倒计时、已放飞天灯计数与录屏计时等宽字体** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：全屏满幅 100vw x 100dvh 3D 月色山谷画布，桌面端外侧 HUD 留白 16px（390px 移动端 12px），顶栏高度 52px，右侧可收起暖黑曜石与桑皮纸工作室抽屉宽 372px，移动端可点控件触控区 >= 44px。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 程序化 Three.js 山水河谷地形、自定义 GLSL 水面倒影与桑皮纸次表面透光着色器、交互式 Canvas2D 笔刷手绘纹理、实例化 300+ 天灯星群以及精致 Lucide/SVG 印章图腾——零外部媒体链接。

## 形状与圆角
- 圆角规范：磨砂 HUD 面板与桑皮纸手绘板卡片使用柔和有机 14px 圆角，机位与仪式操作胶囊使用 9999px 全圆胶囊，文本输入框与灯纸色卡使用 8px 圆角。（规范档位：`full`）

## 动效语言
- 真实热浮力缓升与卷曲噪声风场摇曳物理，引导刚点燃的天灯平滑汇入 300 余盏河谷星灯长河。
- 自定义 GLSL 烛火摇曳着色器（60fps 多谐波有机扰动），实时联动天灯内部次表面暖光与水面反光明暗。
- 在栈桥主景、跟随天灯（动态追随访客升空的天灯）、山谷全景与水镜低空四大镜头间采用 1.5s 柔和阻尼缓动过渡。
- 宁静 10 秒「预演零点」倒数结束瞬间，绽放 60 余盏金红天灯沿月色气流同步升空的盛景。
- 全面尊重 prefers-reduced-motion，收敛相机漂移、放缓风场扰动并将抽屉滑入替换为柔和透明度过渡。

## 品牌语气
东方诗意暗夜静谧：手作桑皮纸的温润触感、微摇烛火的琥珀柔光、水墨远山的空灵留白与从容优雅的仪式工艺。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/3d-sky-lantern-new-year-wish-studio · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
