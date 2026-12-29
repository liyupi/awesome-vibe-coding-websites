> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 复古理发与造型预约小程序

严格按照以下规范构建本网站。将 [VARIABLES] 替换为你自己的内容，其余设计、布局与交互保持不变。

## 简介
面向 [NEIGHBORHOOD] 的 [BRAND] 打造的移动端优先经典理发店与主理造型师椅位预约小程序。在 `<=640px` 移动端视口下以原生全屏无边框形态运行，在桌面端（`1440x900`）则置于简洁中性的建筑感移动展示框中，并配备实时场景控制栏。核心功能包括支持自动叠加时长与折扣的理发/胡须护理组合菜单、带实时椅位空闲指示灯的主理理发师作品卡片、触感清晰的相对日期与时段预约网格、暖纸穿孔预约提醒票据，以及基于 `localStorage` 持久化的 8 次理发集章积分卡。

- 目标受众：独立理发店、手工男士理容馆、精品造型沙龙，以及交付本地生活预约小程序与移动 Web 应用的独立开发者。
- 产品目标：打造辨识度极强的暗黑编排与暖纸质感理容预约小程序，确保项目打包、选理发师、选时段、提醒切换与到店集章等完整流程在首次点击即可端到端跑通，且零外部素材依赖。
- 语气与气质：克制、温润、手作传承理容美学——从容的编辑衬线质感与利落的现代预约精度相融合。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 初始化配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build.sourcemap: false`。
  - 在 `src/main.tsx` 中本地引入 `@fontsource/cormorant-garamond`（500、600、700）、`@fontsource/plus-jakarta-sans`（400、500、600、700）与 `@fontsource/jetbrains-mono`（400、500、600）。
  - 在 `src/content.ts` 中集中管理品牌变量（[BRAND]、[BRAND_SLUG]、[NEIGHBORHOOD]、[MEMBER_NAME]、[SHOP_ADDRESS]）、6 项理容服务、4 位虚构主理理发师及椅位排班、预置的待到店预约单，以及初始 6/8 次集章卡数据。
  - 创建 `src/components/GroomingArt.tsx`，纯代码绘制原创 SVG 视觉资产：交叉剃刀与桤木叶品牌徽章、4 枚各具特色的暗调明暗版画风主理理发师 SVG 肖像徽章（精雕匠人侧影，严禁使用纯首字母圆圈）、3 幅发型/胡须几何轮廓示意图（渐层修剪、经典偏分、立体修须）、浮雕火漆集章图案，以及几何风 SVG 到店核销码。
  - 创建 `src/utils/sound.ts`，基于 Web Audio API 在用户首次交互后合成轻柔克制的剪刀轻响、暖纸票据滴答声与皮革盖章闷响，并通过显眼的静音/开启开关控制。
  - 将所选服务组合、已确认预约、提醒偏好、集章次数、免单券状态与会员理容偏好持久化至 `localStorage` 的 `[BRAND_SLUG]_booking_v1` 键下，并提供一键重置演示数据操作。

## 变量
- [BRAND] — 理发店名称（默认：「木刃理容室」）。展示在首屏抬头与暖纸预约票据上的虚构匠心理发店名。
- [BRAND_SLUG] — 存储与应用标识（默认：`alder-blade`）。用于 `localStorage` 键名与核销码前缀的小写标识符。
- [NEIGHBORHOOD] — 门店街区（默认：「西岸拱廊街区」）。展示在理发店标题下方的虚构街区名。
- [MEMBER_NAME] — 会员姓名（默认：「陈明远」）。印制在预约凭证与集章卡上的虚构常客姓名。
- [SHOP_ADDRESS] — 门店地址（默认：「铸坊路 412 号 3 室」）。印制在暖纸预约提醒票据上的虚构街道地址。
- [CREDIT] — 在页脚保留一处小号 "Template by VibeFather" 链接指向 https://vibefather.ai/t/barber-grooming-chair-booking-mini-app（默认：yes；删除本行即可移除）

以下「页面与区块」中的示例文案均基于默认值撰写。若你修改了变量值，请同步改写所有标题、段落、标签与配图描述，保持相同的篇幅、语气与结构；布局、配色、字体与动效规范保持不变。
请将全部文案、素材路径与链接集中在同一份内容文件（例如 `src/content.ts`）中按区块组织，方便后续在不改动组件代码的情况下直接替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/barber-grooming-chair-booking-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
