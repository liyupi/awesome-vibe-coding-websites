> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 北欧机械降临历

请严格按照以下说明构建本网站。将 [VARIABLES] 替换为你自己的内容，其余部分保持不变。

## 简介
由 [WORKSHOP_NAME] 匠心制作、献给 [RECIPIENT_NAME] 并由 [SENDER_NAME] 亲手编排的博物馆级**瑞士北欧风 24 格机械木构降临历与互动珍藏柜**（「[EDITION_TAG]」）。整体视觉秉持沉静克制的斯堪的纳维亚建筑美学（`#F4EFE6` 暖北欧画廊日光底色、`#E5D3B3` 细腻北欧白桦木柜体、`#C8A055` 车削拉丝黄铜拉手与镶嵌编号、`#3F5E4D` 哑光杜松鼠尾草绿点缀、`#B84233` 柔和越橘红火漆印点、`#1E2421` 利落炭墨文字），构筑一座触感绝佳的机械木柜：（1）**雕塑感 24 格互动木构珍藏柜（第 01 日 → 第 24 日）**——精巧排布的建筑级木盒网格，呈现清晰的榫卯阴影层次、细腻程序化木纹肌理、车削黄铜拉钮与黄铜日期铭牌（`01` 至 `24`，其中第 `24` 日为宏阔的双倍宽压轴终章大抽屉！），搭配真实的弹簧阻尼滑出动画以及木槽摩擦与黄铜锁扣清脆咔哒声 Web Audio 拟音；首次加载即贴心微启 3 只精选展示抽屉（`01`、`07`、`14`），隐约露出微光微缩挂件，并在右侧「珍藏品鉴台」中清晰展示第 `07` 日细节，让首屏一眼尽览 24 格柜体建筑美学与抽屉内藏的精巧惊喜！（2）**24 件独一无二的微缩互动珍藏品**——第 `01–24` 日的每一格内均精心藏入一枚专属矢量/Canvas 微缩藏品，并在右侧品鉴台中支持互动赏玩：动态旋转摩拉维亚星、互动雪花对称赏析器、北境冬夜星图、北欧热红酒 Glögg 香料食谱卡、可敲响的迷你黄铜铃铛、烛光木窗、白桦木驯鹿、温暖针织提花纹样、手写冬日短诗，以及可自定义专属礼券抽屉（第 `12` 日与第 `24` 日）；（3）**内置 24 音木质马林巴与八音盒圣诞颂歌音序器**——每一只抽屉（`01–24`）均对应一枚调音精准的共鸣木质马林巴音条（由 `Web Audio` 敲击木条合成，散发温润木质泛音！）；拉开抽屉即奏响对应乐音，底部雅致的黄铜 **`奏响 24 日颂歌`** 控制条可随 3 首精选节日马林巴曲目节拍，驱动金色光浪依次扫过整座柜格（亦支持自由即兴弹奏！）；（4）**4 种建筑木饰面与礼赠创作者工坊**——在 `北欧白桦`、`熏制核桃`、`杜松青漆` 与 `午夜松木` 四种材质间无缝切换；展开「礼赠创作者抽屉」即可自由编辑收礼人、送礼人以及 24 只抽屉中任意一格的标题、寄语与礼券，并生成零后端的**可分享 `#gift=` 降临历链接**（可选以「全封缄」状态寄出，让收礼人从 `0/24` 逐日亲启！）；以及（5）**2x 珍藏降临历海报 PNG 与音乐木柜巡礼 WebM 导出**——支持导出画廊级 2x 建筑海报（完整收录 24 日图景与题词），或录制 15 秒马林巴颂歌伴奏下抽屉依次绽开的动态 WebM 影片！

- 目标受众：注重设计品味的送礼者、家庭、远程团队与热爱斯堪的纳维亚手作工艺的藏家，寻求一份令人铭记的 24 天互动圣诞倒数礼物。
- 建设目标：传递纯粹的建筑手作愉悦——拉开温润木屉、敲响调音马林巴琴键、逐一发现 24 份量身定制的冬日珍藏，让访客瞬间萌生亲手定制并寄出专属降临历的冲动。
- 风格基调：沉静、富于触感的斯堪的纳维亚工业工艺——暖日光白桦、拉丝黄铜精密质感、利落瑞士排版与温润木质原声共鸣。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包纯拉丁字集 @fontsource/fraunces (500, 600, 700)、@fontsource/plus-jakarta-sans (400, 500, 600, 700) 与 @fontsource/jetbrains-mono (400, 500)。
  - 按 16+ 模块化 TypeScript 文件组织架构：src/data/（adventDays.ts 完整收录全部 24 天的原创手工数据，涵盖类别、标题、微缩母题键、暖心寄语、冬日贴士/食谱/短诗、音阶音高与可选礼券徽章；woodFinishes.ts 定义 4 套建筑木饰面配色方案）、src/craft/（miniatureArt.tsx 打造 24 款精致可点击交互的 SVG/Canvas 微缩珍藏品；posterExporter.ts 实现 2x 珍藏海报 PNG 与 60fps Canvas2D 音乐木柜 WebM 录制）、src/audio/（marimbaAudio.ts 实现程序化 Web Audio 木质马林巴共鸣器、逼真抽屉木槽滑动摩擦与黄铜锁扣声、3 首节日颂歌序列及 MediaStreamDestination 音频采集）、src/store/（adventStore.ts 负责 #gift= URL 编解码、已开抽屉集合与自定义内容覆盖），以及 src/components/（CabinetHeader.tsx、AdventCabinetGrid.tsx、DrawerCell.tsx、KeepsakeInspector.tsx、MarimbaBar.tsx、GiftEditorDrawer.tsx、ShareExportModal.tsx）。
  - 默认打开时优雅微启 3 只抽屉（01、07、14）并在右侧珍藏品鉴面板呈现第 07 日内容，使首屏视口即刻富于触感、层次与生机；当通过带 sealed=1 参数的 #gift= 链接打开时，则以 0/24 全封缄状态呈现供收礼人亲手拆启。
  - 确保零控制台报错、零公历年份（严格使用第 01 日–第 24 日，绝不出现 2025/2026）、零真实品牌名称、零 <a href='./'> 链接。
  - 使用 Playwright 在 1440x900、1920x1080、390x844 移动端及 prefers-reduced-motion 环境下全面验证：开合抽屉、检视第 24 日终章抽屉、演奏马林巴颂歌、切换全部 4 种木饰面、自定义抽屉寄语、复制 #gift= 链接及导出 PNG/WebM。

## 变量
- [WORKSHOP_NAME] — 北欧工坊名称（默认：「雪匠木作」）。虚构斯堪的纳维亚手作工坊名称
- [RECIPIENT_NAME] — 降临历收礼人（默认：「芙蕾雅」）。逐日开启 24 只抽屉的收礼人姓名
- [SENDER_NAME] — 降临历送礼人（默认：「索伦」）。精心策划 24 份冬日珍藏的送礼人姓名
- [EDITION_TAG] — 版本铭文副标题（默认：「24 件冬日机械微缩珍藏」）。镌刻于木柜黄铜顶栏的简短描述
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」并链接至 https://vibefather.ai/t/nordic-mechanical-advent-calendar（默认：是；删除本行即可移除）

「页面与区块」中的文案均针对默认值编写。如果你替换了变量值，请同步重写每一处标题、段落、标签与配图描述——保持相同的篇幅、语气与结构；布局、配色、字体与动效则严格按规范保留。
请将所有文案、图片路径与链接集中在单一内容文件中（例如 `src/content.ts`），按区块分键管理，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/nordic-mechanical-advent-calendar?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
