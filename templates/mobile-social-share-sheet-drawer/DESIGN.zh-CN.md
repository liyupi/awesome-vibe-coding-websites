---
name: "移动端磨砂社交分享抽屉"
name_en: "Mobile Social Share Sheet Drawer"
rounded: "full"
colors:
  frosted_daylight_stage: "#F5F7FA"
  optical_sky_bloom: "#DBEAFE"
  frosted_glass_sheet: "#FFFFFF"
  hairline_frost_border: "#E2E8F0"
  studio_slate_ink: "#0F172A"
  cool_mist_slate: "#64748B"
  signal_cobalt_glass: "#2563EB"
  confirmed_emerald_pop: "#059669"
typography:
  preview_title_contact_names_channel_tile_labels_toast_copy_and_drawer_controls: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  custom_share_url_pill_qr_payload_badge_and_tsx_code_inspector: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "光学居中的零干扰明亮展台构图，无外围顶栏、营销文案或页脚，且绝不裁切底部边缘。独立磨砂分享抽屉宽度为 w-[min(404px,calc(100vw-32px))]，内部留白 18px，预览卡、横向联系人头像条与通用渠道磁贴网格之间保持 14px 垂直节奏，每个联系人头像与操作磁贴均具备 >=44px 触控面积。"
radius: "磨砂分享抽屉外框 32px，内部链接预览卡与二维码面板 20px，渠道操作磁贴 16px，顶部拖拽条、圆形矢量头像、勾选徽章与实时微提示 9999px，右下角浮动 Controls/Code 弹层 18px。"
---

# 移动端磨砂社交分享抽屉 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **磨砂日光展台** `#F5F7FA` — 纯净统一、零多余元素的全视口明亮展台底色
- **光学天青柔晕** `#DBEAFE` — 铺设于磨砂玻璃抽屉背后的柔和扩散环境光，衬托半透明景深模糊
- **磨砂玻璃面板** `#FFFFFF` — 半透明磨砂抽屉本体（bg-white/78 backdrop-blur-2xl），配清透纯白高光顶边
- **细线霜白描边** `#E2E8F0` — 链接预览卡、渠道操作磁贴与角落浮动胶囊的精致 1px 边框
- **工作室深石板墨** `#0F172A` — 预览主标题、渠道磁贴标题、程序化二维码模块及微提示底色
- **冷雾石板灰** `#64748B` — 次级元信息、联系人名字、链接说明与抽屉控制标签
- **信号钴蓝玻璃** `#2563EB` — 发送给已选联系人主按钮、二维码激活高亮与隔空快传雷达波纹
- **确认翡翠跃绿** `#059669` — 弹簧弹出的联系人选中对勾徽章、已复制对勾图标与微提示图标微光

## 字体排版
- **预览标题、联系人名称、渠道磁贴标签、提示条文案与抽屉控件** — Plus Jakarta Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **自定义分享链接胶囊、二维码数据标牌与 TSX 代码检视器** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：光学居中的零干扰明亮展台构图，无外围顶栏、营销文案或页脚，且绝不裁切底部边缘。独立磨砂分享抽屉宽度为 w-[min(404px,calc(100vw-32px))]，内部留白 18px，预览卡、横向联系人头像条与通用渠道磁贴网格之间保持 14px 垂直节奏，每个联系人头像与操作磁贴均具备 >=44px 触控面积。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码绘制的磨砂几何 SVG 插画与 Lucide 图标，零外部图片请求。包含 [ITEM_TITLE] 通透建筑感几何封面 SVG 缩略图、横向联系人条中 6 位风格鲜明的定制几何矢量肖像头像（拒绝单调纯字母圆圈），以及 25x25 确定性可扫描风格程序化 SVG 二维码矩阵。

## 形状与圆角
- 圆角规范：磨砂分享抽屉外框 32px，内部链接预览卡与二维码面板 20px，渠道操作磁贴 16px，顶部拖拽条、圆形矢量头像、勾选徽章与实时微提示 9999px，右下角浮动 Controls/Code 弹层 18px。（规范档位：`full`）

## 动效语言
- 勾选或取消任意快捷联系人头像时，翡翠对勾徽章在 240ms cubic-bezier(0.34, 1.56, 0.64, 1) 内弹簧跃现，同时轻幅缩放头像外环并顺滑展开动态「发送给 N 位联系人」胶囊按钮。
- 点击「复制链接」时磁贴图标在 1.8s 内变形为翡翠对勾，同时在抽屉顶部边缘以 200ms cubic-bezier(0.22, 1.15, 0.36, 1) 轻盈浮现深色磨砂「[COPIED_LABEL]」微提示。
- 切换「二维码」时以 260ms 平滑交叉淡入并过渡高度，切换至带高对比三角定位块的程序化 SVG 二维码卡片。
- 点按「隔空快传」时在图标内激发 900ms 同心钴蓝玻璃雷达波纹，并弹出「附近快传已就绪」微提示。
- 所有弹簧跃现、微提示滑入与雷达波纹均遵循 prefers-reduced-motion: reduce，降级为利落清晰的即时切换。

## 品牌语气
通透明亮、光学磨砂玻璃质感、克制的建筑极简秩序与利落细腻的触感微反馈。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/mobile-social-share-sheet-drawer · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
