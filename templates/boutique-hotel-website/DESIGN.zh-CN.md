---
name: "精品酒店网站"
name_en: "Boutique Hotel Website"
colors:
  paper: "#F4EFE6"
  shell: "#EAE3D6"
  ink: "#1F2A30"
  slate: "#46565E"
  mist: "#8B979B"
  rule: "#D3CABB"
  rust: "#B5532E"
  rust_deep: "#8F3F21"
  sea: "#DCE4E3"
  night: "#172126"
  kelp: "#56634B"
typography:
  display_h1_desktop_88px_line_height_0_98_tracking_0_01em_mobile_48px_h2_desktop_56px_1_04_mobile_36px_h3_room_and_section_names_32px_1_1_pull_quotes_and_review_quotes_italic_400_30px_desktop_24px_mobile: { family: "Cormorant Garamond", weights: [400, 500, 600] }
  text_body_17px_1_65_mobile_16px_ui_15px_weight_500_buttons_15px_weight_600_small_caps_section_labels_12px_weight_600_uppercase_tracking_0_18em_in_rust: { family: "Hanken Grotesk", weights: [400, 500, 600] }
  mono_rates_sizes_in_the_spec_tables_opening_hours_distances_map_pin_numbers_and_the_booking_reference_code_14px_weight_400_500_tabular_figures: { family: "IBM Plex Mono", weights: [400, 500] }
spacing: "8px 基础网格。内容最大宽度 1240px，桌面端左右内边距 32px，移动端 20px；12 列网格，列间距 24px。区块上下内边距桌面端 128px / 移动端 80px。标题到正文间距 24px，正文到 CTA 间距 32px。相同背景色内的相邻区块以 1px Rule 细线分隔；标签位于标题上方 16px。"
radius: "整体方正且具杂志编辑感：照片 0px、卡片与表格容器 2px、输入框与日历日期格 2px、按钮 999px 胶囊形、筛选标签 999px 胶囊形、抽屉桌面端 0px 且移动端底部弹层顶部双角 16px。"
---

# 精品酒店网站 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **暖纸白 Paper** `#F4EFE6` — 页面主背景、滚动后页眉背景、抽屉与日历背景
- **贝壳沙 Shell** `#EAE3D6` — 交替区块背景（客房预览、优惠、常见问题）、输入框、日历选中区间填充
- **墨岩蓝 Ink** `#1F2A30` — 标题与正文文字、主描边按钮、日历选中起止日期填充
- **岩板灰 Slate** `#46565E` — 次要文字、图注、表格数值
- **晨雾灰 Mist** `#8B979B` — 弱化文字、禁用及不可订日历日期、占位符文字
- **细线棕 Rule** `#D3CABB` — 1px 细分割线、卡片边框、表格线、折叠面板分割线
- **铁锈红 Rust** `#B5532E` — 唯一强调色：主 CTA 填充、小型大写标签、地图酒店定位点、当前激活筛选标签、焦点描边环
- **深铁锈 Rust deep** `#8F3F21` — 主 CTA 悬停与按下状态
- **浅海蓝 Sea** `#DCE4E3` — SVG 地图中的海域填充与等深线底色
- **暗夜青 Night** `#172126` — 页脚背景、照片渐变遮罩（0–70% 不透明度）
- **海带绿 Kelp** `#56634B` — 房型选择器中的「可预订」状态圆点与文字

