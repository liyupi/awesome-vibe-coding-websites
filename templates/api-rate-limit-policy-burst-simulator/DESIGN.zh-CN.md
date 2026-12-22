---
name: "API 限流策略与突发流量模拟器"
name_en: "API Rate-Limit Policy & Burst Simulator"
colors:
  swiss_alabaster_canvas: "#F7F8FA"
  pure_instrument_white: "#FFFFFF"
  jet_precision_ink: "#111827"
  accepted_emerald: "#059669"
  throttled_crimson: "#DC2626"
  burst_buffer_cobalt: "#1D4ED8"
  hairline_technical_slate: "#E2E8F0"
typography:
  swiss_ui_chrome_algorithm_explainers_policy_labels: { family: "Inter", weights: [400, 500, 600, 700] }
  rps_burst_size_http_200_429_counts_retry_after_nginx_envoy_lua_code: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "利落高密度日间工程工作台，在 1440x900 桌面端完整无裁切；在 390x844 移动端收敛为清晰纵向算法堆叠。"
radius: "锐利 6px 瑞士面板与 4px HTTP 状态胶囊。"
---

# API 限流策略与突发流量模拟器 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **瑞士雪白画布** `#F7F8FA` — 主日间开发者工作台背景
- **纯净仪表纯白** `#FFFFFF` — 算法对比卡片、策略滑块与配置导出器
- **墨黑精密字体** `#111827` — 标题、算法名称与精确的 RPS/429 计数
- **放行翡翠绿** `#059669` — HTTP 200 OK 放行柱条与健康余量指示
- **限流深绯红** `#DC2626` — HTTP 429 Too Many Requests 拦截柱条与固定窗口尖峰告警
- **突发缓冲钴蓝** `#1D4ED8` — 令牌桶容量液位条、选中档位标签与复制配置主按钮
- **极细技术灰** `#E2E8F0` — 1px 网格分割线与时间轴标尺

## 字体排版
- **瑞士风界面框架、算法原理说明与策略标签** — Inter（OFL），字重 400/500/600/700。请自托管字体文件。
- **RPS、突发容量、HTTP 200/429 计数、Retry-After 与 Nginx/Envoy/Lua 代码** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：利落高密度日间工程工作台，在 1440x900 桌面端完整无裁切；在 390x844 移动端收敛为清晰纵向算法堆叠。
- 圆角：锐利 6px 瑞士面板与 4px HTTP 状态胶囊。

## 动效语言
- 流量回放过程中平滑实时推进 SVG 直方图刻度并动态联动令牌桶液位指示器
- 点击 `+ 注入 50 请求突发` 时立即呈现红色拦截尖峰可视化

## 视觉与图像风格
交互式内联 SVG 4 算法堆叠 200-OK / 429-限流突发直方图与实时令牌桶液位仪。

## 品牌语气
日间瑞士系统工程精密感——锐利极细分割线、一目了然的 200 与 429 遥测对比，以及严谨诚实的分布式系统数学。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/api-rate-limit-policy-burst-simulator · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
