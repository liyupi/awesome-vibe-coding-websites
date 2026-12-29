---
name: "小程序扫码宣传卡动效"
name_en: "Miniapp QR Scan Promo Card FX"
rounded: "full"
colors:
  daylight_mist_canvas: "#EEF4F7"
  sky_horizon_wash: "#DDF1FA"
  frosted_glass_panel: "#FFFFFF"
  deep_slate_ink: "#0F172A"
  cool_slate_muted: "#475569"
  vivid_emerald_laser: "#10B981"
  luminous_mint_glow: "#34D399"
  refraction_cobalt: "#0EA5E9"
typography:
  display_card_headings: { family: "Plus Jakarta Sans", weights: [600, 700, 800] }
  body_ui_labels: { family: "Inter", weights: [400, 500, 600] }
  technical_payload_code_drawer: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "全视口零干扰舞台（100vw × 100dvh，overflow hidden），动画画布占满 100% 视口，核心动效构图居于中央 86% 安全区内；右下角折叠控制胶囊距视口边缘 16px。"
radius: "外层磨砂宣传卡 32px，内嵌二维码凹槽 20px，悬浮小程序预览卡 22px，CTA 与角落控制胶囊 999px，QR 定位回字模块 4px 柔圆角。"
---

# 小程序扫码宣传卡动效 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **日光薄雾画布** `#EEF4F7` — 实体模式下的磨砂日光工作室主背景，叠加柔和天蓝与薄荷径向氛围光场
- **天际微光晕染** `#DDF1FA` — 位于悬浮磨砂玻璃卡左上方的色调表现型日光环境光层
- **磨砂玻璃面板** `#FFFFFF` — 半透明白色玻璃卡主体（rgba 0.76），搭配 1.5px 镜面高光倒角边与内部折射光泽
- **深岩墨黑** `#0F172A` — 高对比度主标题文字、确定性 QR 矩阵像素块与锐利取景器角标
- **冷岩次灰** `#475569` — 辅助说明文案、微型元数据徽章与抽屉表单标签
- **鲜活翡翠激光** `#10B981` — 标志性激光扫描束核心、认证锁定光环与主交互强调色
- **荧光薄荷尾辉** `#34D399` — 扫描光束拖尾磷光渐变、激活矩阵微光闪烁与边缘高光泛光
- **折射钴蓝** `#0EA5E9` — 平衡磨砂玻璃边缘与小程序徽章层次的辅助冷调折射光色

## 字体排版
- **展示标题与卡片主标** — Plus Jakarta Sans（OFL），字重 600/700/800。请自托管字体文件。
- **正文与界面标签** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **技术链接与代码抽屉** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：全视口零干扰舞台（100vw × 100dvh，overflow hidden），动画画布占满 100% 视口，核心动效构图居于中央 86% 安全区内；右下角折叠控制胶囊距视口边缘 16px。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 程序化高清 HTML5 Canvas 2D 渲染，自绘多层半透明磨砂玻璃表面、对角镜面高光、径向日光薄雾光场、确定性种子 QR 矩阵与发光翡翠激光扫束，右下角折叠抽屉内使用本地 Lucide 图标。零外部图片或音频文件。

## 形状与圆角
- 圆角规范：外层磨砂宣传卡 32px，内嵌二维码凹槽 20px，悬浮小程序预览卡 22px，CTA 与角落控制胶囊 999px，QR 定位回字模块 4px 柔圆角。（规范档位：`full`）

## 动效语言
- 由 renderAt(ctx, width, height, t, state, opts) 驱动的 5.20s 确定性 60fps 无缝循环主周期，采用解析弹簧曲线（stiffness 260、damping 22）与 smoothstep 包络。
- 第一阶段（0.00s–0.75s）：磨砂玻璃宣传卡自 +44px 弹性跃升并伴随 3D 倾角归位（0.92 -> 1.00 缩放），日光高光沿对角掠过镜面边缘。
- 第二阶段（0.75s–2.35s）：四枚翡翠绿取景角标锁定二维码凹槽；鲜活翡翠激光束（#10B981 -> #34D399）自上而下扫过并回扫至中段，伴随磷光拖尾与被扫过 QR 方块的微光脉冲。
- 第三阶段（2.15s–4.45s）：扫码锁定涟漪自二维码中心徽章扩散，翡翠绿已验证对勾落位，配套小程序预览卡向右侧（390px 窄屏移动端纵向堆叠）弹性弹出，展现 [BRAND]、[APP_TAGLINE]、即开微标签与掠过 [CTA_TEXT] 胶囊的流光。
- 第四阶段（4.45s–5.20s）：卡片轻盈悬浮保持并掠过柔和镜面反光，随后丝滑过渡衔接到下一轮无缝循环。
- 初始加载直接从 t = 2.40s 起播（磨砂主卡、翡翠扫描光束与弹出预览卡立即可见），杜绝空白首帧；开启 prefers-reduced-motion 时静帧定格于 t = 2.55s。

## 品牌语气
通透、清亮、富有触感的工作室级磨砂日光玻璃，搭配充满活力的翡翠绿精密激光扫描仪质感。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/miniapp-qr-scan-promo-card-fx · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
