> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 全息圣诞刮刮卡

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
打造一个极具触感、珠宝盒般的奢华**全息烫金刮刮乐圣诞礼品卡金库**（'[MINT_NAME]'），专为 [RECIPIENT_NAME] 打造、由 [SENDER_NAME] 送出，隐藏特等惊喜 '[GRAND_PRIZE]' 以及另外两份秘密节日礼物。风格仿若在黑曜石天鹅绒上定制的巴黎金属烫金铸币（`#0B0A10` 天鹅绒展示托盘、`#171522` 收藏抽屉玻璃、`#F5D076` 铣削 24K 黄铜刮擦硬币与金银丝边框、`#E11D48` 绯红丝带封签、`#9CF6FF` / `#E879F9` / `#FDE047` 指针响应式棱镜全息烫金衍射、`#F8F5EE` 雕刻象牙白文案），架构 22+ 个模块化 TypeScript 文件：(1) **带棱镜全息烫金与扭索金银丝细工的 3D 倾斜收藏卡** —— 逼真的厚重卡纸节日贺卡，随指针 X/Y 倾斜平滑响应，呈现多段高光棱镜彩虹光泽、雕刻植物冬青与星芒扭索纹样、收件人横幅（`RESERVED FOR [RECIPIENT_NAME]`），以及 3 枚雕塑感浮雕金属刮刮乐徽章（`Gift I · Cozy Treat`、`Gift II · Shared Adventure`、`Gift III · Grand Surprise`）；(2) **像素级精准的实体黄铜硬币刮擦引擎** —— 自定义动画铣削黄铜节日硬币，在刮擦时跟随用户的指针/触摸，侵蚀高分辨率 Canvas2D 拉丝烫金纹理（`destination-out` 不规则硬币边缘笔尖 + 金属闪光！），实时计算每枚徽章的精确已刮开百分比，生成受物理驱动下落的金属烫金碎屑并带有翻滚镜面反射，并在徽章达到 62% 已刮开的瞬间触发庆祝星芒彩纸雨 + 金色对勾徽章（另有一键 `Reveal Remaining` 辅助功能以提升可访问性！）；(3) **5 款收藏级奢华烫金版本与交互式天鹅绒托盘** —— 可在 `Prismatic Aurora Holo`、`24K Gold Bullion`、`Ruby Velvet Foil`、`Arctic Platinum` 和 `Emerald Starburst` 之间实时切换（每一款都会改变卡片烫金着色器、徽章合金纹理和天鹅绒灯光！），并伴有暗色托盘上细微飘移的雪花微粒；(4) **逼真的 Web Audio 烫金刮擦砂砾拟音与竖琴号角** —— 速度敏感的带通滤波粉红/白噪声刮擦砂砾声，听起来就像硬币刮擦乳胶烫金，另有硬币叮当拾音，以及每次礼物揭晓时闪耀的竖琴与钢片琴庆祝和弦（当 3 枚全部刮开时还有盛大终场和弦！）；以及 (5) **礼物创建模式、未刮开的 `#gift=` 分享链接与 2x 收藏级 PNG / 揭晓 `.webm` 导出** —— 编写全部 3 个隐藏奖品、副标题、`[RECIPIENT_NAME]`、`[SENDER_NAME]`、个人结尾留言和烫金版本；点击 `Seal & Copy Un-Scratched Link`，让收件人收到一张崭新密封、可直接刮开的卡片，或导出 2x 高 DPI 收藏卡 PNG 和动画刮擦揭晓 `.webm` 视频！

