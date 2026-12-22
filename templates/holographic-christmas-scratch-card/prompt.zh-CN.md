> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 全息圣诞刮刮卡

严格按照以下说明构建此网站。请将 [VARIABLES] 替换为你自己的值，其余内容保持不变。

## 简介
打造一座极富触感、如珠宝盒般奢华的**全息烫金圣诞刮刮礼卡藏馆**（「[MINT_NAME]」），由 [SENDER_NAME] 专属赠予 [RECIPIENT_NAME]，内藏终极惊喜「[GRAND_PRIZE]」以及另外两份神秘节日礼遇。整体视觉致敬巴黎定制金属烫金印钞工坊陈列于黑曜丝绒托盘的质感（`#0B0A10` 黑曜丝绒陈列托盘、`#171522` 藏品抽屉磨砂玻璃、`#F5D076` 滚边 24K 黄铜刮奖硬币与玑镂金丝边框、`#E11D48` 绯红丝绸缎带火漆印、`#9CF6FF` / `#E879F9` / `#FDE047` 随指针响应的棱镜全息衍射光泽、`#F8F5EE` 镌刻象牙白文案），采用 22 个以上模块化 TypeScript 文件精心架构：(1) **带棱镜全息箔与玑镂花纹的 3D 倾斜藏品礼卡** — 质感厚重的节日礼卡，随指针 X/Y 移动顺滑呈现 3D 倾斜与多段镜面彩虹棱镜折射流光，饰以精雕冬青植物与星芒玑镂线条、收礼人铭牌（`专属敬呈 [RECIPIENT_NAME]`）以及 3 枚浮雕压纹金属刮奖徽章（`礼遇 I · 暖心小确幸`、`礼遇 II · 双人奇遇`、`礼遇 III · 终极惊喜`）；(2) **像素级物理黄铜硬币刮擦引擎** — 自定义动态滚边黄铜节日硬币，刮擦时紧随用户的鼠标/触控轨迹，精准刮除高分辨率 Canvas2D 拉丝金属箔纹理（采用 `destination-out` 不规则币缘刮口与金属反光！），实时计算每枚徽章的精确刮开百分比，同时生成受重力驱动飘落并带翻滚高光反射的金属箔碎屑，一旦某枚徽章刮开达到 62% 即刻绽放庆祝星芒彩纸雨并点亮金色完成徽章（另配备一键「揭晓余下礼遇」无障碍辅助按钮！）；(3) **5 款典藏奢华箔面版本与互动丝绒托盘** — 实时切换 `极光全息箔`、`24K 纯金箔`、`红丝绒宝石箔`、`极地铂金箔` 与 `祖母绿星芒箔`（每种版本均同步重塑礼卡全息着色器、徽章合金纹理与丝绒布光！），深色丝绒托盘上伴随细腻飘落的微雪光尘；(4) **逼真 Web Audio 金属箔刮擦沙沙拟音与竖琴庆典和弦** — 对滑动速度敏感的带通滤波粉红/白噪声刮擦沙沙声，听起来宛如真实硬币刮过涂层金属箔，并配有硬币轻碰拾取声，每揭晓一份礼遇奏响璀璨竖琴与钢片琴庆祝和弦（三份全部揭晓时更奏响盛大终章和弦！）；(5) **礼卡定制创作模式、未刮开 `#gift=` 分享链接与 2x 典藏 PNG / 刮奖 `.webm` 导出** — 自由撰写 3 份隐藏礼遇标题、副标题、[RECIPIENT_NAME]、[SENDER_NAME]、私密结语寄语与箔面版本；点击「封存并复制未刮开链接」，让收礼人打开即见完好封存、等待亲手刮开的崭新礼卡，还可导出 2x 高清典藏礼卡 PNG 与动态刮奖揭晓 `.webm` 视频！

