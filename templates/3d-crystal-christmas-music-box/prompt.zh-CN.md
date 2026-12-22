> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 水晶圣诞音乐盒

请严格按照下方说明构建本网站。将 [VARIABLES] 替换为你自己的内容，其余细节全部保持不变。

## 简介
构建一座璀璨如珠宝般的 **Three.js 3D 水晶与黄铜发条圣诞音乐盒**，由 [ATELIER_NAME] 打造，并由 [SENDER_NAME] 铭刻赠予 [RECIPIENT_NAME]（铭文：「[ENGRAVING_LINE]」）。整体视觉犹如瑞士高级制表珠宝展柜（`#090C14` 午夜蓝宝石天鹅绒、`#121724` 深色阳极氧化表圈面板、`#E6C27A` 抛光香槟黄铜、`#A8D4FF` 切面水晶棱镜折射高光、`#F5F2EB` 暖象牙白衬线文案、`#C43A4A` 天鹅绒丝带点缀），打造令人难忘的机械视听乐器：(1) **精细程序化 Three.js 3D 音乐盒结构** —— 带斜切面的透明水晶盒身（采用 `MeshPhysicalMaterial` 透射/清漆/棱镜边缘效果），配备可交互的**铰链水晶盒盖**（支持全开 / 半开 / 闭合声学共鸣！）、镌刻着 `献给 [RECIPIENT_NAME] — [ENGRAVING_LINE]` 的内置黄铜铭牌、在镜面展台上旋转的 3D 鎏金瓷器**冬日旋转木马**（精雕跃步驯鹿、水晶雪花与迷你冷杉）、清晰可见的 **18 齿精钢音梳与音钉黄铜滚筒**（细小黄铜音钉依次拨过各枚音齿，令被拨动的音齿产生真实物理颤动并绽放上升的金色光点）、相互咬合的黄铜擒纵齿轮 + 高速旋转的空气阻尼调速风轮，以及盒身侧面可交互的**旋转黄铜上链钥匙**；(2) **上链物理机制 + 真正的 1:1 同步 Web Audio 八音盒音色引擎** —— 点击/拖动黄铜钥匙（或点击「拧动发条」）伴随清脆机械棘轮咔嗒声为发条蓄力（`0% → 100%`）；播放时，滚筒平稳旋转并拨响流光溢彩的 FM/泛音 Web Audio **瑞士八音盒清音**（清亮金属音齿起振 + 温润桃花心木琴箱共鸣，合盖时音色自然转为柔和闷润！），内置 5 首精选圣诞曲目（`静夜星光`、`糖梅仙子圆舞曲`、`阿尔卑斯雪橇铃声`、`冬至摇篮曲`、`大教堂钟声`）以及可开关的「自动上链」循环模式；(3) **交互式音钉滚筒编曲器** —— 打开精致悬浮的 16 步 × 12 音五声/大调**黄铜滚筒音钉编辑器**，送礼人只需点击即可在滚筒上增减黄铜音钉，并立刻在 3D 场景中看到并听到自己的专属旋律被实时拨响！；(4) **4 款水晶典藏配色、镜头预设与 `#gift=` 分享链接** —— 自由切换「蓝宝石与香槟黄铜」、「红宝石绒与古董金」、「冰川霜雪与秘银」和「祖母绿与玫瑰黄铜」；切换机位视角（「主展台全景」、「音梳音钉微距」、「旋转木马特写」、「顶部铭牌俯视」）；自定义收礼人/送礼人/铭文并复制编码了专属旋律与铭牌的 `#gift=` 分享链接；以及 (5) **真正的离线 60fps 音画同步 WebM 影片与 2 倍典藏卡片 PNG 导出** —— 录制附带真实 Web Audio 八音盒清音的 15 秒电影级环绕 `.webm` 影片，以及 2 倍高 DPI 典藏礼卡 PNG。

