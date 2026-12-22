---
name: "家具商店产品目录"
name_en: "Furniture Store Catalog"
colors:
  gallery_white: "#FAF8F4"
  linen: "#F0EBE0"
  card: "#FFFFFF"
  walnut: "#5B4231"
  walnut_deep: "#402E21"
  walnut_mist: "#EAE1D5"
  ink: "#2C2925"
  slate_gray: "#6B655B"
  slate_blue: "#4A6B7C"
  rule: "#E2DBCC"
  good: "#5E7D4E"
typography:
  display_h1_h2_h3_product_names_prices_the_wordmark_zilla_slab_workshop_serif: { family: "Zilla Slab", weights: [400, 600] }
  text_and_ui_body_eyebrows_buttons_forms_captions_dimension_labels_tabular_numerals_for_dimensions_and_prices: { family: "Archivo", weights: [400, 500, 600] }
spacing: "8px 基础单位。容器最大宽度 1240px 居中，左右内边距桌面端 48px、平板 32px、640px 以下 20px。12 列网格，列间距 24px。区块上下内边距桌面端 100px、1024px 以下缩至 76%、640px 以下 60px。字阶：H1 clamp(42px, 6.2vw, 78px) Zilla 600，行高 1.05；H2 clamp(28px, 3.8vw, 44px) Zilla 600；商品名称 Zilla 600 22px；价格 Zilla 600 24px 胡桃棕等宽数字；导语 Archivo 400 17.5px / 1.65 墨炭 88%；正文 15.5px / 1.7（最大宽度 62ch）；眉标 Archivo 600 12px 全大写字距 0.16em 岩板灰；图注 13px 岩板灰。按钮高度 50px，Archivo 600 14px，主按钮胡桃棕配卡片白文字，次按钮 1px 墨炭边框。输入框高度 50px，1px 细线灰边框、卡片白底色、聚焦胡桃棕边框。全局焦点环：2px 胡桃棕轮廓加 3px 偏移。"
radius: "卡片、按钮、输入框、标签与照片均为 6px；仅胶囊徽章、筛选标签与购物袋角标使用 999px。"
---

# 家具商店产品目录 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **画廊白** `#FAF8F4` — 两个页面的整体背景色。
- **亚麻浅米** `#F0EBE0` — 交替区块背景（工艺条、门店定位）、筛选标签与悬停填充。
- **卡片白** `#FFFFFF` — 商品卡片、购物袋抽屉与色板面板。
- **胡桃棕** `#5B4231` — 主色：标题强调、主按钮、选中标签与焦点环。
- **深胡桃** `#402E21` — 悬停与按压态、页脚背景。
- **胡桃雾** `#EAE1D5` — 选中标签底色、图标底槽与尺寸图木材填充基色。
- **墨炭** `#2C2925` — 标题与正文文字色、图标色。
- **岩板灰** `#6B655B` — 次要文字、图注、眉标与尺寸标注。
- **岩板蓝** `#4A6B7C` — 唯一的冷色调点缀：尺寸箭头与标注、色板选中外环、购物袋角标及额外 focus-visible 强调。
- **细线灰** `#E2DBCC` — 1px 分隔线、卡片边框、输入框边框与网格线。
- **现货绿** `#5E7D4E` — 现货勾选标志、购物袋确认提示及展厅营业中圆点。

## 字体排版
- **展示标题：H1、H2、H3、商品名称、价格、字标 — Zilla Slab，工坊风粗衬线体** — Zilla Slab（OFL），字重 400/600。请自托管字体文件。
- **正文与界面：正文、眉标、按钮、表单、图注、尺寸标注；尺寸与价格采用等宽数字** — Archivo（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：8px 基础单位。容器最大宽度 1240px 居中，左右内边距桌面端 48px、平板 32px、640px 以下 20px。12 列网格，列间距 24px。区块上下内边距桌面端 100px、1024px 以下缩至 76%、640px 以下 60px。字阶：H1 clamp(42px, 6.2vw, 78px) Zilla 600，行高 1.05；H2 clamp(28px, 3.8vw, 44px) Zilla 600；商品名称 Zilla 600 22px；价格 Zilla 600 24px 胡桃棕等宽数字；导语 Archivo 400 17.5px / 1.65 墨炭 88%；正文 15.5px / 1.7（最大宽度 62ch）；眉标 Archivo 600 12px 全大写字距 0.16em 岩板灰；图注 13px 岩板灰。按钮高度 50px，Archivo 600 14px，主按钮胡桃棕配卡片白文字，次按钮 1px 墨炭边框。输入框高度 50px，1px 细线灰边框、卡片白底色、聚焦胡桃棕边框。全局焦点环：2px 胡桃棕轮廓加 3px 偏移。
- 圆角：卡片、按钮、输入框、标签与照片均为 6px；仅胶囊徽章、筛选标签与购物袋角标使用 999px。

## 动效语言
- 缓动曲线：--ease-out cubic-bezier(0.22, 0.61, 0.36, 1) 用于入场显现与图库淡切；--ease-io cubic-bezier(0.65, 0, 0.35, 1) 用于抽屉与色板切换，工坊般沉稳。
- 入场显现：被 <Reveal> 包裹的区块从 opacity 0、translateY(12px) 起步，进入视口 15% 时以 750ms --ease-out 落位（Motion whileInView，viewport once），同级元素错峰 70ms。
- 首屏：房间实景图在 2200ms 内从 1.03 缩至 1.0；H1 上浮显现；眉标下方尺寸线装饰一次性绘制完成。
- 网格筛选：卡片使用 Motion layout popLayout（退场 200ms / 平移 380ms）；实时计数淡切；空状态提示「该组合下暂无家具——目录每季度更新。」
- 商品卡片：悬停上移 3px，材质标签填充切换为胡桃棕。
- 商品图库：缩略图切换主图时采用 240ms 交叉淡入淡出。
- DimensionsDiagram：进入视口时以 stroke-dashoffset 绘制立面轮廓；尺寸箭头与数值最后淡入；切换色板时木材填充交叉淡变（岩板蓝外环标示当前选中饰面）。
- 购物袋：加入商品时角标 1→1.3→1 弹跳；抽屉自右侧 420ms --ease-out 滑出；数量变动时小计 300ms 内滚动计数；模拟结账确认盖出岩板蓝「清单已记」印章并持久化。
- 链接：.link-draw 在悬停与 focus-visible 时用 280ms 生长出 1px currentColor 下划线。
- prefers-reduced-motion: reduce — 关闭所有缩放、描边绘制、滚动计数与位移滑行，元素保持静止，保留颜色/边框悬停变化。在 index.css 中使用 CSS @media 并配合 Motion 的 useReducedMotion。

## 视觉与图像风格
真实风格样板间摄影，六张均按统一风格专为此模板制作：画廊白墙面、胡桃木与橡木家具、岩板蓝点缀、柔和自然光，家具是唯一视觉中心。无人物、无知名设计师轮廓、无可读文字或 Logo。每张照片采用 object-fit cover 与「素材」指定的 object-position，6px 圆角无阴影；画廊白底上的照片配 1px 细线灰描边。图注采用 Archivo 13px 岩板灰。代码绘制：favicon、房间导航图标、尺寸立面图、色板色片与印章。图标仅限 lucide-react，描边宽度 1.75。

## 品牌语气
工坊式的坦诚直白：精确到毫米、如实说明用料、带着克制的自豪感，再加一句关于拼装说明书的冷幽默。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/furniture-store-catalog · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
