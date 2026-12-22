---
name: "云盘文件管理器"
name_en: "Cloud Drive File Manager"
colors:
  cloud_workspace_mist: "#F7F8FA"
  pure_canvas_white: "#FFFFFF"
  carbon_utility_ink: "#12151C"
  action_cobalt: "#2563EB"
  folder_warm_amber: "#D97706"
  border_hairline: "#E2E6ED"
typography:
  brand_wordmark_folder_headers_and_preview_titles: { family: "Plus Jakarta Sans", weights: [500, 600, 700] }
  filenames_navigation_tree_breadcrumbs_and_share_modal_copy: { family: "Inter", weights: [400, 500, 600] }
  file_sizes_4_2_mb_storage_quota_gb_extensions_and_share_urls: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "1440x900 桌面端采用全视口三栏 SaaS 文件管理器布局（左侧 256px 目录树、中央流式网格/列表区、右侧 360px 预览抽屉）；390x844 移动端切换为可折叠抽屉 + 移动端列表/网格视图。"
radius: "利落的 8px-10px 文件卡片与弹窗圆角，配克制的 1px 细线描边。"
---

# 云盘文件管理器 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **云端冷雾灰** `#F7F8FA` — 左侧导航栏与柔和预览底色
- **纯净画布白** `#FFFFFF` — 主文件浏览区、弹窗与检视器抽屉
- **碳墨工具黑** `#12151C` — 主文件名、标题与面包屑路径
- **交互钴蓝** `#2563EB` — 上传主按钮 CTA、当前选中文件夹与拖拽感应高光框
- **文件夹暖琥珀** `#D97706` — 文件夹图标与标星状态强调色
- **细线边框灰** `#E2E6ED` — 1px 工作区分栏分割线与表格边框

## 字体排版
- **品牌字标、文件夹标题与预览抬头** — Plus Jakarta Sans（OFL），字重 500/600/700。请自托管字体文件。
- **文件名、导航目录树、面包屑与分享弹窗文案** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **文件大小（4.2 MB）、存储配额 GB、扩展名与分享链接** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：1440x900 桌面端采用全视口三栏 SaaS 文件管理器布局（左侧 256px 目录树、中央流式网格/列表区、右侧 360px 预览抽屉）；390x844 移动端切换为可折叠抽屉 + 移动端列表/网格视图。
- 圆角：利落的 8px-10px 文件卡片与弹窗圆角，配克制的 1px 细线描边。

## 动效语言
- 网格/列表视图瞬时切换、拖入文件时浮现清晰蓝色虚线落点光环、预览抽屉与分享弹窗平滑淡入，全面遵循 prefers-reduced-motion。

## 视觉与图像风格
纯代码绘制的 SVG 缩略文件预览卡片（品牌情绪板、线框稿、数据图表、Markdown 文档页），以及针对用户本地拖入图片的纯前端 FileReader 实时预览。

## 品牌语气
整洁、利落、迅捷、可靠——精密云端工作站的澄明秩序感。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/cloud-drive-file-manager · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
