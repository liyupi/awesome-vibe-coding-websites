---
name: "TLS 握手证书检查器"
name_en: "TLS Handshake Certificate Inspector"
colors:
  swiss_paper_stone: "#F6F5F1"
  inspector_card_white: "#FFFFFF"
  audit_ink: "#12151A"
  trusted_emerald: "#0F766E"
  legacy_caution_amber: "#B45309"
  chain_fault_vermilion: "#C83E2B"
typography:
  console_title_flight_stage_labels_posture_grade: { family: "Plus Jakarta Sans", weights: [500, 600, 700] }
  protocol_explanations_incident_notes_controls: { family: "Inter", weights: [400, 500, 600] }
  cipher_suites_x25519_keys_sha_256_fingerprints_san_dns_names_openssl_commands: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "利落的 12 栏瑞士风诊断工作台（顶部场景栏 + 7 栏交互式握手时序图 + 5 栏报文与态势检查器 + 底部三级 X.509 证书链与 OpenSSL CLI），工整适配 1440x900 桌面端；在 390x844 移动端转为整洁的纵向堆叠。"
radius: "建筑感利落的 4px–6px 面板，搭配 1px `#E2E0D8` 发丝边框。"
---

# TLS 握手证书检查器 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **瑞士暖石纸** `#F6F5F1` — 清爽的日光安全控制台画布
- **检查器卡片白** `#FFFFFF` — 握手时序图、X.509 证书链卡片与 CLI 抽屉
- **审计墨黑** `#12151A` — 主标题、指纹串与瑞士风发丝线
- **可信翡翠绿** `#0F766E` — A+ 评级徽章、已验证 X.509 签名连线与加密报文标识
- **旧版警示琥珀** `#B45309` — TLS 1.2 双 RTT 延迟警告与临期证书胶囊
- **链断裂朱红** `#C83E2B` — SAN 不匹配、缺失中间 CA 与握手中止告警

## 字体排版
- **控制台标题、报文阶段标签与安全态势评级** — Plus Jakarta Sans（OFL），字重 500/600/700。请自托管字体文件。
- **协议说明、故障诊断笔记与交互控件** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **加密套件、X25519 密钥、SHA-256 指纹、SAN DNS 名称与 OpenSSL 命令** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：利落的 12 栏瑞士风诊断工作台（顶部场景栏 + 7 栏交互式握手时序图 + 5 栏报文与态势检查器 + 底部三级 X.509 证书链与 OpenSSL CLI），工整适配 1440x900 桌面端；在 390x844 移动端转为整洁的纵向堆叠。
- 圆角：建筑感利落的 4px–6px 面板，搭配 1px `#E2E0D8` 发丝边框。

## 动效语言
- 平滑单步动画的 SVG 报文箭头在 RTT-0 与 RTT-1 往返间穿梭于 Client <-> Server
- 瞬时锁闭/解锁过渡，清晰高亮 TLS 1.3 在 ServerHello 之后即刻激活加密通道的临界点

## 视觉与图像风格
100% 确定性 SVG 握手时序图、密码学信任链树与清爽的 CLI 代码块（零外部图片）。

## 品牌语气
日光瑞士风安全审计专刊——暖纸石色画布、利落的 1px 石墨分割线、翡翠绿信任验证徽章、琥珀色旧版协议警告与朱红色证书链断裂告警。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/tls-handshake-certificate-inspector · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