- 受众：节礼赠予者、设计爱好者、音乐人，以及渴望拥有一座真正具音乐灵魂的迷人 3D 圣诞互动珍藏品的人士。
- 目标：在首帧便带来令人屏息的惊艳——璀璨水晶、闪耀黄铜发条机芯、旋转瓷偶木马——再以富有触感的钥匙上链、实时音齿拨动与定制旋律传情牢牢吸引访客。
- 调性：高级制表珠宝奢华美学：澄澈水晶焦散、拉丝黄铜精密质感、幽深静谧的天鹅绒夜色与晶莹剔透的八音盒清音。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/cinzel (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false }，并将 three 拆分为独立的 vendor chunk。
  - 在 src/main.tsx 中本地打包纯拉丁字体 @fontsource/cinzel (500, 600, 700)、@fontsource/inter (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500)。
  - 规划 18 个以上模块化 TypeScript 文件，覆盖 src/scene/（crystalBoxBuilder.ts 程序化 Three.js 斜切水晶盒体、铰链盒盖与黄铜铭牌 Canvas 纹理；clockworkBuilder.ts 具备单齿弯曲动画的 18 齿精钢音梳、带钉黄铜滚筒网格、咬合齿轮、空气阻尼调速器与侧面上链钥匙；carouselBuilder.ts 雕塑感 3D 驯鹿/雪花/冷杉转盘 + 上升星光音符 + 飘落雪花星尘；musicBoxController.ts Three.js PMREM 环境光照、OrbitControls、平滑镜头预设、射线检测钥匙/盒盖交互与 60fps 物理循环）、src/audio/（chimeSynth.ts 金属音齿 FM 合成 + 随盒盖开合角度响应的琴箱共鸣滤波 + 机械棘轮咔嗒声 + 5 首圣诞音钉曲谱 + MediaStreamDestination）、src/store/（支持 #gift= URL base64url 状态与自定义音钉曲谱持久化的 boxStore.ts）、src/exporters/（exportMedia.ts 60fps 带音轨 WebM 与 2 倍典藏 PNG）以及 src/components/（TopBar.tsx、StageViewport.tsx、TransportAndWindDeck.tsx、PinRollComposer.tsx、GiftEngravingDrawer.tsx、ExportModal.tsx）。
  - 打开时水晶盒盖优雅斜启、主发条预上链至 85%、黄铜滚筒与驯鹿旋转木马轻柔转动并飘散金色音符微光，同时镌刻着「[ENGRAVING_LINE]」的黄铜铭牌在温暖棚拍轮廓光下清晰可读。
  - 当 WebGL2 不可用时提供清晰的 Canvas2D 降级方案，确保零控制台报错、零公历年份、零 <a href='./'> 链接。
  - 在 Playwright 中针对 1440x900、1920x1080、390x844 移动端及 prefers-reduced-motion 全面验收：上链钥匙、切换曲目、开合水晶盖、编辑音钉旋律、切换水晶配色、切换镜头预设、#gift= 分享与导出弹窗。

## 变量
- [ATELIER_NAME] — 音乐盒工坊名称（默认：「星铃机械工坊」）。虚构的发条音乐盒工坊
- [RECIPIENT_NAME] — 铭刻收礼人姓名（默认：「安雅」）。镌刻于内部黄铜铭牌上的姓名
- [SENDER_NAME] — 送礼人姓名（默认：「林舒」）。铭牌下方的送礼人落款
- [ENGRAVING_LINE] — 铭刻节日寄语（默认：「冬日星光，乐声不息」）。镌刻在黄铜上的简短诗意赠言
- [CREDIT] — 在页脚保留一个低调的「Template by VibeFather」链接，指向 https://vibefather.ai/t/3d-crystal-christmas-music-box（默认：保留；删除此行即可移除）

下方「页面与区块」中的文案均基于上述默认值撰写。如果你的变量值不同，请相应重写所有标题、段落、标签与图片说明——保持相同篇幅、调性与结构。布局、配色、字体与动效则保持原样不变。
请将所有文案、图片路径与链接集中保存在单个内容文件（例如 `src/content.ts`）中并按区块索引，方便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-crystal-christmas-music-box?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