- 受众：情侣、朋友、家庭和精品品牌，寻求一张令人无法抗拒、零摩擦的交互式圣诞礼品卡，让收件人在拖动硬币的瞬间就感到愉悦。
- 目标：在网络上创造最具触感满足感的刮刮乐时刻——棱镜金属倾斜、清脆的硬币砂砾声、飘落的烫金粉尘，以及下方揭晓的暖心秘密礼物。
- 基调：定制奢华铸币工艺：天鹅绒般的暗色呈现、耀眼的虹彩烫金微光、黄铜的触感分量，以及欢乐的节日期待感。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/cormorant-garamond（OFL-1.1）、@fontsource/plus-jakarta-sans（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 配置 vite.config.ts，设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包纯拉丁字符的 @fontsource/cormorant-garamond（600、700）、@fontsource/plus-jakarta-sans（400、500、600、700）和 @fontsource/jetbrains-mono（400、500）。
  - 在 src/editions/（foilEditions.ts 5 种奢华箔纸调色板、全息渐变角度与徽章合金预设）、src/scratch/（foilTextureGen.ts 程序化拉丝金属箔 + 浮雕冬青浮雕画布生成器、ScratchZoneCanvas.tsx 像素级精确的 destination-out 硬币刮擦 + 覆盖率 % 计算器 + 62% 时自动弹出、FoilParticleOverlay.tsx 重力驱动的翻滚金属碎片与庆祝星爆、BrassCoinCursor.tsx 跟随拖拽角度的 3D 阴影铣削节日硬币）、src/card/（GuillocheFrameSvg.tsx 华丽精密矢量节日花丝、HoloCardStage.tsx 指针响应式 3D 倾斜 + 棱镜高光衍射层 + 3 个刮擦徽章 + Grand Finale 丝带横幅）、src/audio/（scratchAudio.ts 速度调制的带通箔纸砂砾拟音、黄铜硬币叮当声、竖琴揭示铃声与 3-of-3 节日终曲和弦 + MediaStreamDestination）、src/store/（cardStore.ts 含 #gift= 编码/解码，默认共享链接为未刮擦的密封状态）、src/exporters/（exportScratchCard.ts 2x 收藏卡 PNG，含密封/揭示两种状态 + 动画 Scratch-Reveal WebM）和 src/components/（VaultHeader.tsx、EditionSwitcher.tsx、GiftVaultDrawer.tsx、FinaleVoucherBanner.tsx、ExportModal.tsx）中架构 22+ 个模块化 TypeScript 文件。
  - 立即打开 'Prismatic Aurora Holo' 版本，在深色天鹅绒托盘上居中整洁，1 个徽章挑逗性地边角刮损（约 15% 闪光预览）或完好闪亮，配有诱人的浮动黄铜硬币和微妙的 'Drag Brass Coin to Scratch' 提示，使触觉交互一目了然。
  - 确保完整的鼠标、触摸（刮擦区域上 `touch-action: none`）和键盘/按钮揭示支持，零控制台错误，零日历年，零 <a href='./'> 链接。
  - 在 Playwright 中于 1440x900、1920x1080、390x844 移动端和 prefers-reduced-motion 下彻底验证：物理拖动指针穿过刮擦区域以验证箔纸侵蚀和揭示百分比上升，切换所有 5 种箔纸版本，自定义所有 3 个礼物，测试 Re-Seal 和 #gift= URL 解码，并验证 PNG/WebM 导出模态框。

## 变量
- [MINT_NAME] — 奢华卡片铸造标题（默认：“Atelier Lumiere”）。虚构的精品节日贺卡工坊
- [RECIPIENT_NAME] — 贺卡收件人姓名（默认：“Chloe”）。收件人姓名以浮雕工艺呈现于全息贺卡之上
- [SENDER_NAME] — 礼物寄件人签名（默认：“Liam”）。在圣诞贺卡上签名的寄件人
- [GRAND_PRIZE] — 第三份重磅惊喜礼物（默认：“Midnight Alpine Hot-Springs Getaway”）。在第三枚箔金徽章下揭晓的重磅礼物
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/holographic-christmas-scratch-card（默认：是；删除此行即可移除）

“页面与区块”下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接集中放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/holographic-christmas-scratch-card?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
