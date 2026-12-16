> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 黏土动画姜饼村实验室

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
由 [BAKERY_BRAND] 打造一个温馨、富有触感的 **Three.js 3D 定格动画黏土动画姜饼村庄建造器与节日礼物工作室**，预先填充一个热闹的故事书风格姜饼小村庄，献给 [RECIPIENT_NAME]，来自 [SENDER_NAME]，村庄位于一个拱形挤花糖霜招牌下方，招牌上写着 '[VILLAGE_SIGN]'。风格采用温暖阳光故事书面包店的魅力（`#2A1B16` 烤可可背景、`#3D2820` 肉桂核桃 UI 托盘、`#FFF8EE` 打发皇家糖霜奶油、`#C8763E` 烤姜饼陶土色、`#D9383A` 薄荷旋涡红、`#3E8E63` 糖霜薄荷软糖、`#FFBE55` 温暖糖窗蜂蜜光晕），设计一个令人无法抗拒的触感玩具：(1) **霜冻蛋糕转盘上的预构建故事书 3D 村庄** — 圆形木制面包店支架，顶部有雕塑蛋白霜雪堆、一条流动的光泽 **热可可河** 漂浮着迷你棉花糖、16 个可点击的地形槽位预先排列成华丽的初始小村庄（因此首屏 QA 立即散发手工魔法！），周围环绕温暖工作室柔光箱照明和轻柔飘落的糖粉雪花；(2) **8 个雕塑可食用黏土动画瓦片组件** — 点击任意槽位放置、交换或旋转（`R` / 旋转按钮）：`Gingerbread Bakery Cottage`（发光的拱形糖玻璃窗 + 扇贝形糖霜屋顶 + 冒烟的棉花烟囱）、`Peppermint Windmill`（旋转的拐杖糖风帆）、`Candy Bell Tower`（响铃的金色杏仁糖钟）、`Gumdrop Pine Grove`（哑光绿色黏土常青树点缀光泽浆果软糖）、`Icing Footbridge`、`Hot Cocoa Market Stall`、`Marshmallow Snowman & Lamp` 和 `Frosted Gift Box House`（可点击弹出隐藏的节日消息！），外加 3 个精选一键村庄预设（`Cinnamon Valley`、`Peppermint Ridge`、`Starlight Bakery`）；(3) **真实 12fps 定格动画黏土动画 vs 60fps 丝滑切换** — 在动画风车风帆、烟囱烟雾、摇摆雪人、摇曳树木和飘雪上切换真正的阶梯式 12fps 黏土动画帧量化（带有微妙的手工黏土微抖动！），搭配 **3 种照明氛围**（`Warm Oven Morning`、`Amber Bakery Twilight`、`Starlit Sugar Night`）；(4) **欢快钟琴与舒适面包店 Foley Web Audio** — 放置瓦片时发出黏土啪嗒声、旋转时发出柔和木质弹出声、明亮的节日钟琴旋律（3 首可选俏皮曲调）+ 舒适的壁炉/烤箱噼啪环境音；以及 (5) **自定义糖霜招牌、`#gift=` 分享 URL 和明信片 PNG / 定格动画 WebM 导出** — 编辑 `[RECIPIENT_NAME]`、`[SENDER_NAME]`、`[VILLAGE_SIGN]`（实时渲染到 3D 村庄糖霜拱门上！）、复制保留精确自定义村庄布局的可分享 `#gift=` URL、下载 2x 故事书明信片 PNG，或录制一段 12 秒的 **定格动画节日转盘 `.webm` 影片**，同步钟琴音乐！

- 受众：家庭、朋友、插画师、独立创作者，以及任何想要一个异想天开、欢乐的 3D 手工圣诞村庄礼物的人。
- 目标：在第一帧就散发温暖和触感黏土动画魅力，鼓励访客重新排列姜饼屋、切换 12fps 定格动画，并将他们自定义的可食用村庄发送给亲人。
- 基调：俏皮、舒适、手工故事书的温暖：烤肉桂色调、光泽糖霜装饰、柔软的黏土物理感和闪烁的钟琴欢快感。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：three（MIT）、@types/three（MIT）、lucide-react（ISC）、@fontsource/fredoka（OFL-1.1）、@fontsource/nunito（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → 静态文件输出到 `dist/`。无后端、无服务端代码、无外部 API。
- 配置：
  - 配置 vite.config.ts，设置 base: './' 和 build: { sourcemap: false }。将 three 拆分为独立的 vendor chunk。
  - 在 src/main.tsx 中本地打包纯拉丁字符的 @fontsource/fredoka（500、600、700）、@fontsource/nunito（400、600、700）和 @fontsource/jetbrains-mono（400、500）。
  - 在 src/clay/ 下架构 18+ 个模块化 TypeScript 文件（clayMaterials.ts 程序化细微指纹凹凸哑光聚合物黏土、烘焙姜饼噪点纹理、光泽皇家糖霜清漆与糖果条纹纹理，buildingPieces.ts 8 个精心雕刻的程序化 Three.js 黏土动画瓦片，带动态船帆/铃铛/烟囱棉花团/发光糖霜窗户，turntableBase.ts 木质蛋糕架、雕刻雪堆、带棉花糖的光泽可可流，以及实时画布纹理的裱花糖霜迎宾拱门横幅，villageScene.ts Three.js 渲染器，带温暖柔光箱影棚照明、3 种白天/黄昏/夜晚氛围、12fps 定格动画 vs 60fps 动画时钟、射线投射地块放置，带挤压拉伸弹簧弹出与糖粉降雪），src/audio/（bakeryAudio.ts 程序化 Web Audio 钟琴旋律 + 黏土啪嗒声、糖霜爆裂声、铃铛叮当声与温暖烤箱噼啪声 + MediaStreamDestination），src/store/（villageStore.ts 含 3 个初始布局、撤销/重做与 #gift= URL 编码/解码），src/exporters/（exportVillage.ts 2x 明信片 PNG + 定格动画 WebM），以及 src/components/（BakeryHeader.tsx、VillageCanvas.tsx、PiecePaletteDock.tsx、GiftBannerDrawer.tsx、ExportModal.tsx）。
  - 打开时预置 'Cinnamon Valley' 于 'Amber Bakery Twilight'，使发光的蜂蜜糖霜窗户、温暖的姜饼墙壁、皇家糖霜滴落、旋转的薄荷风车，以及 '[VILLAGE_SIGN]' 糖霜横幅立即显得迷人。
  - 当 WebGL2 不可用时，包含优雅的 Canvas2D 插画村庄回退方案，零控制台错误、零日历年份、零 <a href='./'> 链接。
  - 在 Playwright 中于 1440x900、1920x1080、390x844 移动端和 prefers-reduced-motion 下彻底验证放置/旋转瓦片、切换 12fps 定格动画、切换全部 3 种光照氛围与村庄预设、编辑糖霜招牌、生成 #gift= URL 以及导出模态框。

## 变量
- [BAKERY_BRAND] — 黏土工作室名称（默认："SugarKiln"）。虚构的温馨姜饼工作室名称
- [RECIPIENT_NAME] — 礼物收件人（默认："Chloe"）。被欢迎来到村庄的收件人
- [SENDER_NAME] — 礼物寄件人（默认："Liam & Zoe"）。在节日村庄明信片上签名的寄件人
- [VILLAGE_SIGN] — 糖霜裱花横幅文字（默认："Warmest Winter Wishes!"）。用糖霜裱在村庄拱门上的问候语
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/claymation-gingerbread-village-lab（默认：是；删除此行即可移除）

Pages & Sections 下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/claymation-gingerbread-village-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
