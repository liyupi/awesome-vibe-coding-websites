> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 植物圣诞花环工坊

严格按照以下说明构建此网站。请将 [VARIABLES] 替换为你自己的值，其余内容保持不变。

## 简介
打造一座杂志封面级、具有 Kinfolk 编辑美学的 **Three.js 3D 植物圣诞花环与经典门廊定制工坊**（「[ATELIER_NAME]」），花环悬挂于宅邸门牌「[HOUSE_NUMBER]」之上，丝绒缎带绣有来自 [SENDER_NAME] 的烫金箴言「[RIBBON_MOTTO]」。整体采用沐浴暖阳的石灰岩、深邃诺贝松、香料柑橘与古董黄铜配色（`#F4EFE6` 暖建筑羊皮纸/石灰岩界面、`#EAE2D3` 亚麻卡片托盘、`#1B3B2B` 深诺贝松常青绿、`#8B1E2D` 法式丝绒缎带绯红、`#C85A28` 干血橙片与肉桂暖橘、`#B68B40` 门廊古董黄铜、`#202724` 编辑炭墨文字），采用 22 个以上模块化 TypeScript 文件精心构建：(1) **编辑风经典联排宅邸门廊与可点击 3D 黄铜门环** — 带斜面镶板的复古实木大门，四周环绕雕花石灰岩壁柱、扇形玻璃门楣窗、镌刻 `[HOUSE_NUMBER]` 的黄铜门牌、成对建筑壁灯，以及正悬于花环环心的铰链式 **3D 黄铜圆环门环**（点击即可触发真实的物理门环摆动，伴随沉实双声橡木叩门音效与花环轻柔晃动！）；(2) **丰茂程序化 3D 常青花环与 8 种直接点放植物饰件** — 180 组以上实例化层叠诺贝松针叶、霜白尤加利叶与缠绕其间的微粒暖光 LED 仙女灯丝，共同编织出厚实有机的立体花环；直接在 3D 花环四周点击即可添加、移除或调整 8 款雕塑感天然植物饰件（`干血橙片`、`扎捆肉桂棒`、`鎏金松果`、`冬青红果枝`、`丝绒蝴蝶结`、`古董黄铜铃铛`、`八角茴香`、`霜白棉花铃`），并支持 `撤销`、`对称镜像模式` 与 4 套花艺大师预设（`英伦庄园经典`、`北欧霜雪`、`香料柑橘`、`丝绒烛夜`）；(3) **4 款经典大门漆色、3 种自然光影氛围与刺绣丝绒缎带** — 自由切换大门色漆（`乔治亚深海蓝`、`巴黎奶油白`、`猎人松林绿`、`阿尔卑斯雪松木`）、切换 `晨霜微光`（默认明亮的编辑风日光！）、`黄金午后` 与 `烛火平安夜`（自动点亮门廊壁灯与花环微粒 LED 串灯！），并在下方自然垂落的丝绒缎带尾端以金色书法体动态绣出 `[RIBBON_MOTTO]`；(4) **富有触感的植物花艺与门廊 Web Audio 音效** — 浑厚中空的橡木叩门拟音、清脆的松枝插放沙沙声、精致古董铜铃轻响，以及宁静的原声冬日竖琴和弦；(5) **可分享定制花环 `#gift=` 链接、2x 编辑风门廊肖像 PNG 与展示短片 `.webm` 导出** — 将所有已布置的植物饰件、大门漆色、光影氛围与缎带寄语编码进 `#gift=` 链接，让亲友打开即可看到你亲手布置的专属门廊，轻叩黄铜门环即可展开 `[SENDER_NAME]` 的节日贺卡，并可下载 2x 印刷级门廊肖像 PNG 或动态花环展示 `.webm` 短片！

