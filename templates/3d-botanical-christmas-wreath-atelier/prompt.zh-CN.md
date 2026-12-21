> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 3D Botanical Christmas Wreath Atelier

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
打造一个杂志封面风格、Kinfolk 编辑美学的 **Three.js 3D 植物圣诞花环与传承门廊工坊**（'[ATELIER_NAME]'），悬挂于住宅 '[HOUSE_NUMBER]' 上，配以绣有 '[RIBBON_MOTTO]' 的天鹅绒缎带，来自 [SENDER_NAME]。风格采用温暖阳光下的石灰岩、深色高贵的冷杉、香料柑橘与古董黄铜（`#F4EFE6` 温暖的建筑羊皮纸/石灰岩 UI，`#EAE2D3` 亚麻面板卡片，`#1B3B2B` 深色高贵冷杉常青绿，`#8B1E2D` 法国天鹅绒缎带绯红，`#C85A28` 干血橙与肉桂的温暖，`#B68B40` 古董门廊黄铜，`#202724` 编辑炭墨色），架构 22+ 个模块化 TypeScript 文件：(1) **编辑风格建筑联排别墅门廊与可点击 3D 黄铜门环** —— 斜面镶板传承木门，由雕刻石灰岩壁柱框住，扇形窗玻璃气窗，雕刻 `[HOUSE_NUMBER]` 黄铜铭牌，双建筑灯笼壁灯，以及一个功能性的铰链式 **3D 黄铜环形门环**，正好位于花环环的中心（点击会物理摆动门环，伴随逼真的双敲橡木音频与轻柔的花环摇曳！）；(2) **茂盛的程序化 3D 常青花环与 8 种直接放置植物** —— 180+ 个实例化的分层高贵冷杉松针、霜冻桉树叶与缠绕的微型 LED 暖色仙女线，形成厚实的有机花环环；直接在 3D 花环周围点击以添加/移除/重新定位 8 种雕塑感植物（`Dried Blood Orange`、`Cinnamon Bundle`、`Gilded Pinecone`、`Holly Berry Sprig`、`Velvet Bow`、`Antique Brass Bell`、`Star Anise`、`Frosted Cotton Boll`），外加 `Undo`、`Symmetry Mirror Mode` 与 4 个花艺大师预设（`English Heritage`、`Nordic Frosted`、`Spiced Citrus`、`Velvet Candlelight`）；(3) **4 种传承门饰面、3 种灯光氛围与刺绣天鹅绒缎带** —— 切换门色（`Georgian Navy`、`Parisian Cream`、`Hunter Pine`、`Alpine Cedar`），切换 `Morning Frost`（默认明亮的编辑日光！）、`Golden Afternoon` 与 `Candlelit Eve`（点燃灯笼与花环微型 LED！），并沿流动的底部天鹅绒缎带尾端以金色书法动态渲染 `[RIBBON_MOTTO]`；(4) **触感植物与门廊 Web 音频** —— 丰富的空心橡木敲门拟音、清脆的松枝放置沙沙声、微小的古董黄铜铃铛叮当声与宁静的原声冬季竖琴和弦；以及 (5) **可分享的装饰花环 `#gift=` URL、2x 编辑门廊肖像 PNG 与展示 `.webm` 导出** —— 将所有放置的植物、门饰面、灯光与缎带格言编码进 `#gift=`，让朋友打开 YOUR 定制的门廊，敲响黄铜门环以揭示 `[SENDER_NAME]` 的节日贺卡，并下载 2x 印刷级肖像 PNG 或动画 `.webm` 花环短片！

