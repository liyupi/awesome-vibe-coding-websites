> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 圣诞香槟晚宴邀请函

请严格按照下方说明构建此网站。将所有 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
打造一座流光溢彩、融合盖茨比奢华与冬日高定美学的 **Three.js 3D 装饰艺术（Art Deco）平安夜香槟舞厅与 VIP 晚宴邀请函工作室**（“[GALA_NAME]”），代表主人 [HOST_NAME] 诚挚迎候尊贵宾客 [GUEST_NAME]，着装要求为“[DRESS_CODE]”。整体采用华贵的漆面黑曜石、拉丝 24K 金与晶莹香槟色调（`#08070B` 漆面黑曜石舞厅、`#15121B` 装饰艺术丝绒 HUD 卡片、`#E6C26B` 抛光 24K 装饰艺术旭日金、`#FBE9B7` 闪耀香槟琥珀、`#F6F2E9` 象牙邀请函纸面、`#1D4D3E` 祖母绿常青点缀、`#C83E59` 高定玫瑰香槟色），架构 22+ 模块化 TypeScript 文件：(1) **Art Deco 黑曜石与黄金顶层舞厅**——几何旭日黄铜镶嵌大理石地面、高耸拱形铁艺窗棂映出飘雪午夜天际线与微闪远景灯火、多层纪念碑式**旋转水晶圣诞吊灯**洒下暖金色焦散光晕、白金霜饰室内云杉花瓮、鎏金装饰艺术立柱，以及一台旋转中的复古黄铜台式留声机；(2) **交互式 3D 香槟开瓶爆塞与 4 层水晶宽口杯塔**——一瓶雕塑感绿金箔香槟瓶伫立在由 20 只半透明水晶宽口香槟杯（`MeshPhysicalMaterial` / 玻璃菲涅尔高光）堆叠而成的 4 层金字塔旁：点击香槟瓶或按下“开瓶倾注祝酒！”即可令软木塞沿物理抛物线冲天弹出并迸发金色泡沫雾气，随即瓶身倾斜化作流动金液倾泻而下，依次注满 1 至 4 层杯塔，生成 500+ 颗升腾闪烁的金色气泡与缓缓飘落的金箔纸屑，同时解锁“碰杯致意”微交互；(3) **4 组华丽机位与舞厅氛围**——在“舞厅全景环绕”、“香槟塔特写”、“水晶吊灯远眺”与“雪景拱窗酒廊”之间丝滑切换，并支持 3 种奢华氛围（“午夜鎏金”、“丝绒祖母绿”、“玫瑰香槟”）与“窗外降雪”滑块；(4) **程序化 1920 年代节日摇摆留声机与祝酒拟音**——丰富的 Web Audio 复古摇摆爵士钢琴伴奏、温润行走低音提琴、轻柔刷镲/军鼓，以及清脆逼真的**香槟开塞声（`thwop!`）**、细密气泡倾注嘶嘶声与通透水晶碰杯清音；(5) **烫金浮雕 Art Deco VIP 晚宴邀请函（`#gift=`）、2x 邀请函 PNG 与 20 秒开瓶祝酒 `.webm` 导出**——展开精雕细琢的几何 Art Deco 烫金 VIP 邀请函（“[GALA_NAME]”、“诚挚敬邀 [GUEST_NAME]”、“主人 [HOST_NAME] 谨呈”、“[DRESS_CODE]”及可交互的火漆金“欣然赴约”RSVP 印章！），支持自定义并复制 `#gift=` 链接、导出印刷级 2x 烫金 VIP 邀请函 PNG，或录制一段 20 秒 60fps 开瓶祝酒 `.webm` 庆典短片！

