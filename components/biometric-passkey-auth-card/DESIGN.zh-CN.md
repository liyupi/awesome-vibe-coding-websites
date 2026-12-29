---
name: "生物识别通行密钥认证卡片组件"
name_en: "Biometric Passkey Auth Card"
rounded: "full"
colors:
  deep_midnight_obsidian: "#060912"
  refractive_dark_glass: "#0D1322"
  recessed_optic_well: "#080D18"
  glass_rim_slate: "#1E2942"
  pure_quartz_white: "#F8FAFC"
  cool_indigo_muted: "#8B9BB8"
  aurora_electric_cyan: "#38BDF8"
  aurora_prism_violet: "#818CF8"
  verified_unlock_emerald: "#10B981"
  retry_alert_rose: "#F43F5E"
typography:
  card_heading_verification_phase_titles_controls_headings: { family: "Plus Jakarta Sans", weights: [500, 600, 700] }
  primary_verify_trigger_hardware_key_retry_pills_stage_chrome: { family: "Inter", weights: [400, 500, 600] }
  account_email_pill_ecdsa_p_256_badge_nonce_signature_tsx_code: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "全视口 100dvh 居中弹性布局摄影棚舞台，在均一纯色 #060912 上将单一暗色折射玻璃通行密钥认证卡片严格居中并保留充裕午夜曜石留白。1440x900 桌面端卡片宽 428px（max-w-[428px]）、内边距 28px，自上而下排布身份顶栏、164px 同心生物光学环与状态条、48px 主验证按钮与底部快捷切换（总高约 510px）。390x844 移动端适配于 calc(100vw - 24px)，触控区 >= 44px 且 0px 横向溢出。右下角舞台控件距边 16px（bottom-4 right-4）。"
radius: "暗色折射玻璃主卡片 24px，同心光学验证环、身份胶囊、密钥握手徽章与舞台胶囊 9999px，主按钮 14px，快捷切换按钮 12px，Controls 浮层 16px，Code 抽屉左侧 14px。"
---

# 生物识别通行密钥认证卡片组件 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **深邃午夜曜石** `#060912` — 满屏 100dvh 均一纯色摄影棚画布底色，卡片外零渐变溢出
- **暗色折射玻璃** `#0D1322` — 居中通行密钥认证卡片主表层，配顶部细腻镜面高光边
- **凹陷光学槽底** `#080D18` — 账户身份胶囊、密钥握手徽章底槽与次级切换按钮底面
- **玻璃折边石板灰** `#1E2942` — 1px 暗色折射玻璃边框、同心光学准星细线与舞台胶囊边框
- **纯净石英白** `#F8FAFC` — 卡片主标题、认证阶段文案与高对比度主按钮文字色
- **冷靛静默灰** `#8B9BB8` — 账户副标、未选中切换标签与辅助状态说明文字色
- **极光电光天青** `#38BDF8` — 同心指纹脊线辉光、生物扫描光束与卡片内部顶部极光微光
- **极光棱镜鸢尾紫** `#818CF8` — 卡片内部次级极光折射、密钥握手高光与硬件密钥激活色
- **验证解锁翠绿** `#10B981` — 翠绿验证解锁爆发、扩散成功光环与解锁盾徽对勾色
- **重试警示玫瑰红** `#F43F5E` — 模拟重试错误光晕、抖动态圆环警示与重试提示图标色

## 字体排版
- **卡片标题、认证阶段主标题与 Controls 浮层标题** — Plus Jakarta Sans（OFL），字重 500/600/700。请自托管字体文件。
- **主验证按钮、硬件密钥/模拟重试胶囊与舞台控件标签** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **账户邮箱胶囊、ECDSA P-256 徽章、随机签名串与 TSX 代码** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：全视口 100dvh 居中弹性布局摄影棚舞台，在均一纯色 #060912 上将单一暗色折射玻璃通行密钥认证卡片严格居中并保留充裕午夜曜石留白。1440x900 桌面端卡片宽 428px（max-w-[428px]）、内边距 28px，自上而下排布身份顶栏、164px 同心生物光学环与状态条、48px 主验证按钮与底部快捷切换（总高约 510px）。390x844 移动端适配于 calc(100vw - 24px)，触控区 >= 44px 且 0px 横向溢出。右下角舞台控件距边 16px（bottom-4 right-4）。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 代码精密渲染的暗色折射玻璃层次、原创几何内联 SVG 同心指纹脊线、旋转光学准星环、硬件令牌徽标、动态扫描光带与 Lucide 矢量图标（零照片、零第三方商标、零外部网络资源）。

## 形状与圆角
- 圆角规范：暗色折射玻璃主卡片 24px，同心光学验证环、身份胶囊、密钥握手徽章与舞台胶囊 9999px，主按钮 14px，快捷切换按钮 12px，Controls 浮层 16px，Code 抽屉左侧 14px。（规范档位：`full`）

## 动效语言
- 同心生物识别扫描波：点击 Verify with Passkey 触发发光天青扫描带掠过指纹，同时 1050ms 内通过 stroke-dashoffset 逐段点亮脊线。
- 加密密钥握手无缝变形：扫描结束后平滑切入发光鸢尾紫-天青密钥握手徽章，展示 800ms ECDSA 签名脉冲。
- 翠绿验证解锁爆发：以 cubic-bezier(0.34, 1.56, 0.64, 1) 锁入翠绿解锁盾徽并释放两圈扩散光环。
- 触感模拟重试抖动：点击 Simulate Retry 触发 380ms 水平阻尼抖动，切换玫瑰红光晕与即时重试。
- 手势门控 Web Audio 晶莹提示音：光学扫描微响、握手轻嗒、翠绿解锁和弦与低沉重试提示，遵循静音与 prefers-reduced-motion。

## 品牌语气
通透克制的暗色光学安全美学——深邃午夜基调、严格收敛于玻璃内部的极光折射、精细触感反馈与令人安心的翠绿验证解锁。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/biometric-passkey-auth-card · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
