> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 奢华悬崖生态度假村融资演示文稿

请严格按照下方规范构建本网站。将 [VARIABLES] 替换为你自己的内容，其余视觉、布局、交互与工程规范保持不变。

## 简介
为 [SPONSOR_GROUP] 发起、坐落于 [REGION] 的虚构超奢华悬崖海岸生态秘境度假村 [BRAND] 打造的 12 页 16:9 建筑画册风投资融资演示文稿。将收藏级暖纸质感建筑专著美学与机构级酒店承销财务分析深度融合：配备完整键盘/点击/触控滑动演讲控制体系、幻灯片总览缩略网格、带实时计时器的演讲备注抽屉、16:9 打印导出 PDF 模式、三张风格统一的海岸石灰岩建筑摄影，以及四套交互沙盒——涵盖地形等高线总平图、触感材料与 FF&E 样板库、RevPAR × 入住率 × ADR 财务敏感度模型及五年期 IRR 现金流瀑布图。

- 目标受众：审阅募资方案的酒店私募股权投资委员会、家族办公室不动产负责人、主权开发伙伴与奢华度假项目绿色债贷款机构。
- 核心目标：在静谧克制的交互式 16:9 演示体验中，清晰传达不可复制的海岸地形稀缺性、建筑工艺质感、离网再生基础设施韧性与具备下行保护的机构级回报表现。
- 语气风格：沉稳、机构级、建筑专著式的克制格调；严谨精准的财务承销数字搭配内敛优雅的海岸奢华氛围。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：react (MIT)、react-dom (MIT)、lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中设置 `base: './'` 与 `build: { sourcemap: false }`，确保静态资源与图片在任意子路径下稳定加载且不输出 source map。
  - 在 `src/main.tsx` 中引入 `@fontsource/cormorant-garamond`（500、600、700）、`@fontsource/plus-jakarta-sans`（400、500、600）与 `@fontsource/jetbrains-mono`（400、500），并在 `tailwind.config.js` 中映射为 `font-serif`、`font-sans` 与 `font-mono`。
  - 将「素材」节中列出的 3 张由 VibeFather 生成的 WebP 建筑照片下载至 `public/images/`（`cliffside-sanctuary-hero.webp`、`travertine-pavilion-suite.webp`、`thermal-bathhouse-courtyard.webp`），通过相对路径 `./images/<file>` 引用，并在 `ASSETS.md` 中完整登记。
  - 将全部品牌变量、12 页标题文案、演讲者备注、竞品对标、地形等高线分区、FF&E 材料样板、昼夜疗愈动线、RevPAR 默认参数、五年 IRR 情景与资本结构层级集中保存在单一强类型模块 `src/content.ts` 中。
  - 实现专用 `@media print` 样式表，采用 `@page { size: 16in 9in; margin: 0; }` 与 `print-color-adjust: exact`，隐藏所有交互式 HUD 控件，并渲染离屏打印堆叠容器中的全部 12 页幻灯片（每页精确一页 16:9 画布并设置 `break-after: page`）。
  - 完整响应 `prefers-reduced-motion: reduce`：关闭切页滑动位移与图表过渡动画，同时保持全部交互控件、摄影作品与 SVG 图解立即可见。

## 变量
- [BRAND] — 秘境度假村名称（默认：「曦岚秘境」）。贯穿封面徽章、画册页眉与财务模型的虚构奢华海岸生态度假村名称。
- [REGION] — 海岸地理区域（默认：「爱琴海基克拉泽斯海岸」）。展示于封面、投资论点与地形总平图中的海岸带或半岛地名。
- [SUBTITLE] — 画册封面副标题（默认：「38 席悬崖石灰岩生态度假村与天然温泉秘境」）。展示于第 01 页的精炼建筑定位语。
- [SPONSOR_GROUP] — 开发发起机构（默认：「奥瑞利亚海岸资本」）。展示于资本结构与收尾募资页的虚构酒店投资发起方名称。
- [CONTACT_EMAIL] — 投资者关系邮箱（默认：`ir@solara-sanctuary.example`）。展示于第 12 页的虚构投资者关系联系邮箱。
- [CREDIT] — 在页脚保留小号 "Template by VibeFather" 链接指向 https://vibefather.ai/t/luxury-eco-resort-investment-pitch-deck（默认：是；删除本行即可移除）

下方「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按相同长度、语气与结构重写每一条标题、正文、标签与图示内容；布局、配色、字体与动效规范保持不变。
请将所有文案、图片路径与链接集中保存在单一内容文件（例如 `src/content.ts`）并按区块键名组织，便于后续替换内容而无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/luxury-hospitality-resort-pitch-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
