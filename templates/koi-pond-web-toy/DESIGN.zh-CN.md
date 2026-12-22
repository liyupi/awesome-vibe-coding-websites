---
name: "锦鲤池网页小玩具"
name_en: "Koi Pond Web Toy"
colors:
  ink_teal: "#0E3B43"
  vermilion: "#F2542D"
  cream: "#F5EFE0"
  gold: "#E0B04A"
  deep_water: "#082A31"
  night_water: "#061C24"
  ink: "#10262B"
  pad_green: "#2E6F5E"
  pad_light: "#4C9A7A"
  stone: "#6F8480"
  bridge_wood: "#7A4A2E"
  blush: "#F6B8A8"
  ice: "#CFE6E4"
  amber: "#C98F3A"
typography:
  display_the_brand_title_season_names_timer_digits_the_session_complete_heading_weight_500_for_large_sizes_700_for_the_small_wordmark_a_mincho_serif_with_softened_ink_bled_corners: { family: "Shippori Mincho B1", weights: [500, 700] }
  text_tagline_gesture_hints_dock_labels_tooltips_buttons_labels_are_13px_weight_600_uppercase_letter_spacing_0_06em_the_tagline_is_17px_weight_400_line_height_1_45: { family: "Instrument Sans Variable", weights: [400, 500, 600] }
spacing: "无传统页面网格，场景铺满整个视口。界面元素遵循 8px 标尺，宽屏距边缘内缩 56px，竖屏内缩 20px，并叠加四边 env(safe-area-inset-*)。控制坞高 56px，内边距 6px，间距 4px。所有控件最小高度 44px；手机端单元格可窄至 36px 但保持 48px 高。场景尺寸采用统一比例单位 u = sqrt(viewportWidth × viewportHeight) / 1140（1440×900 下约 1px，390×844 下约 0.5px）。"
radius: "控制坞、按钮与提示框均为全胶囊形（999px）；卡片 20px；专注进度线平直端点。唯一界面阴影为控制坞与卡片下方的 0 12px 40px rgba(4, 22, 27, 0.35)；水面文字使用 text-shadow 0 1px 18px rgba(8, 42, 49, 0.55) 而不设底板。"
---

# 锦鲤池网页小玩具 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **墨青 Ink Teal** `#0E3B43` — 池水、页面背景及金/米白表面上的文字色。严格硬编码，必须铺满首屏主体。
- **朱红 Vermilion** `#F2542D` — 锦鲤鱼身与斑块、木桥边缘漆栏、灯笼边框、荷花花瓣尖端晕红。严格硬编码，绝不用于正文文字。
- **米白 Cream** `#F5EFE0` — 全部界面文字与图标、锦鲤体色与鱼鳍、花瓣、雪花、涟漪环与水光焦散。严格硬编码。
- **鎏金 Gold** `#E0B04A` — 银杏叶、金鳞锦鲤、灯笼与萤火虫微光、桥柱顶帽、专注按钮、激活开关标识与专注进度线。严格硬编码。
- **深水青 Deep Water** `#082A31` — 四角暗角、池底斑驳肌理、锦鲤投影、控制坞底层着色。
- **夜水蓝 Night Water** `#061C24` — 夜间模式水色与覆于全场景之上的夜色滤层。
- **墨黛 Ink** `#10262B` — 锦鲤眼睛、墨点斑纹与背脊线、桥板缝隙。
- **莲叶青 Pad Green** `#2E6F5E` — 睡莲叶底色与汀步石青苔，贴近水色色相以让四大核心色居于视觉主导。
- **嫩叶绿 Pad Light** `#4C9A7A` — 莲叶叶脉与春季新叶。
- **汀石灰 Stone** `#6F8480` — 汀步石本体，表面点缀 #8FA39D 浅色石斑。
- **桥木棕 Bridge Wood** `#7A4A2E` — 桥面木板，相邻木板明度交替增减 5%。
- **绯粉 Blush** `#F6B8A8` — 春日花瓣基部与夏荷花瓣尖端（米白与朱红调和色）。
- **薄冰青 Ice** `#CFE6E4` — 冬季低透明度冰片与莲叶霜边。
- **琥珀棕 Amber** `#C98F3A` — 较深色调的银杏叶与鱼食颗粒。

