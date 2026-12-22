---
name: "API Webhook 检查与重放控制台"
name_en: "API Webhook Inspector Replay Console"
colors:
  devtools_void: "#0B0D12"
  console_surface: "#131720"
  panel_hairline: "#242B3A"
  electric_mint: "#10B981"
  retry_amber: "#F59E0B"
  error_rose: "#F43F5E"
  replay_cobalt: "#3B82F6"
  terminal_chalk: "#F1F5F9"
typography:
  console_title_pane_headers: { family: "Space Grotesk", weights: [500, 600, 700] }
  filter_controls_descriptions: { family: "Inter", weights: [400, 500, 600] }
  event_ids_http_status_codes_hmac_hex_digests_json_payloads: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "1440x900 桌面端呈利落双栏主从 IDE 布局：54px 顶部监听栏 + 380px 可独立滚动的左侧事件流 + 宽敞的右侧检查器（载荷 / 请求头 / HMAC 验签器 / 重放模拟器）；390x844 移动端切换为清晰的事件流与详情双标签视图。"
radius: "利落的技术感 6px 面板、4px HTTP 状态徽标与精致等宽复制胶囊。"
---

# API Webhook 检查与重放控制台 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **开发工具虚空黑** `#0B0D12` — 全出血主工作台画布底色
- **控制台深灰表面** `#131720` — 事件流侧栏、JSON 检查面板与 HMAC 验签面板
- **面板细线灰** `#242B3A` — 清晰的 1px DevTools 窗格分割线
- **电光薄荷绿** `#10B981` — 200 OK 状态徽标、HMAC 验签通过盾牌与健康时延火花条
- **重试琥珀黄** `#F59E0B` — 429 限流 / 指数退避重试状态指示
- **错误玫红** `#F43F5E` — 500 超时故障与 HMAC 签名不匹配告警
- **重放钴蓝** `#3B82F6` — 当前选中事件高亮、「重放事件」按钮与「触发测试事件」主 CTA
- **终端粉笔白** `#F1F5F9` — 高对比度核心事件名与 JSON 键名

## 字体排版
- **控制台标题与面板标题** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **筛选控件与说明文案** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **事件 ID、HTTP 状态码、HMAC 十六进制摘要与 JSON 载荷** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：1440x900 桌面端呈利落双栏主从 IDE 布局：54px 顶部监听栏 + 380px 可独立滚动的左侧事件流 + 宽敞的右侧检查器（载荷 / 请求头 / HMAC 验签器 / 重放模拟器）；390x844 移动端切换为清晰的事件流与详情双标签视图。
- 圆角：利落的技术感 6px 面板、4px HTTP 状态徽标与精致等宽复制胶囊。

## 动效语言
- 触发新的合成 Webhook 事件或追加重放投递记录时，列表项以轻柔滑入高亮呈现
- 用户编辑签名密钥或 JSON 载荷时，「HMAC 已验证」（薄荷绿）与「签名不匹配」（玫红）状态徽标即时无缝切换

## 视觉与图像风格
纯粹精密的 DevTools 界面，顶部内置紧凑 SVG HTTP 投递时延柱状图、彩色编码状态胶囊与语法着色 JSON 树。

## 品牌语气
锋利精准的 DevTools 开发工具风——哑光黑曜石表面、利落等宽日志排版、毫不含糊的 HTTP 状态语义色彩。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/api-webhook-inspector-replay-console · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
