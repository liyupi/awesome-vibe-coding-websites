---
name: "冲浪学校网站"
name_en: "Surf School Website"
colors:
  sand: "#F4EDE3"
  dune: "#E7DCCC"
  driftwood: "#B9A88F"
  faded_blue: "#8FB4C2"
  deep_tide: "#3E6474"
  ink: "#2E3438"
  fog: "#6E7A78"
  sunbleach: "#DFA95C"
typography:
  display_headlines_camp_names_coach_names_laid_back_slightly_quirky: { family: "Bricolage Grotesque", weights: [600, 700, 800] }
  text_body_copy_lists_form_labels: { family: "Archivo", weights: [400, 500, 600] }
  mono_forecast_readouts_small_uppercase_labels_prices: { family: "Space Mono", weights: [400, 700] }
spacing: "舒展从容：各区块垂直内边距桌面端 py-28（112px）/ 移动端 py-20（80px）；内容容器 max-w-6xl、px-6/px-10；卡片内边距 28px；以 1px 漂木灰细线撑起结构而非阴影。"
radius: "柔和而不圆钝：卡片与照片 12px，按钮与输入框 8px，仅极小标签使用 999px；不做更尖锐也不做纯正圆处理。"
---

# 冲浪学校网站 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **暖沙白** `#F4EDE3` — 全局页面底色；首屏照片底部以渐变融入此色。
- **沙丘米** `#E7DCCC` — 抬升表面：课程卡片、教练卡片、浪况格与页脚通栏。
- **漂木灰** `#B9A88F` — 细分割线、卡片边框与标线；悬停时加深。
- **褪色海蓝** `#8FB4C2` — 主褪色海洋强调色：链接、选中标签、浪弧、预报高亮与地图海域。
- **深潮蓝** `#3E6474` — 强强调色：主按钮、课程卡片标题与地图图钉描边。
- **海墨灰** `#2E3438` — 主文字色——带微蓝底调的柔和近黑，绝不使用纯 #000。
- **海雾灰** `#6E7A78` — 次要文字色：导语、元信息行、图片说明与示例数据标注。
- **日晒金** `#DFA95C` — 唯一的暖色点睛：地图图钉填充、下划线强调与潮汐圆点——克制使用。

## 字体排版
- **展示字体 — 标题、营地名、教练名（松弛略带俏皮）** — Bricolage Grotesque（OFL），字重 600/700/800。请自托管字体文件。
- **正文字体 — 正文、列表、表单标签** — Archivo（OFL），字重 400/500/600。请自托管字体文件。
- **等宽字体 — 浪况读数、小号大写标签、价格** — Space Mono（OFL），字重 400/700。请自托管字体文件。

## 间距与圆角
- 间距：舒展从容：各区块垂直内边距桌面端 py-28（112px）/ 移动端 py-20（80px）；内容容器 max-w-6xl、px-6/px-10；卡片内边距 28px；以 1px 漂木灰细线撑起结构而非阴影。
- 圆角：柔和而不圆钝：卡片与照片 12px，按钮与输入框 8px，仅极小标签使用 999px；不做更尖锐也不做纯正圆处理。

## 动效语言
- 入场显现：区块与卡片通过 Motion whileInView 淡入上浮（y 20→0，600ms ease-out，80ms 交错，仅触发一次）。
- 首屏：海浪照片加载时 3s 从 1.05→1 缩放并以 0.1 系数随滚动视差；标题在照片落定后 120ms 浮起；底部暖沙渐变保持静止以自然融于页面。
- 浪况条：每条浪弧在 4s ease-in-out 循环中轻柔起伏（translateY ±3px），各格交错 200ms；风向箭头在显现时于 400ms 内从 0° 旋转至目标角度。
- 卡片与列表行悬停上浮 2px，并将漂木灰细线加深为褪色海蓝（200ms）；标签填充沙丘米，文字切换为 Space Mono 700。
- 海滩地图图钉在区块进入视野时弹性弹出（scale 0→1，300ms spring）；地图底图保持静止。
- 胶片颗粒叠层永不移动——它是贯穿整页的恒定底纹。
- prefers-reduced-motion 下关闭视差、加载缩放与所有循环动画；入场显现降级为纯 200ms 透明度淡入；悬停仅保留色彩变化。

## 视觉与图像风格
同一卷胶片的质感：日晒褪色彩色负片 35mm 摄影——泛白海蓝与暖沙中性色调、清晰温暖的胶片颗粒、柔和朦胧高光、微微提亮的暗部。画面为空旷海浪、立在沙滩上的冲浪板，人物仅以远景小人或背影入镜且不可辨识面部。画面中无任何文字、Logo 或可辨识的真实浪点与地标。六张照片由 VibeFather 生成并下载至 public/images，全站暖色颗粒叠层同样覆于其上。

## 品牌语气
松弛温暖且带着冷幽默；短句如同眯眼望着烈日脱口而出；专业实力通过具体细节展现，而非堆砌形容词。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/surf-school-website · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