- 受众：室内设计爱好者、花艺创意人、精品房主与礼品赠送者，他们钟爱精致的编辑日光美学而非暗色霓虹。
- 目标：呈现令人惊叹的 Kinfolk 杂志视觉温暖——一个阳光洒落的建筑门廊与茂盛的互动 3D 冷杉花环，感觉真正手工制作。
- 基调：平静、触感建筑优雅：阳光下的石灰岩、芬芳的常青与香料橙、古董黄铜五金，以及永恒的衬线优雅。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：three（MIT）、@types/three（MIT）、lucide-react（ISC）、@fontsource/cormorant-garamond（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → 静态文件输出到 `dist/`。无后端、无服务器代码、无外部 API。
- 设置：
  - 配置 vite.config.ts，设置 base: './' 和 build: { sourcemap: false }。将 three 拆分为独立的 vendor chunk。
  - 在 src/main.tsx 中本地打包纯拉丁字符的 @fontsource/cormorant-garamond（500、600、700）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 在 src/atelier/ 下架构 22+ 个模块化 TypeScript 文件（doorwayBuilder.ts 镶板建筑门，含 4 种饰面主题、石灰岩门框、黄铜门牌、灯笼壁灯与可活动摆动的黄铜门环，wreathFoliage.ts 180+ 实例化贵族冷杉枝条、银叶桉树叶、微型 LED 灯串与金绣动态天鹅绒缎带尾，botanicalItems.ts 为全部 8 种装饰物生成程序化 3D 网格——带半透明果肉画布纹理的柑橘轮片、扎好的肉桂捆、层叠松果、冬青浆果、天鹅绒蝴蝶结、黄铜铃铛、八角与棉花蒴果，wreathPresets.ts 4 个精选花艺预设，wreathEngine.ts Three.js 控制器，含 pixelRatio <= 1.5、OrbitControls、射线检测环形放置 + 门环点击物理与 3 种灯光氛围）、src/audio/（atelierAudio.ts Web Audio 空心橡木敲门声、植物放置笔刷声、微小铃铛叮当声与轻柔原声竖琴 + MediaStreamDestination）、src/store/（wreathStore.ts 含 #gift= 完整状态编码/解码）、src/exporters/（exportWreath.ts 2x 编辑级门廊肖像 PNG 与 Showcase WebM），以及 src/components/（AtelierHeader.tsx、WreathViewport.tsx、BotanicalPaletteDock.tsx、RibbonGiftDrawer.tsx、DoorKnockGreetingModal.tsx、ExportModal.tsx）。
  - 打开时立即呈现阳光下的 'Golden Winter Afternoon' 灯光氛围，'Georgian Navy' 门廊上已预先布置好 'English Heritage' 花艺花环（干橙片、松果、冬青、天鹅绒蝴蝶结与柔和 LED），并显示微妙的 'Click Wreath to Decorate · Tap Knocker to Greet' 提示。
  - 当 WebGL2 不可用时，包含一个插画风格的植物 Canvas2D 回退方案，零控制台错误、零日历年份、零 <a href='./'> 链接。
  - 在 Playwright 中于 1440x900、1920x1080、390x844 移动端以及 prefers-reduced-motion 下彻底验证：点击花环环体放置装饰物，点击 3D 黄铜门环打开贺卡，切换全部 4 种门色与 3 种灯光氛围，自定义缎带格言，测试 #gift= URL，并验证 PNG/WebM 导出弹窗。

## 变量
- [ATELIER_NAME] — 植物工作室标题（默认：“Kensington Florist”）。虚构的编辑风格花艺品牌名
- [RIBBON_MOTTO] — 刺绣缎带文字（默认：“JOY & WARMTH · THE ASHFORDS”）。绣在花环天鹅绒缎带上的金色书法字
- [SENDER_NAME] — 寄件人签名（默认：“Eleanor & Henry”）。签在敲门问候卡上
- [HOUSE_NUMBER] — 黄铜门牌（默认：“No. 24”）。花环上方的经典联排住宅门牌号
- [CREDIT] — 在页脚保留一个小的“Template by VibeFather”链接，指向 https://vibefather.ai/t/3d-botanical-christmas-wreath-atelier（默认：是；删除此行即可移除）

“页面与区块”下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/3d-botanical-christmas-wreath-atelier?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
