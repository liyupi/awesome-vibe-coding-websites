---
name: "零信任 API 网关安全 SaaS"
name_en: "Zero Trust API Gateway Security SaaS"
rounded: "full"
colors:
  armor_obsidian: "#05070B"
  tactical_slate: "#0B0F17"
  bunker_recessed: "#121824"
  structural_grid: "#1D2736"
  active_reticle: "#2D3D54"
  defense_emerald: "#10E896"
  crimson_threat: "#FF3B5C"
  tactical_amber: "#F5A623"
  frost_white: "#F1F5F9"
  steel_gray: "#94A3B8"
typography:
  tactical_display_section_headings: { family: "Chakra Petch", weights: [500, 600, 700] }
  technical_body_interface_copy: { family: "Inter", weights: [400, 500, 600] }
  packet_traces_policy_dsl_telemetry: { family: "IBM Plex Mono", weights: [400, 500, 600] }
spacing: "1440px 最大宽度建筑感容器，桌面端水平内边距 24px（移动端 16px），1px 战术发丝分隔线搭配旗舰控制台四角 8px L 型准星装饰，桌面端区块纵向间距 84px–108px（移动端 56px），控制台内部填充 16px–24px。"
radius: "凌厉战术几何边角：2px–4px 利落微圆角与核心控制台/主按钮 45 度微切角；胶囊圆角仅用于微型 HTTP 裁决状态徽章。"
---

# 零信任 API 网关安全 SaaS — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **装甲曜石** `#05070B` — 全站主战术画布背景
- **战术岩板** `#0B0F17` — 浮起 HUD 控制台外框、Bento 卡片与抽屉面板
- **地堡内凹** `#121824` — 实时裁决日志槽、代码编辑器与开关底轨
- **结构网格** `#1D2736` — 1px 切角面板发丝边框与标线分隔
- **激活标线** `#2D3D54` — 悬停面板边框与高亮 HUD 边角准星
- **防卫翠绿** `#10E896` — 主 CTA 按钮、合法请求脉冲、激活护盾屏障与 PASS 放行裁决
- **猩红威胁** `#FF3B5C` — 模拟攻击向量、WAF 拦截徽章与首屏控制台实时攻击洪峰
- **战术琥珀** `#F5A623` — 限流节流告警、行为质询挑战与规则关闭穿透提醒
- **霜白** `#F1F5F9` — 展示标题与高对比度等宽数字指标
- **钢灰** `#94A3B8` — 技术正文与次级标签（符合 WCAG AA 对比度）

## 字体排版
- **战术展示与区块标题** — Chakra Petch（OFL），字重 500/600/700。请自托管字体文件。
- **技术正文与界面文案** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **报文追踪、策略 DSL 与遥测** — IBM Plex Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：1440px 最大宽度建筑感容器，桌面端水平内边距 24px（移动端 16px），1px 战术发丝分隔线搭配旗舰控制台四角 8px L 型准星装饰，桌面端区块纵向间距 84px–108px（移动端 56px），控制台内部填充 16px–24px。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码绘制战术视觉：实时 HTML5 Canvas 2D 数据包防护盾与偏转可视化、精密内联 SVG 4 层零信任管线原理图、战术角标框架、SVG 规则遥测柱图与 Lucide 图标。零外部图片请求、零厂商 Logo、零图库照片。

## 形状与圆角
- 圆角规范：凌厉战术几何边角：2px–4px 利落微圆角与核心控制台/主按钮 45 度微切角；胶囊圆角仅用于微型 HTTP 裁决状态徽章。（规范档位：`full`）

## 动效语言
- 首屏 HTML5 Canvas 以 60fps 向六边形零信任护盾发射翠绿（#10E896）与猩红（#FF3B5C）数据包，开启规则时迸发偏转火花，关闭对应规则开关后威胁即时穿透并计数告警。
- 4 层边缘执行管线与攻击回放沙盒执行 260ms 顺次关卡高亮扫描，呈现每层微秒检测耗时后再锁定 HTTP 裁决。
- 定价流量滑块与策略标签以 200ms ease-out 过渡平滑更新等宽数字与档位指示。
- 所有元素默认可见且无 clip-path 隐藏陷阱，prefers-reduced-motion 定格清晰静态护盾状态同时保留全部开关与攻击回放交互。

## 品牌语气
权威、战术级精准、克制零噱头；如同系统安全简报与交互式防卫驾驶舱的结合。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/zero-trust-api-gateway-security-saas · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
