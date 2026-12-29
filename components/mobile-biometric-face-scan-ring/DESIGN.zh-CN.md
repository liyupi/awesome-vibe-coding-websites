---
name: "移动端生物识别人脸扫描光环"
name_en: "Mobile Biometric Face Scan Ring"
rounded: "full"
colors:
  obsidian_stage: "#090B10"
  frosted_enclave_glass: "#111520"
  deep_aperture_well: "#0C101A"
  glass_hairline_border: "#1E2638"
  arctic_optical_cyan: "#38BDF8"
  precision_indigo: "#6366F1"
  verified_emerald: "#10B981"
  retry_crimson_rose: "#F43F5E"
  porcelain_signal_ink: "#F1F5F9"
  telemetry_slate: "#94A3B8"
typography:
  brand_micro_header_authorization_title_state_headlines: { family: "Plus Jakarta Sans Variable", weights: [500, 600, 700] }
  state_trigger_pills_helper_copy_drawer_controls: { family: "Inter Variable", weights: [400, 500, 600] }
  transfer_summary_liveness_telemetry_key_ids_code_snippets: { family: "JetBrains Mono Variable", weights: [400, 500, 600] }
spacing: "全视口居中零装饰黑曜石陈列舞台（min-h-[100dvh] w-full flex items-center justify-center px-3.5 py-5 sm:p-8），在 390x844 移动端与 1440x900 桌面端严格 0px 水平溢出。居中深色玻璃卡片限宽 w-full max-w-[388px]，配均衡 24px 外内边距、留白充裕的 216px × 216px 中心生物识别光环舞台、利落 16px 纵向间距，以及触控高度不小于 40px 的状态触发胶囊。"
radius: "外层移动端玻璃卡片 28px（rounded-[28px]），交易上下文条 16px（rounded-2xl），同心生物识别取景光环正圆（9999px），分段状态触发坞与滑块指示器全胶囊（9999px），主验证操作按钮 16px（rounded-2xl），右下角悬浮 Controls/Code 胶囊全胶囊（9999px）。"
---

# 移动端生物识别人脸扫描光环 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **黑曜石舞台** `#090B10` — 纯净深邃的零装饰暗黑工作室舞台画布，托衬居中悬浮的生物识别验证卡片
- **磨砂安全区玻璃** `#111520` — 带顶部极细镜面高光描边的半透明暗色玻璃移动端卡片表面
- **深邃光学孔径** `#0C101A` — 位于抽象几何面部轮廓网格背后的内凹圆形光学视窗底色
- **玻璃微距边框** `#1E2638` — 勾勒外层卡片、交易上下文胶囊与分段状态坞的 1px 精密描边
- **极地光学青** `#38BDF8` — 默认 [ACCENT_HEX] 发光旋转锥形扫描光束、激活扫描角框与聚焦辉光色
- **精密靛蓝** `#6366F1` — 锥形光扫尾部的次级和声渐变与细腻光学纵深辉光色
- **验证翡翠绿** `#10B981` — 「已验证」状态下的闭合锁定环、弹性弹簧勾选描边与径向脉冲光晕色
- **重试绯红玫瑰** `#F43F5E` — 「重试」状态下的阻尼抖动外环、警示取景框色调与重试强调指示色
- **白瓷信号墨** `#F1F5F9` — 高对比度标题、授权操作文案与当前激活状态胶囊文字色
- **遥测冷板岩** `#94A3B8` — 次级上下文信息、未激活触发胶囊文字与克制等宽活体遥测读数色

## 字体排版
- **品牌微标头、授权主标题与状态标题** — Plus Jakarta Sans Variable（OFL），字重 500/600/700。请自托管字体文件。
- **状态触发胶囊、辅助说明与抽屉控制文案** — Inter Variable（OFL），字重 400/500/600。请自托管字体文件。
- **转账详情、活体遥测数据、密钥编号与代码片段** — JetBrains Mono Variable（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：全视口居中零装饰黑曜石陈列舞台（min-h-[100dvh] w-full flex items-center justify-center px-3.5 py-5 sm:p-8），在 390x844 移动端与 1440x900 桌面端严格 0px 水平溢出。居中深色玻璃卡片限宽 w-full max-w-[388px]，配均衡 24px 外内边距、留白充裕的 216px × 216px 中心生物识别光环舞台、利落 16px 纵向间距，以及触控高度不小于 40px 的状态触发胶囊。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码绘制的深色光学 SVG 生物识别取景光环，包含 60 刻度精密圆盘、四枚圆角扫描角框、CSS conic-gradient 光束环、原创抽象几何面部轮廓特征网格（绝不模仿任何商业系统商标人脸图标）与 Lucide React 图标。零位图、零外部链接。

## 形状与圆角
- 圆角规范：外层移动端玻璃卡片 28px（rounded-[28px]），交易上下文条 16px（rounded-2xl），同心生物识别取景光环正圆（9999px），分段状态触发坞与滑块指示器全胶囊（9999px），主验证操作按钮 16px（rounded-2xl），右下角悬浮 Controls/Code 胶囊全胶囊（9999px）。（规范档位：`full`）

## 动效语言
- 连续 GPU 合成的旋转锥形光束（标准速度 2.2s 线性循环；沉静 3.4s；疾速 1.3s），精准遮罩为 3px–6px 光学外环并在扫描中叠加柔和半透明雷达扇面扫掠
- 四枚流体 SVG 同心扫描角框通过 Motion 弹簧（stiffness 360、damping 28）在各状态间丝滑形变：「就绪」态以 1.03x 轻微呼吸、「扫描中」紧锁收敛于轮廓孔径外缘、「已验证」闭合化为连续翡翠光环、「重试」略微外扩并亮起绯红警示光晕
- 切换至「已验证」时触发弹性弹簧手绘 SVG 勾选路径（pathLength 0 -> 1，380ms cubic-bezier(0.22, 1, 0.36, 1)），伴随一道向外扩散的半透明翡翠脉冲环与利落缩放回弹（0.86 -> 1.04 -> 1.0）
- 「重试」状态对光环容器执行物理阻尼横向弹簧抖动（440ms 关键帧 x: [0, -10, 10, -7, 7, -3, 0]）并叠加绯红警示脉动
- 分段状态触发胶囊通过共享元素 Motion layoutId 平滑滑移高亮胶囊（stiffness 480、damping 34），按压附带 0.96 whileTap 触感反馈；在 prefers-reduced-motion 偏好下所有连续旋转与抖动自动降级为沉静发光静态表现

## 品牌语气
精密暗黑 SaaS 工艺、光学黑曜石玻璃质感、沉稳加密安全感，触感克制而考究。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/mobile-biometric-face-scan-ring · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