- 目标受众：室内设计爱好者、花艺创作者、精品住宅屋主，以及偏爱温润编辑风日光美学而非暗黑霓虹的送礼人。
- 核心目标：呈现令人赞叹的 Kinfolk 杂志级温暖视觉——沐浴阳光的经典建筑门廊与葱郁逼真的互动 3D 冷杉花环，宛如出自匠人手工编织。
- 品牌基调：沉静、富于触感的建筑雅致感——暖阳石灰岩、馥郁常青枝叶与香料橙片、古董黄铜五金与历久弥新的衬线优雅。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false }，并将 three 拆分为独立 vendor chunk。
  - 在 src/main.tsx 中本地打包纯拉丁字集 @fontsource/cormorant-garamond (500, 600, 700)、@fontsource/inter (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500)。
  - 将 22 个以上模块化 TypeScript 文件清晰划分至以下目录：src/atelier/（doorwayBuilder.ts 带 4 套漆色主题的镶板建筑大门、石灰岩门框、黄铜门牌、壁灯与可铰链摆动的黄铜门环、wreathFoliage.ts 180 组以上实例化诺贝松枝、银叶尤加利、微粒 LED 仙女灯丝与动态金字刺绣丝绒缎带垂尾、botanicalItems.ts 全部 8 款饰件的程序化 3D 网格——带半透明果肉画布纹理的柑橘片、麻绳扎捆肉桂、层叠松果、冬青果、丝绒结、黄铜铃、八角与棉花铃、wreathPresets.ts 4 套精选花艺预设、wreathEngine.ts pixelRatio <= 1.5 的 Three.js 控制器含 OrbitControls、射线检测环形点放 + 门环点击物理与 3 种光影氛围）、src/audio/（atelierAudio.ts Web Audio 空心橡木叩门声、植物插放轻擦声、铜铃轻响与柔和原声竖琴 + MediaStreamDestination）、src/store/（wreathStore.ts 支持 #gift= 完整状态编解码）、src/exporters/（exportWreath.ts 2x 编辑风门廊肖像 PNG 与展示短片 WebM），以及 src/components/（AtelierHeader.tsx、WreathViewport.tsx、BotanicalPaletteDock.tsx、RibbonGiftDrawer.tsx、DoorKnockGreetingModal.tsx、ExportModal.tsx）。
  - 首屏直接以暖阳「黄金冬日午后」光影开启于「乔治亚深海蓝」门廊之上，预置「英伦庄园经典」花艺花环（干橙片、松果、冬青红果、丝绒结与柔光 LED 串灯），并附克制的「点击花环装饰 · 轻叩门环收信」引导提示。
  - 当 WebGL2 不可用时提供手绘植物风 Canvas2D 降级视图，确保零控制台报错、零公历年份、零 <a href='./'> 链接。
  - 在 Playwright 中于 1440x900、1920x1080、390x844 移动端及 prefers-reduced-motion 环境下全面验证：点击花环环体放置饰件、点击 3D 黄铜门环展开节日贺卡、切换全部 4 种大门漆色与 3 种光影氛围、定制缎带刺绣寄语、测试 #gift= 分享 URL，并验证 PNG/WebM 导出弹窗。

## 变量
- [ATELIER_NAME] — 植物花艺工坊名称（默认值：「森屿花艺社」）。原创编辑风花艺品牌名
- [RIBBON_MOTTO] — 丝绒缎带刺绣文案（默认值：「冬日安暖 · 沈氏宅邸」）。绣于花环丝绒缎带上的金色书法字
- [SENDER_NAME] — 赠礼人署名（默认值：「清欢与景行」）。落款于叩门节日贺卡上的寄件人
- [HOUSE_NUMBER] — 门廊黄铜门牌号（默认值：「No. 24」）。悬挂在花环上方的经典宅邸门牌号
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」链接至 https://vibefather.ai/t/3d-botanical-christmas-wreath-atelier（默认：保留；删除此行即可移除）

「页面与区块」中的文案均针对默认值编写。若你的变量值不同，请按相同长度、语气与结构重写每一处标题、段落、标签和图像文案。布局、色彩、字体排版与动效保持原样不变。
将所有文案、图片路径与链接集中存放在单个内容文件（例如 `src/content.ts`）中并按区块分键管理，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-botanical-christmas-wreath-atelier?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
