> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 圣诞玩具工厂组装

请严格按照以下规范构建本网站。将 [VARIABLES] 替换为你自己的内容，其余全部保持不变。

## 简介
打造一座迷人且极具机械魅力的 **Three.js 3D 圣诞老人玩具工坊与交互式传送带装配线**（「[WORKSHOP_TITLE]」），专为 [RECIPIENT_NAME] 赶制一只金色铭牌定制礼盒，落款 [SENDER_NAME]，并附发货寄语「[TOY_NOTE]」。整体美术融合温暖的动画电影与复古发条工坊美学（`#110D10` 暖木工坊暮色、`#1E1719` 黄铜铆接控制台、`#C82632` 工坊珐琅绯红、`#1C6B4B` 玩具云杉漆绿、`#EAB950` 旋转高架滑轮与火漆印章金、`#38BDF8` 霜花天窗月光、`#F7F1E5` 手工吊牌奶白），架构 24+ 个模块化 TypeScript 文件：（1）**等距视角机械工坊大厅与蜿蜒黄铜橡木传送带**——温润的木板地面、支撑高架皮带传动黄铜滑轮轴的木质桁架、窗外飘雪的霜花冬夜窗格，以及带旋转钢制滚筒与实时计数牌（`已发出玩具：4,218+`）的高架环形/L 形罗纹传送带；（2）**5 款精雕 3D 玩具蓝图与 4 座同步机械工位**——程序化微缩 3D `蒸汽小火车`、`胡桃夹子`、`摇摇木马`、`星光机器人` 与 `暖心小熊` 沿传送带依次经过：工位 1 `手作落料槽`（将雕琢好的原木玩具轻落至滚筒）、工位 2 `彩漆喷涂拱门`（喷吐绚丽彩雾粒子并将玩具染上所选漆色！）、工位 3 `缎带包装机`（机械夹臂降下节日礼盒与蝴蝶结包裹玩具！）以及工位 4 `金印火漆压机与雪橇滑槽`（垂向气动黄铜活塞伴随金色火花迸发重重盖章，随后将成品礼盒滑入圣诞老人的雪橇货箱！）；（3）**包含 `跟随定制礼盒镜头` 在内的 4 组工坊机位**——`工坊等距主视角`、`喷漆与包装工位特写`、**`跟随定制礼盒镜头`**（全程紧随刻有专属金标的定制礼盒穿越每一座机械工位！）及 `高架滑轮俯视角`；（4）**触感十足的操作员拨杆与定制礼盒派发（`#gift=`）**——选择 `玩具蓝图`、`漆面色彩`、`包装花纹`、`传送带速度（0.5x–2x）`，点击 **`为 [RECIPIENT_NAME] 制作并派发！`** 即可立刻在产线上生成一只闪耀金色铭牌的特急订单，并复制 `#gift=` 分享链接（收礼人打开就能亲眼观看属于自己的礼物被打造、包装、盖章并揭晓！！）；以及（5）**程序化工坊马林巴琴、齿轮咔嗒声与气动压印音效 + 20 秒工厂巡礼 `.webm` 与官方北极发货吊牌 PNG 导出**！

- 目标受众：家庭用户、孩童、富有童趣的团队、机械玩具爱好者以及喜爱奇趣鲁布·戈德堡机械世界的节日送礼者。
- 目标：传递纯粹的触觉机械愉悦——亲眼看着微缩 3D 玩具在热火朝天的木质传送带上完成上漆、打包、火漆盖章并滑入雪橇，箱体上还印着挚友的名字。
- 语气风格：充满童趣的绘本工程学：温润工坊原木、熠熠旋转的黄铜滑轮、明快珐琅玩具漆色、欢快马林巴琴律动与真挚暖意。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false }，并将 three 拆分为独立 vendor chunk。
  - 在 src/main.tsx 中本地打包纯拉丁字符集的 @fontsource/fraunces (600, 700)、@fontsource/plus-jakarta-sans (400, 500, 600, 700) 与 @fontsource/jetbrains-mono (400, 500)。
  - 架构 24+ 个模块化 TypeScript 文件，分布于 src/factory/（workshopHall.ts 木质工坊大厅、月光霜窗、高架旋转黄铜滑轮轴与待装雪橇箱；conveyorSystem.ts 高架橡木黄铜传送带含旋转滚筒与平滑物品路径进度 [0..1]；toyBlueprints.ts 5 款辨识度极高的程序化 3D 玩具——蒸汽小火车、胡桃夹子、摇摇木马、星光机器人与暖心小熊——外加配金色收件人铭牌的丝带礼盒；assemblyStations.ts 动画手作落料槽、带彩雾粒子的喷漆拱门、缎带包装机械臂与带火花迸发的气动金印火漆压机；factoryEngine.ts Three.js 主控引擎，限制 pixelRatio <= 1.5、支持 OrbitControls、4 组机位含实时跟随定制礼盒镜头与 20 秒巡礼模式）、src/audio/（factoryAudio.ts Web Audio 节律传送带滴答声、珐琅喷漆嘶嘶声、机械包装嗡鸣、气动火漆重击声、雪橇发货铃声与欢快工坊马林巴琴旋律 + MediaStreamDestination）、src/store/（factoryStore.ts 含 #gift= 编解码）、src/exporters/（exportFactory.ts 20 秒工厂巡礼 WebM + 2x 官方北极发货清单 PNG）以及 src/components/（FactoryHeader.tsx, WorkshopViewport.tsx, OperatorBenchDock.tsx, CustomCrateModal.tsx, ExportModal.tsx）。
  - 页面打开即进入「工坊等距主视角」，可见玩具正沿传送带源源不断穿过喷漆拱门、缎带包装机与气动火漆压机，发货计数器实时跳动，并醒目呈现绯红金边「为 [RECIPIENT_NAME] 制作礼盒」主操作按钮。
  - 当 WebGL2 不可用时提供精美的 Canvas2D 插画降级方案，保持零控制台报错、零具体日历年份与零 <a href='./'> 链接。
  - 在 Playwright 下全面验证 1440x900、1920x1080、390x844 移动端及 prefers-reduced-motion 模式：切换玩具蓝图与漆色、在跟随礼盒镜头下触发定制礼盒派发、校验全部 4 组机位与传送带速度、测试 #gift= 分享状态并验证 PNG/WebM 导出弹窗。

## 变量
- [WORKSHOP_TITLE] — 玩具工坊名称（默认值：「北极四号工坊」）。虚构北极玩具装配车间
- [RECIPIENT_NAME] — 定制订单收礼人（默认值：「小奥」）。印在定制金色铭牌礼盒上的名字
- [SENDER_NAME] — 首席精灵 / 寄礼人落款（默认值：「克拉拉姑妈与圣诞小队」）。签在官方发货吊牌上
- [TOY_NOTE] — 发货吊牌寄语（默认值：「手工精制，金印封缄，已获平安夜雪橇放行。」）。印在发货证书上的祝福语
- [CREDIT] — 在页脚保留指向 https://vibefather.ai/t/3d-christmas-toy-factory-assembly 的小型「Template by VibeFather」署名链接（默认值：yes；删除此行即可移除）

「页面与区块」中的文案均按默认值编写。若你使用了自定义变量值，请同步改写所有标题、段落、标签与画面文案——保持相近长度、语气与结构；布局、配色、字体与动效保持原规范不变。
请将全部文案、图片路径与链接集中存放于单一内容文件（例如 `src/content.ts`），按区块键值索引，方便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-christmas-toy-factory-assembly?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