## 字体排版
- **展示字体：H1（桌面端 88px / 行高 0.98 / 字距 -0.01em，移动端 48px）、H2（桌面端 56px / 1.04，移动端 36px）、H3 房型与区块名（32px / 1.1）、摘录与住客引语（斜体 400，桌面端 30px / 移动端 24px）** — Cormorant Garamond（OFL），字重 400/500/600。请自托管字体文件。
- **正文字体：正文 17px / 1.65（移动端 16px）、界面文案 15px 字重 500、按钮 15px 字重 600、小型大写区块标签 12px 字重 600 全大写字距 0.18em（铁锈红）** — Hanken Grotesk（OFL），字重 400/500/600。请自托管字体文件。
- **等宽字体：房价、参数表尺寸、营业时间、距离、地图标注序号及预订参考编号，14px 字重 400/500，等宽数字** — IBM Plex Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：8px 基础网格。内容最大宽度 1240px，桌面端左右内边距 32px，移动端 20px；12 列网格，列间距 24px。区块上下内边距桌面端 128px / 移动端 80px。标题到正文间距 24px，正文到 CTA 间距 32px。相同背景色内的相邻区块以 1px Rule 细线分隔；标签位于标题上方 16px。
- 圆角：整体方正且具杂志编辑感：照片 0px、卡片与表格容器 2px、输入框与日历日期格 2px、按钮 999px 胶囊形、筛选标签 999px 胶囊形、抽屉桌面端 0px 且移动端底部弹层顶部双角 16px。

## 动效语言
- Reveal：区块内容进入视口 30% 时淡入上移一次（opacity 0 到 1，y 24px 到 0，时长 0.9s，缓动 [0.22, 1, 0.36, 1]），通过 motion 的 whileInView 配合 viewport { once: true, amount: 0.3 } 实现。卡片组子项交错延迟 0.08s。
- Hero 主图：加载时在 1.6s 内从 1.08 缩放至 1.0，缓动 [0.22, 1, 0.36, 1]；主标题与预订条分别在 0.3s 和 0.5s 后显现。
- PhotoBand：全出血照片置于 overflow-hidden 容器内；对容器使用 useScroll（offset ['start end','end start']），将进度 0 到 1 映射为图片缩放 1.12 到 1.0 及纵向位移 -4% 到 4%。
- Header：位于 Hero 上方时背景透明、文字为暖纸白；滚动超过 80px 后以 300ms 过渡为 Paper 背景、Ink 文字与 1px Rule 下边框。
- 图片卡片：悬停时照片在 600ms 内缩放至 1.04，「查看房型」链接的箭头向右偏移 4px。
- Accordion：高度与不透明度在 0.35s 内平滑过渡；加号图标旋转 45 度。
- BookingDrawer：桌面端在 50% 不透明度 Night 遮罩上方从右侧滑入（x 100% 到 0，0.45s）；移动端作为底部弹层向上滑入（y 100% 到 0）。支持按 Escape 键、点击遮罩或点击关闭按钮关闭；打开时锁定焦点并禁止页面滚动。
- Calendar：选中日期区间填充 Shell，起止日填充 Ink 并配 Paper 文字；选定入住日后悬停其他日期可实时预览区间。价格明细数字变动时以 0.2s 交叉淡变。
- prefers-reduced-motion：禁用所有位移缩放与滚动联动效果（使用 useReducedMotion），内容直接可见；抽屉无滑动直接出现。

## 视觉与图像风格
仅海岸与建筑部分使用实拍照片，其余视觉元素全部用代码绘制。海岸：五张公有领域 / CC0 协议的花岗岩悬崖、海蚀柱、潮池与海湾实拍照片（详见「素材」）。酒店室内：六张为本模板生成的风格统一室内摄影（三种房型、餐厅、早餐、酒吧），色调克制，以米白、橡木、岩板蓝与铁锈红为主。照片始终全出血或贴合网格列边缘，绝不加投影或圆角。图注采用 13px Slate 字体，位于图片下方 12px 处并带等宽序号（如「01」「02」）。严禁使用人物正面肖像作为主图。地图、文字标识徽记、favicon 与分割线均为 SVG。图标统一使用 Lucide 18px、描边 1.5、Slate 颜色。

## 品牌语气
克制、具体、温暖。使用简短的陈述句和确切的事实（面积、时间、距离、价格），以朴实克制的表达取代夸张最高级。绝不使用「奢华」「难忘」「静谧隐世」或「宝藏秘境」等陈词滥调。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/boutique-hotel-website · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
