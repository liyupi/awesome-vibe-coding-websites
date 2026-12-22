---
name: "API 响应展示卡片工作室"
name_en: "API Response Showcase Card Studio"
colors:
  proofing_table_gray: "#F1F0EC"
  inspector_white: "#FFFFFF"
  graphite_ink: "#13161B"
  http_200_emerald: "#0F766E"
  post_method_cobalt: "#1D4ED8"
  studio_border: "#E3E1DA"
typography:
  studio_title_card_annotation_headline_toolbar_buttons: { family: "Plus Jakarta Sans", weights: [500, 600, 700] }
  inspector_labels_presets_helper_notes: { family: "Inter", weights: [400, 500, 600] }
  http_endpoints_curl_snippets_json_payload_tokens_42_ms_px_dimensions: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "主视觉优先的 7 列实时 API 卡片校样台 + 5 列分标签 JSON/请求/主题检查器，完美契合 1440x900 桌面端；在 390x844 移动端呈现清爽纵向流。"
radius: "利落的 8px 工作室面板与可自定义的 API 窗口圆角半径。"
---

# API 响应展示卡片工作室 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **校样台灰** `#F1F0EC` — 实时 API 卡片周围的中性工作室校样背景
- **检查器纯白** `#FFFFFF` — 顶部工具栏、右侧 JSON 编辑栏与已保存卡片搁架
- **石墨深墨** `#13161B` — 利落的标题、标签与瑞士分割线
- **HTTP 200 翠绿** `#0F766E` — 200/201 状态胶囊、JSON 字符串与导出确认提示
- **POST 方法钴蓝** `#1D4ED8` — 主「下载 2x PNG」行动按钮、POST 方法胶囊与激活标签
- **工作室边框** `#E3E1DA` — 1px 精密编辑器分隔线

## 字体排版
- **工作室标题、卡片注释主标题与工具栏按钮** — Plus Jakarta Sans（OFL），字重 500/600/700。请自托管字体文件。
- **检查器标签、预设项与提示说明** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **HTTP 接口路径、`cURL` 片段、JSON 载荷词元、`42 ms` 与像素尺寸** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：主视觉优先的 7 列实时 API 卡片校样台 + 5 列分标签 JSON/请求/主题检查器，完美契合 1440x900 桌面端；在 390x844 移动端呈现清爽纵向流。
- 圆角：利落的 8px 工作室面板与可自定义的 API 窗口圆角半径。

## 动效语言
- 用户编辑 JSON 载荷、接口地址或延迟徽章时，实现 60fps 即时响应的 SVG 卡片重绘
- 导出完成后弹出利落的确认提示，展示精确的 2x 视网膜像素尺寸

## 视觉与图像风格
100% 确定性纯矢量 SVG / HTML5 Canvas API 卡片（零外部图片文件）。

## 品牌语气
瑞士排版美学融合精密开发者校样台——中性日光校样桌面、利落的语义化 JSON 语法高亮色彩、清晰的 HTTP 方法/状态徽章，以及零视觉冗余。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/api-response-showcase-card-studio · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
