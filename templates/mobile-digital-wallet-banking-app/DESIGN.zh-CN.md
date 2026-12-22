---
name: "移动数字钱包银行应用"
name_en: "Mobile Digital Wallet Banking App"
colors:
  obsidian_vault: "#0A0D12"
  carbon_card_surface: "#121721"
  elevated_slate: "#1A2230"
  emerald_inflow: "#10B981"
  electric_sky: "#38BDF8"
  amber_caution: "#F59E0B"
  crisp_hairline: "#212A3A"
typography:
  app_mark_total_balance_display_and_section_titles: { family: "Plus Jakarta Sans", weights: [600, 700, 800] }
  merchant_labels_quick_actions_and_card_controls: { family: "Inter", weights: [400, 500, 600] }
  card_digits_currency_fx_figures_limits_and_tabular_transaction_amounts: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "真正的全出血响应式 PWA（绝无假手机边框）。1440×900 桌面端：左侧 232px 简洁导航栏（品牌标、4 个核心视图、深/浅色切换、低调「示例数据」徽章与持卡人资料卡）+ 均衡的 12 列主仪表盘（顶部并排呈现总余额与币种口袋 + 3D 虚拟卡视觉锚点，下方均衡排布快捷转账 + 可搜索交易流水 + 消费迷你图，消除零散空白）。390×844 移动端：利落紧凑的不透明顶栏（<= 56px），首屏直接可见纵向堆叠的余额 + 3D 虚拟卡 + 快捷操作，底部配原生感 64px 4 标签底栏（钱包、卡片、转账、洞察）齐平于同一基线。"
radius: "利落的金融科技几何比例：真实卡幅比例虚拟卡 20px，仪表盘磁贴与交易容器 14px，币种口袋胶囊与操作按钮 10px，头像与筛选胶囊 999px 全圆。"
---

# 移动数字钱包银行应用 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **黑曜金库 Obsidian Vault** `#0A0D12` — 主全出血暗黑金融画布
- **碳素卡面 Carbon Card Surface** `#121721` — 钱包磁贴、币种口袋、洞察面板与交易账本
- **抬升板岩 Elevated Slate** `#1A2230` — 激活导航项、快捷转账联系人胶囊与输入框表面
- **翡翠入账 Emerald Inflow** `#10B981` — 主发送/转账按钮、正向余额增量、正常激活卡状态与回执勾选
- **电光天蓝 Electric Sky** `#38BDF8` — 虚拟卡镜面高光、消费限额滑块与外汇口袋点缀
- **琥珀警示 Amber Caution** `#F59E0B` — 冻结卡片提示、餐饮分类扇区与消费预警阈值
- **利落细线 Crisp Hairline** `#212A3A` — 1px 精密边框（浅色模式下自动切换为 #E2E8F0）

## 字体排版
- **应用标志、总余额大数字与区块标题** — Plus Jakarta Sans（OFL），字重 600/700/800。请自托管字体文件。
- **商户名称、快捷操作与卡片控件** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **卡号数字、汇率金额、限额与等宽交易账目** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：真正的全出血响应式 PWA（绝无假手机边框）。1440×900 桌面端：左侧 232px 简洁导航栏（品牌标、4 个核心视图、深/浅色切换、低调「示例数据」徽章与持卡人资料卡）+ 均衡的 12 列主仪表盘（顶部并排呈现总余额与币种口袋 + 3D 虚拟卡视觉锚点，下方均衡排布快捷转账 + 可搜索交易流水 + 消费迷你图，消除零散空白）。390×844 移动端：利落紧凑的不透明顶栏（<= 56px），首屏直接可见纵向堆叠的余额 + 3D 虚拟卡 + 快捷操作，底部配原生感 64px 4 标签底栏（钱包、卡片、转账、洞察）齐平于同一基线。
- 圆角：利落的金融科技几何比例：真实卡幅比例虚拟卡 20px，仪表盘磁贴与交易容器 14px，币种口袋胶囊与操作按钮 10px，头像与筛选胶囊 999px 全圆。

## 动效语言
- 虚拟银行卡随鼠标指针呈现顺滑的 3D CSS 透视倾斜与镜面扫光（prefers-reduced-motion 下切为干净静态光泽）。
- 执行快捷转账后呈现翡翠绿回执勾选动画与余额滚入更新。

## 视觉与图像风格
精密矢量金融工艺：高质感 CSS/SVG 拉丝黑曜石配天蓝虹彩虚拟银行卡（金属 EMV 芯片 SVG、非接支付波纹图标、细腻地形防伪底纹、可实时掩码/显形的模拟卡号、冻结时的冰霜磨砂蒙层）、带悬停读数的交互式分类消费 SVG 环形图，以及为全部 5 位联系人与 [ACCOUNT_HOLDER] 定制的温暖编辑风 SVG 肖像头像（绝不使用纯字母圆圈）。

## 品牌语气
沉着精准的金融科技质感、高管级信息清晰度与实体卡般的精工打磨。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/mobile-digital-wallet-banking-app · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