- 目标受众：情侣、好友、家人以及精品品牌，寻找一款开箱即令人心动、零门槛上手、一拖动硬币便带来满满惊喜感的互动圣诞礼卡。
- 核心目标：缔造网页端最具触觉满足感的刮刮卡体验——棱镜金属倾斜流光、清脆硬币刮擦声、飘落金属碎屑，以及刮开后呈现的真挚秘密礼遇。
- 品牌基调：高级定制印钞工坊工艺——深邃丝绒展陈、璀璨虹彩全息闪耀、沉实黄铜手感与欢欣的节日期待感。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包纯拉丁字集 @fontsource/cormorant-garamond (600, 700)、@fontsource/plus-jakarta-sans (400, 500, 600, 700) 与 @fontsource/jetbrains-mono (400, 500)。
  - 将 22 个以上模块化 TypeScript 文件清晰划分至以下目录：src/editions/（foilEditions.ts 5 套奢华箔面色板、全息渐变角度与徽章合金预设）、src/scratch/（foilTextureGen.ts 程序化拉丝金属箔 + 压纹冬青浮雕画布生成器、ScratchZoneCanvas.tsx 像素级 destination-out 硬币刮擦 + 覆盖率 % 计算器 + 62% 自动全显触发、FoilParticleOverlay.tsx 重力驱动翻滚金属碎屑与庆祝星芒粒子、BrassCoinCursor.tsx 跟随拖拽角度的 3D 立体滚边节日硬币）、src/card/（GuillocheFrameSvg.tsx 精密矢量节日玑镂花丝边框、HoloCardStage.tsx 指针驱动 3D 倾斜 + 棱镜镜面衍射层 + 3 枚刮奖徽章 + 终极礼遇缎带横幅）、src/audio/（scratchAudio.ts 速度调制带通箔面沙沙拟音、黄铜硬币叮当声、竖琴揭晓铃音与 3/3 节日终章和弦 + MediaStreamDestination）、src/store/（cardStore.ts 支持 #gift= 编解码，分享链接默认以未刮开封存状态打开）、src/exporters/（exportScratchCard.ts 支持封存/揭晓双态 2x 典藏礼卡 PNG 与动态刮奖揭晓 WebM 导出），以及 src/components/（VaultHeader.tsx、EditionSwitcher.tsx、GiftVaultDrawer.tsx、FinaleVoucherBanner.tsx、ExportModal.tsx）。
  - 首屏直接展示居中陈列于深色丝绒托盘上的「极光全息箔」版本，其中 1 枚徽章带有一角若隐若现的微刮预览（约 15% 闪耀露出）或保持完好闪耀，旁侧悬浮一枚极具吸引力的黄铜硬币与克制的「拖动黄铜硬币开始刮奖」提示，使触感互动方式一目了然。
  - 确保完整支持鼠标、触控（刮奖区域设置 `touch-action: none`）与键盘/按钮揭晓操作，零控制台报错、零公历年份、零 <a href='./'> 链接。
  - 在 Playwright 中于 1440x900、1920x1080、390x844 移动端及 prefers-reduced-motion 环境下全面验证：实际拖动指针划过刮奖区域验证箔层擦除与揭晓百分比上升、切换全部 5 种箔面版本、自定义全部 3 份礼遇、测试重新封存与 #gift= URL 解码，并验证 PNG/WebM 导出弹窗。

## 变量
- [MINT_NAME] — 奢华礼卡工坊名称（默认值：「流光印记工坊」）。原创精品节日礼卡工坊名
- [RECIPIENT_NAME] — 收礼人姓名（默认值：「知夏」）。压印在全息礼卡上的收礼人姓名
- [SENDER_NAME] — 赠礼人署名（默认值：「星言」）。在圣诞礼卡上落款的赠礼人
- [GRAND_PRIZE] — 第三份终极惊喜礼遇（默认值：「雪山午夜温泉双人私汤之旅」）。隐藏在第三枚金属箔徽章下的终极大奖
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」链接至 https://vibefather.ai/t/holographic-christmas-scratch-card（默认：保留；删除此行即可移除）

「页面与区块」中的文案均针对默认值编写。若你的变量值不同，请按相同长度、语气与结构重写每一处标题、段落、标签和图像文案。布局、色彩、字体排版与动效保持原样不变。
将所有文案、图片路径与链接集中存放在单个内容文件（例如 `src/content.ts`）中并按区块分键管理，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/holographic-christmas-scratch-card?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
