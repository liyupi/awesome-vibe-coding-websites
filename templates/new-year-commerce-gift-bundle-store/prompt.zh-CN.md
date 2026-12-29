> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 新年礼盒定制电商商店

请严格按照下方规范构建本网站。用你自己的内容替换 `[VARIABLES]`，其余布局、设计系统与交互全部保持一致。

## 简介
为 `[BRAND]` 打造一座高转化、温暖纸质感的新年礼盒与季节限定礼组旗舰电商站，呈现源自 `[CITY]` 的 `[COLLECTION_NAME]`。页面融合暖羊皮纸画报美学与交互式五格「自选礼盒工坊」（Build-Your-Gift-Box）、实时阶梯满减进度条（`[TIER_ONE_RULE]` 与 `[TIER_TWO_RULE]`）、完全基于访客本地时钟动态计算的滚动发货倒计时横幅（严禁任何硬编码公历年份或固定日期）、精选现货礼盒列表、深漆木色工坊溯源区块，以及支持 `localStorage` 持久化的侧滑购物袋抽屉（含优惠码测试、真丝礼盒包装开关与可打印订单收据预览）。所有品牌文案、商品 SKU、礼盒预设、满减门槛、优惠码、买家评价与常见问题均集中存放在单个 `src/content.ts` 文件中，便于五分钟内快速替换上架。

- 目标受众：注重仪式感与开箱质感的节日送礼买家、宴请主人以及精品企业礼品采购负责人。
- 核心目标：通过五格礼盒可视化拼配与实时阶梯满减引导，提升客单价并推动买家突破满 $120 享 15% 折扣与满 $200 享 25% 折扣门槛，完成个性化礼品订单收据预览。
- 品牌语气：温暖、富有触感且克制考究的奢华画报气质——提供具体的产地风味、材质克重与工艺细节，杜绝喧闹廉价的促销叫卖感。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build: { sourcemap: false }`，确保静态资源全部相对路径加载且不生成 source map。
  - 在 `src/main.tsx` 中直接引入自托管字体包 `@fontsource/cormorant-garamond`（500、600、700）、`@fontsource/plus-jakarta-sans`（400、500、600、700）与 `@fontsource/jetbrains-mono`（400、500、600）。
  - 在 `src/index.css` 中定义暖羊皮纸、仪式朱砂红、香槟金、深漆木褐与草木鼠尾草绿 CSS 变量，并配备专用于订单收据弹窗整洁打印的 `@media print` 样式表。
  - 将全部商店品牌信息、倒计时提示文案、5 个礼盒卡槽及其各 3 款手作单品变体（共 15 个 SKU）、3 套一键礼盒预设、4 款现货精选礼组、阶梯满减规则、优惠码、工坊工艺支柱、买家评价与 FAQ 条目集中维护在 `src/content.ts` 中，确保五分钟内完成换皮。
  - 在 `src/lib/sound.ts` 中使用纯 Web Audio API 合成细腻的触感交互音效（纸张轻点声、黄铜抽屉拨动声、解锁满减档位的香槟金三和弦清音、火漆印章确认轻响），严格在首次用户手势后初始化，并在顶栏提供持久化静音开关。
  - 将当前自选礼盒配置、购物袋商品列表、真丝礼盒包装开关、已使用优惠码与音效静音偏好通过带命名空间的键持久化至 `localStorage`。

## 变量
- `[BRAND]` — 商店品牌名称（默认：「藏红与金物造」）。虚构的高端礼赠与手作器物商号。
- `[COLLECTION_NAME]` — 季节限定礼盒系列名（默认：「新年雅藏礼盒系列」）。不含任何公历年份的节日企划标题。
- `[CITY]` — 工坊旗舰城市（默认：「杭州」）。虚构的工作室总部与礼盒发运城市。
- `[TIER_ONE_RULE]` — 第一档满减规则（默认：「满 $120 立享 85 折（省 15%）」）。第一阶梯满额门槛与折扣力度。
- `[TIER_TWO_RULE]` — 第二档满减规则（默认：「满 $200 立享 75 折（省 25%）」）。第二阶梯满额门槛与折扣力度。
- `[CREDIT]` — 在页脚保留一行小号 "Template by VibeFather" 署名链接，指向 https://vibefather.ai/t/new-year-commerce-gift-bundle-store（默认开启；删除本行即可移除）

下方「页面与区块」中的示例文案均基于默认值撰写。若你的变量取值不同，请按相同字数、语气与结构重写全部标题、段落、标签与配图说明；布局、配色、字体与动效保持不变。
请将所有文案、图片路径与链接统一维护在一个内容文件（如 `src/content.ts`）中并按区块分键，方便后续无需改动组件即可直接替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/new-year-commerce-gift-bundle-store?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