- 受众：活动主办方、奢华品牌、情侣、派对策划师及送礼者，渴望打造兼具华丽质感与高转化力的装饰艺术平安夜邀请与庆典作品。
- 目标：即刻呈现“黑领结冬日魔法”——晶莹璀璨的水晶香槟塔、触感十足的开瓶爆塞、升腾细密气泡、温暖摇摆爵士以及值得装裱珍藏的烫金 VIP 邀请函。
- 调性：华美 1920 年代冬日高定格调：深邃漆面黑曜石、几何旭日鎏金、跃动香槟气泡光彩与举重若轻的优雅气度。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/cinzel (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false }，并将 three 拆分为独立 vendor chunk。
  - 在 src/main.tsx 中本地打包纯拉丁字符集的 @fontsource/cinzel (500, 600, 700)、@fontsource/inter (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500)。
  - 架构 22+ 模块化 TypeScript 文件，分布于 src/ballroom/（artDecoHall.ts 几何旭日地面、高耸拱形雪景天际线窗、鎏金立柱与白金霜饰圣诞花瓮；crystalChandelier.ts 带暖色光点的多层旋转水晶吊灯；champagneTower.ts 20 只水晶宽口杯组成的 4 层金字塔并带动态琥珀液位 + 烫金香槟瓶 + 物理软木塞弹射 + 液流丝带；galaParticles.ts 500+ 升腾金泡、金箔彩屑与窗外降雪；phonographBuilder.ts 旋转黄铜喇叭留声机；galaEngine.ts Three.js 主控制器，含 pixelRatio <= 1.5、OrbitControls、射线检测瓶身/杯身点击及 4 组机位视图）、src/audio/（swingGalaAudio.ts 程序化 Web Audio 1920 年代节日摇摆钢琴/贝斯/鼓刷 + 逼真开塞声、气泡倾注与水晶碰杯 + MediaStreamDestination）、src/store/（galaStore.ts 含 #gift= 编解码）、src/exporters/（exportGala.ts 20 秒开瓶祝酒 WebM + 2x 烫金 VIP 邀请函 PNG）以及 src/components/（GalaHeader.tsx、BallroomCanvas.tsx、ToastDock.tsx、ArtDecoInviteModal.tsx、ExportModal.tsx）。
  - 打开即默认呈现“午夜鎏金”氛围下的“舞厅全景环绕”视角，在璀璨水晶吊灯与飘雪拱窗映衬下展现盈满跃动金泡的水晶香槟塔，并醒目呈现金色胶囊按钮“开瓶倾注祝酒！”。
  - 当 WebGL2 不可用时提供精美的 Art Deco 风格 Canvas2D 插画降级方案，确保零控制台报错、零日历年份、零 <a href='./'> 链接。
  - 在 Playwright 中针对 1440x900、1920x1080、390x844 移动端及 prefers-reduced-motion 全面验证开瓶/倾注/碰杯交互、全部 4 组机位、3 种舞厅氛围、VIP 邀请函 RSVP 与自定义、`#gift=` 分享状态及导出弹窗。

## 变量
- [GALA_NAME] — 节日盛典名称（默认：“星穹私邸圣诞晚宴”）。虚构的 Art Deco 平安夜盛典标题
- [GUEST_NAME] — VIP 受邀贵宾（默认：“林夕微”）。烫印于金箔 VIP 邀请函上的贵宾姓名
- [HOST_NAME] — 晚宴主人（默认：“顾景深 & 苏晚晴”）。签署于 VIP 邀请函上的主办人
- [DRESS_CODE] — 晚宴着装要求（默认：“正装黑领结 & 香槟金”）。印制于 Art Deco VIP 邀请函上的着装说明
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/3d-christmas-champagne-gala-invite 的小型 “Template by VibeFather” 链接（默认：yes；删除此行可移除）

下方「页面与区块」中的文案均基于默认值编写。如果你的变量值不同，请相应重写所有标题、段落、标签与配图，保持相同篇幅、语气与结构。布局、配色、字体与动效保持如下规范。
请将所有文案、图片路径与链接集中存放在单个内容文件（例如 `src/content.ts`）中并按区块索引，便于后续替换内容而无需修改组件。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-christmas-champagne-gala-invite?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
