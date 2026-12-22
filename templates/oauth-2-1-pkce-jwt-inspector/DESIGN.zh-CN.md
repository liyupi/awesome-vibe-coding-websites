---
name: "OAuth 2.1 PKCE 与 JWT 检查器"
name_en: "OAuth 2.1 PKCE & JWT Inspector"
colors:
  clean_audit_alabaster: "#F8FAFC"
  pure_inspector_white: "#FFFFFF"
  deep_navy_ink: "#0F172A"
  verified_emerald: "#059669"
  signature_invalid_crimson: "#DC2626"
  claim_cobalt: "#2563EB"
typography:
  swiss_headings_security_audit_findings_tab_navigation: { family: "Inter", weights: [400, 500, 600, 700] }
  encoded_jwt_segments_json_claims_sha_256_pkce_verifier_challenge: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "利落的 12 列瑞士工作台，在 1440x900 桌面端完整呈现 JWT 编辑器 + 声明解析 + 安全审计；在 390x844 移动端切换为清爽的纵向标签面板。"
radius: "精密 6px 卡片与 4px 密码学状态徽章。"
---

# OAuth 2.1 PKCE 与 JWT 检查器 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **审计雪花石** `#F8FAFC` — 主日间瑞士工作区背景
- **纯净检查白** `#FFFFFF` — 令牌编辑器、解码声明卡片与 PKCE 时序图面板
- **深海军墨蓝** `#0F172A` — 标题、等宽代码与利落瑞士网格细线
- **验签翡翠绿** `#059669` — 有效 HMAC 签名裁决、通过的安全检查项与 PKCE 匹配状态
- **签名无效绯红** `#DC2626` — Header 分段着色、签名篡改告警与高危 `alg: none` 风险提示
- **声明钴蓝** `#2563EB` — Payload 分段着色、当前激活的 OAuth 时序步骤与主操作按钮

## 字体排版
- **瑞士风标题、安全审计发现与标签导航** — Inter（OFL），字重 400/500/600/700。请自托管字体文件。
- **编码 JWT 分段、JSON 声明、SHA-256 PKCE 校验码/挑战码** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：利落的 12 列瑞士工作台，在 1440x900 桌面端完整呈现 JWT 编辑器 + 声明解析 + 安全审计；在 390x844 移动端切换为清爽的纵向标签面板。
- 圆角：精密 6px 卡片与 4px 密码学状态徽章。

## 动效语言
- 密码学数据包高亮动画沿 OAuth 2.1 + PKCE 时序图 SVG 逐步推进
- 每当载荷 JSON 或 HMAC 密钥发生改动时，签名徽章即时触发重新验签闪烁反馈

## 视觉与图像风格
纯粹的瑞士技术矢量图表：交互式 OAuth 2.1 + PKCE 授权码时序图 SVG 与声明安全矩阵。

## 品牌语气
瑞士机构级密码学明晰感——纯净白色面板、分色编码令牌分段、毫不含糊的翡翠绿/绯红验签裁决，摒弃暗黑霓虹套路。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/oauth-2-1-pkce-jwt-inspector · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