## 字体排版
- **展示字体：[BRAND] 大标题、季节名、计时器数字、专注完成标题。大字号字重 500，小标志字重 700，带柔和墨晕转角的明朝衬线体。** — Shippori Mincho B1（OFL），字重 500/700。请自托管字体文件。
- **正文字体：副标、手势提示、控制坞标签、提示框、按钮。标签 13px 字重 600 大写、字距 0.06em；副标 17px 字重 400、行高 1.45。** — Instrument Sans Variable（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：无传统页面网格，场景铺满整个视口。界面元素遵循 8px 标尺，宽屏距边缘内缩 56px，竖屏内缩 20px，并叠加四边 env(safe-area-inset-*)。控制坞高 56px，内边距 6px，间距 4px。所有控件最小高度 44px；手机端单元格可窄至 36px 但保持 48px 高。场景尺寸采用统一比例单位 u = sqrt(viewportWidth × viewportHeight) / 1140（1440×900 下约 1px，390×844 下约 0.5px）。
- 圆角：控制坞、按钮与提示框均为全胶囊形（999px）；卡片 20px；专注进度线平直端点。唯一界面阴影为控制坞与卡片下方的 0 12px 40px rgba(4, 22, 27, 0.35)；水面文字使用 text-shadow 0 1px 18px rgba(8, 42, 49, 0.55) 而不设底板。

## 动效语言
- 每次运动均有真实物理成因（水流、微风或鱼的游动意图）或明确状态变化。不做无意义循环，相邻元素绝不共享同一相位：所有周期与延迟均由带种子生成器抽取。
- 仅使用两种界面缓动曲线：柔缓出 cubic-bezier(0.22, 1, 0.36, 1) 用于元素显现，缓入缓出 cubic-bezier(0.65, 0, 0.35, 1) 用于状态交叉淡化。时长：悬停与显现 240ms，季节滑块 360ms，标题与专注淡化 600–900ms。
- 锦鲤遵循摆尾与滑行节律：摆尾 1.6–3.2s，随后滑行 0.8–1.6s，滑行时体波降至 35% 振幅且游速衰减五分之一。变速由时间常数 0.8s 的临界阻尼弹簧驱动，巡游转向角速度上限每秒 70 度，保证弧线转向。
- 涟漪在 2.6s 内按三次缓出扩大半径，不透明度按指数曲线衰减：初生迅疾明亮，尾声舒缓微弱。
- 季节切换为 2.4s 缓入缓出交错过渡；昼夜为 1.8s 缓入缓出；雨势 2.5s 渐起、4s 渐止。中途打断时从当前混合态衔接，严禁跳变。
- 模拟基于真实经过时间运行，单帧时间增量夹紧至 1/30s，标签页隐藏时暂停，并严格遵循减少动态效果规范。

## 视觉与图像风格
全部视觉均由代码绘制为平面手绘质感图形：纯色填充配一明一暗两层色调、柔和偏移投影，无描边、无照片贴图、无精灵图。纵深依靠分层营造（池底与焦散、锦鲤与阴影、水面植物与建筑、顶层涟漪与光影）。首屏视觉锚点即池塘本身：墨青水色上跃动朱红与鎏金，配以醒目米白大标题。

## 品牌语气
静谧、从容而克制，如同一幅活过来的水墨设色画。文案简短、低声且具象，不使用感叹号，不堆砌疗愈口号。

---
灵感来源：Code-drawn koi pond web toy with switchable seasons, night mode and a focus timer（作者 @ann_nnng） — https://www.24vids.com/video/never-seen-a-model-this-powerfulclaude-fable-5-just-helped-me-build-this-whole-p-tw-2072648308846370897
— VibeFather 原创提示词 · https://vibefather.ai/t/koi-pond-web-toy · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
