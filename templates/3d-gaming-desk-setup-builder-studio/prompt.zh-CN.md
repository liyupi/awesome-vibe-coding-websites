> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 电竞与创作者桌搭配置工作室

请严格按照以下规范构建该网站。将 [VARIABLES] 替换为你的自有内容，其余设计、结构与交互细节全部保持一致。

## 简介
为 [BRAND] 打造交互式 Three.js 3D 极简创作者与电竞桌搭配置器官网商店，全景呈现模块化 [STUDIO_SERIES] 电动升降桌、[CHAIR_SERIES] 人体工学椅、竖向声学木格栅背景墙与 [LIGHT_SYSTEM] 环境背光 RGB 灯带系统。访客可自由切换桌面材质与尺寸、实时拖动坐站升降桌高度动画、切换多联屏支架布局、调节背景墙氛围 RGB 漫反射预设、搭配桌垫与座椅配色、测算个人人体工学高度，并在底部实时清单购物车中查看透明分项价格与整套组合折扣。

- 目标受众：PC 电竞玩家、软件工程师、视频剪辑师、主播，以及追求高转化 3D 产品选配器的桌面工业硬件品牌。
- 核心目标：让买家在收藏或导出配置清单之前，在实时 3D 场景中直观对比实木与碳纤材质、显示器人体工学布局与 RGB 墙面氛围光效，显著提升整套桌搭组合的转化意向。
- 语气风格：战术级、硬件发烧、凌厉且具工业设计精密感——宛如工业 CAD 工作室与旗舰外设发布会的结合体。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出纯静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 初始化配置：
  - 在 Vite 中配置 `base: './'` 与 `build.sourcemap: false`，确保任意相对路径均可干净部署且不生成 source map。
  - 在 `src/main.tsx` 中引入 `@fontsource/space-grotesk`（500、600、700）、`@fontsource/inter`（400、500、600、700）与 `@fontsource/jetbrains-mono`（400、500、600），并在 `tailwind.config.js` 中分别映射至 `font-display`、`font-sans` 与 `font-mono`。
  - 将全部品牌标签、硬件 SKU、定价、重量、精选套装预设、工程蓝图参数与常见问题集中存放于 `src/content.ts`，以便替换变量时完整更新全站文案。
  - 将 Three.js 暗调工作室转角、声学格栅背景墙、电动升降桌总成、程序化胡桃木/碳纤 CanvasTextures、动态 RGB 墙面洗墙光源、多屏支架形态与人体工学椅拆分为 `src/scene/` 下的独立模块，卸载时完整回收 GPU 资源，并在 WebGL 不可用时自动切换为可交互等距 SVG 降级视图。
  - 对所有价格、尺寸、重量与高度数值启用 `tabular-nums`；在 `html`/`body` 上强制 `overflow-x: clip`，并验证 1440x900 桌面端与 390x844 移动端均实现 0px 横向溢出。

## 变量
- [BRAND] — 桌搭工作室品牌名（默认：「墨石桌造」）。虚构的创作者与电竞工作站硬件品牌名称。
- [STUDIO_SERIES] — 电动升降桌系列名（默认：「隼翼 Pro-S」）。虚构的双电机升降桌架产品系列。
- [CHAIR_SERIES] — 人体工学椅型号（默认：「维克托 Mesh-9」）。虚构的原创几何轮廓人体工学椅名称。
- [LIGHT_SYSTEM] — 环境 RGB 背光系统名（默认：「晕洗 HaloWash Sync」）。虚构的桌沿柔光漫反射背光灯条系统。
- [CONTACT_EMAIL] — 工作室支持邮箱（默认：「studio@monolithdesk.example」）。展示于结账确认卡片与页脚的虚构联系邮箱。
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」并链接至 https://vibefather.ai/t/3d-gaming-desk-setup-builder-studio（默认保留；删除本行即可移除）

以下「页面与区块」中的示例文案均按默认值编写。若你的变量值不同，请按相同篇幅、语气与信息结构改写所有标题、段落、标签与配图说明；布局、配色、字体与动效保持原规范不变。
请将全部文案、图片路径与链接集中维护在单一内容文件（例如 `src/content.ts`）中并按区块索引，确保后续替换内容时无需改动组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-gaming-desk-setup-builder-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
