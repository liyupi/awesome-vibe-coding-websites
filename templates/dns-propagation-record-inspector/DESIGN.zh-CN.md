---
name: "DNS 传播记录检查器"
name_en: "DNS Propagation Record Inspector"
colors:
  swiss_paper_stone: "#F6F5F1"
  card_white: "#FFFFFF"
  graphite_ink: "#12151A"
  propagated_emerald: "#0F766E"
  stale_cache_amber: "#B45309"
  lint_error_vermilion: "#C83E2B"
typography:
  console_title_panel_headings_pop_region_titles: { family: "Plus Jakarta Sans", weights: [500, 600, 700] }
  diagnostic_guidance_scenario_descriptions_form_labels: { family: "Inter", weights: [400, 500, 600] }
  ipv4_ipv6_values_ttl_seconds_dig_flags_spf_dmarc_strings_bind_output: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "规整的瑞士 12 列日光工程工作台，在 1440x900 桌面端比例利落；在 390x844 移动端切换为清晰的纵向卡片流。"
radius: "锋利建筑感的 4px–6px 工程面板，搭配 1px `#E2E0D8` 细线边框。"
---

# DNS 传播记录检查器 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **瑞士纸石灰** `#F6F5F1` — 清爽的日光诊断画布底色
- **卡片纯白** `#FFFFFF` — 记录表格、追踪瀑布流与 12 节点传播卡片
- **石墨深墨** `#12151A` — 标题、IPv4/IPv6 地址与利落的瑞士分割线
- **传播就绪绿** `#0F766E` — 健康的 DNSSEC/SPF 通过徽章及已收敛的边缘节点
- **旧缓存琥珀** `#B45309` — 活跃的 TTL 倒计时预警与多跳 SPF 提醒
- **校验报错朱红** `#C83E2B` — 根域名 CNAME 冲突、缺失 DMARC 策略及 NXDOMAIN 故障

## 字体排版
- **控制台标题、面板标题与 PoP 区域标题** — Plus Jakarta Sans（OFL），字重 500/600/700。请自托管字体文件。
- **诊断说明、场景描述与表单标签** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **IPv4/IPv6 地址、TTL 秒数、`dig` 参数、SPF/DMARC 字符串及 BIND 输出** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：规整的瑞士 12 列日光工程工作台，在 1440x900 桌面端比例利落；在 390x844 移动端切换为清晰的纵向卡片流。
- 圆角：锋利建筑感的 4px–6px 工程面板，搭配 1px `#E2E0D8` 细线边框。

## 动效语言
- 点击「运行追踪」时，按步骤依次触发 Root -> TLD -> Authoritative 节点的递归查询脉冲动效
- 平滑的实时 TTL 切换时间滑块，直观呈现各区域 PoP 从旧 IP（琥珀色）翻转至新 IP（祖母绿）的过程

## 视觉与图像风格
100% 锐利 SVG 递归追踪链路图、表格式区域文件矩阵与全球节点状态网格（零外部图片）。

## 品牌语气
日光瑞士网络工程账簿风格——清爽的纸石底色、利落的 1px 细线边框、祖母绿传播完成徽章、琥珀色旧缓存 TTL 预警，以及朱红色语法校验诊断。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/dns-propagation-record-inspector · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
