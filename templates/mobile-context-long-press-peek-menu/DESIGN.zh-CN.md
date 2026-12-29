---
name: "移动端长按浮起预览上下文菜单"
name_en: "Mobile Context Long-Press Peek Menu"
rounded: "full"
colors:
  obsidian_studio_canvas: "#090B10"
  precision_card_charcoal: "#10131B"
  smoked_glass_sheet: "#171C28"
  specular_rim_hairline: "#273044"
  luminous_snow_text: "#F8FAFC"
  slate_steel_muted: "#94A3B8"
  precision_cyan_accent: "#38BDF8"
  indigo_prism_glow: "#818CF8"
  verified_emerald: "#34D399"
  destructive_rose: "#FB7185"
typography:
  library_heading_lifted_media_title_and_context_sheet_action_labels: { family: "Plus Jakarta Sans Variable", weights: [500, 600, 700] }
  collection_subtitles_toast_feedback_copy_and_stage_drawer_controls: { family: "Inter Variable", weights: [400, 500, 600] }
  media_format_specs_durations_file_sizes_hold_ms_counters_and_tsx_css_code_snippets: { family: "JetBrains Mono Variable", weights: [400, 500, 600] }
spacing: "全视口居中零装饰曜黑工作室舞台（390px 移动端为 min-h-[100dvh] w-full flex items-center justify-center px-4 py-6，1440px 桌面端为 p-8），严格 0px 水平溢出。居中精密暗色工作区卡片限宽 w-full max-w-[392px] h-[640px] max-h-[82dvh] relative overflow-hidden，配 20px 内边距、12px 间距 2x2 媒体磁贴网格，抬升预览卡片居中悬浮于 256px 宽半透明分组操作单正上方，所有操作行均保证不小于 44px 触控高度。"
radius: "工作区容器 28px（rounded-[28px]），媒体磁贴 18px（rounded-[18px]），抬升预览磁贴 22px（rounded-[22px]），半透明操作单分组 18px（rounded-[18px]），悬浮轻提示全胶囊（9999px），角落 Controls/Code 胶囊全胶囊（9999px）。"
---

# 移动端长按浮起预览上下文菜单 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **曜黑工作室底** `#090B10` — 纯净深邃的零装饰暗色工作室画布，利落衬托居中移动媒体工作区
- **精密碳黑卡面** `#10131B` — 抬升暗色模式移动工作区容器底色，配细腻 1px 玻璃外框
- **烟熏磨砂浮单** `#171C28` — 半透明分组上下文操作单表面（rgba(23,28,40,0.82) 配 backdrop-blur-2xl）与顶部内镜面高光
- **镜面细钢描边** `#273044` — 媒体磁贴、分组菜单分隔线与抬升聚焦光环的 1px 精密边框
- **莹雪高光文字** `#F8FAFC` — 媒体文件名、上下文操作标题与 WCAG AAA 高对比正文
- **静谧冷钢灰** `#94A3B8` — 等宽技术规格、素材时长、未激活操作图标与轻提示文案
- **精密冰青强调** `#38BDF8` — 抬升磁贴触感波纹脉冲、置顶激活徽章、长按进度圆环与焦点高亮色
- **棱镜靛蓝流光** `#818CF8` — 暗色工作室 SVG 媒体封面的次级光学折射色调与悬停微光
- **校验翡翠绿** `#34D399` — 分享链接已复制 / 已复制副本 / 已恢复轻提示圆点与归档状态标识
- **警示玫瑰红** `#FB7185` — 独立分隔的删除操作文字、猩红图标色与危险操作悬停柔晕

## 字体排版
- **媒体库标题、抬升媒体名称与上下文操作单标签** — Plus Jakarta Sans Variable（OFL），字重 500/600/700。请自托管字体文件。
- **合集副标题、轻提示反馈文案与舞台抽屉控件** — Inter Variable（OFL），字重 400/500/600。请自托管字体文件。
- **媒体格式规格、时长、文件体积、长按毫秒计数与 TSX/CSS 代码片段** — JetBrains Mono Variable（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：全视口居中零装饰曜黑工作室舞台（390px 移动端为 min-h-[100dvh] w-full flex items-center justify-center px-4 py-6，1440px 桌面端为 p-8），严格 0px 水平溢出。居中精密暗色工作区卡片限宽 w-full max-w-[392px] h-[640px] max-h-[82dvh] relative overflow-hidden，配 20px 内边距、12px 间距 2x2 媒体磁贴网格，抬升预览卡片居中悬浮于 256px 宽半透明分组操作单正上方，所有操作行均保证不小于 44px 触控高度。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码绘制的 4 幅流光暗色工作室程序化 SVG 媒体磁贴封面（1：夜幕地平线——深暮青蓝/靛蓝电影级光波画幅；2：棱镜焦散——曜黑基底上的虹彩玻璃折射弧线；3：独石脉冲——建筑感冷灰光束几何与微弱琥珀地平线光缝；4：丝绒合成器——靛蓝与翡翠绿谐波示波光曲线），配精致播放/波形微徽章，零外部位图照片或链接。

## 形状与圆角
- 圆角规范：工作区容器 28px（rounded-[28px]），媒体磁贴 18px（rounded-[18px]），抬升预览磁贴 22px（rounded-[22px]），半透明操作单分组 18px（rounded-[18px]），悬浮轻提示全胶囊（9999px），角落 Controls/Code 胶囊全胶囊（9999px）。（规范档位：`full`）

## 动效语言
- 按住任意媒体磁贴时，卡片轻柔压缩（scale: 0.96）并在角落圆点周缘扫出利落 2px 精密冰青长按进度环；跨过长按阈值（默认 350ms）或单点轻触预览时，卡片经由弹簧平滑浮起（scale: 1.045，stiffness 460、damping 32），同时向外扩散并在 420ms 内消隐同心光学触感脉冲环
- 开启预览菜单时在 220ms 内同步淡入暗色磨砂遮罩（backdrop-blur-md bg-[#090B10]/70）并将底层 2x2 媒体网格微微后退缩放（scale: 0.965）
- 半透明烟熏玻璃分组操作单以顶部为原点自抬升卡片正下方弹性弹出（origin-top，初始 scale: 0.92, y: -10, opacity: 0 -> scale: 1, y: 0, opacity: 1，stiffness 520、damping 34），伴随 24ms 错峰行淡入
- 点击置顶、分享、复制副本、归档或删除时，触发 140ms 触感高亮闪烁并顺滑收起预览浮层回归网格，实时更新网格状态（显示冰青置顶标、新增副本磁贴、归档降明或流畅移除）并在工作区内浮出紧凑暗色玻璃确认/撤销轻提示
- 所有弹簧抬升、触感波纹环与背景模糊过渡均严格遵循 prefers-reduced-motion: reduce，降级为干净即时切换

## 品牌语气
深邃曜黑玻璃质感、精密暗色 SaaS 工艺、利落镜面边缘高光、物理弹簧抬升与克制细腻的触感反馈。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/mobile-context-long-press-peek-menu · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
