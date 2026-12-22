> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 节日树与挂饰工作室

请严格按照以下说明构建本网站。将 [VARIABLES] 替换为你自己的内容，其余部分保持不变。

## 简介
由 [ATELIER_NAME] 倾心打造、专为 [RECIPIENT_NAME] 定制并署名为 [SENDER_NAME] 的画廊级 **Three.js 3D 互动圣诞树装扮与拆礼工坊**（「[TREE_DEDICATION]」）。整体视觉宛如一座雅致的巴黎假日沙龙（`#09120E` 深丝绒常青沙龙底色、`#111E18` 深松林玻璃拟态控件、`#E6C478` 香槟金箔、`#C42B37` 绯红漆面挂球、`#FAF6EE` 暖奶油象牙文字、`#9CD8FF` 霜晶微光），通过 20+ 模块化 Three.js 架构呈现极尽丰盈愉悦的节日体验：（1）**丰茂立体 3D 云杉树与沙龙布景**——层叠舒展的有机松枝结构（数百组带角度实例化松枝与针叶簇，配备精细的积雪霜覆滑块，绝非呆板光滑的圆锥体！）、螺旋缠绕的香槟缎面丝带花环、180+ 盏由自定义柔焦散景叠加辉光着色器驱动的暖色串灯，支持 4 种实时闪烁韵律（`烛光呼吸`、`螺旋流瀑`、`星光闪烁`、`恒温暖光`），顶端矗立流光溢彩的多芒**水晶树顶星**，底部铺设编织象牙白树裙于人字拼暖木地板之上，空气中飘浮柔和金色散景光尘，低枝下静卧 4 只精致丝带包装的 3D 礼盒；（2）**射线投射直点挂饰 3D 装扮系统**——初始加载即已精心装点 28 件精选挂饰，确保首屏定格即达杂志封面级美感！访客可从 6 种程序化 PBR 材质挂饰中自由挑选（5 种漆面配色的`手工吹制玻璃挂球`、`多面体水晶雪花`、`抛光黄铜铃铛`、`复古拐杖糖`、`丝绒蝴蝶结`以及可镌刻短祝词的`金色心愿徽章`），点击 3D 树冠枝叶任意位置即可精准挂上新挂饰，并伴随自然轻柔的钟摆晃动、星尘迸发与清脆细腻的 Web Audio 玻璃轻碰加竖琴泛音；同时支持`撤销`、`清除新增`与`一键大师配饰`预设；（3）**树下 4 只可点击拆封的 3D 礼盒**——点击树下任意礼盒，盒盖伴随金色纸屑飞舞轻盈掀开，弹出由 [SENDER_NAME] 亲笔撰写的暖心纪念卡/心愿券（支持在礼盒定制抽屉中实时编辑！）；（4）**5 套精选光影主题与程序化竖琴铃音配乐**——一键切换整场氛围光影（`暖烛香槟金`、`北欧霜雪白`、`皇家祖母绿与红宝石`、`复古糖梅梦境`、`午夜极光`），配合温润的 Web Audio 程序化节日竖琴/钢片琴氛围音景、挂球清脆轻响、丝带摩挲声与星光风铃；（5）**可分享的 `#gift=` 装扮树链接 + 360° 旋转展台 WebM 视频与 2x 贺卡 PNG 导出**——将精确的自定义挂饰三维坐标、光影主题、圣诞树题词及 4 份礼盒寄语完整序列化至 `#gift=` 分享链接，并支持导出 15 秒丝滑配乐 **360° 旋转展示 `.webm` 视频**与 **2x 高清节日贺卡 PNG**！

- 目标受众：所有欢度圣诞的群体——情侣、家庭、远程团队与热爱设计的朋友，希望亲手装扮并寄出一棵独一无二的 3D 圣诞树礼物。
- 建设目标：在第一眼即触发「我一定要发给朋友看看」的分享冲动：第一帧即达杂志封面级 3D 圣诞树美学、令人爱不释手的点击挂饰物理反馈，以及零门槛的礼赠分享体验。
- 风格基调：编辑级奢华暖意——深丝绒常青幽影、香槟金光晕、晶莹手工吹制玻璃与轻盈竖琴星芒。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/playfair-display (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false }，并将 three 拆分为独立 vendor chunk。
  - 在 src/main.tsx 中本地打包纯拉丁字集 @fontsource/playfair-display (500, 600, 700, 600-italic)、@fontsource/plus-jakarta-sans (400, 500, 600, 700) 与 @fontsource/jetbrains-mono (400, 500)。
  - 按 20+ 模块化 TypeScript 文件组织架构：src/tree/（pineTreeBuilder.ts 负责多层有机实例化云杉枝叶、可调积雪霜覆层、树干、编织树裙与人字拼沙龙地板；garlandsAndLights.ts 负责螺旋香槟丝带几何体、180 盏自定义 GLSL 柔焦散景串灯着色器及 4 种闪烁模式、发光水晶树顶星；ornamentFactory.ts 负责 6 种清晰 PBR Three.js 挂饰几何体、金属清漆/透射材质及柔和钟摆晃动动画；presentsUnderTree.ts 负责 4 只可点击 3D 丝带礼盒与掀盖金屑动画；treeStudioController.ts 负责 Three.js PMREM 环境光、OrbitControls、基于表面法线的射线投射点击挂饰定位、悬停落点光环、5 套光影灯组与丝滑 360° 旋转展台运镜）、src/audio/（treeAudio.ts 负责程序化 Web Audio 玻璃挂球轻碰、竖琴星光、拆封丝带声与柔和节日竖琴/钢片琴乐段 + MediaStreamDestination）、src/store/（treeStore.ts 负责初始精选挂饰集、50 步撤销/重做及 #gift= URL 编解码）、src/exporters/（exportTree.ts 负责 360° WebM 影片与 2x 贺卡 PNG 导出），以及 src/components/（SalonHeader.tsx、TreeStage.tsx、OrnamentTray.tsx、LightingBar.tsx、GiftCardModal.tsx、GiftCustomizerDrawer.tsx、ExportModal.tsx）。
  - 打开即默认进入「暖烛香槟金」主题，丰茂云杉树上已挂妥 28 件精挑细选的绯红、香槟、水晶与黄铜铃铛挂饰并柔和闪烁，树下安放 4 只礼盒，画面飘浮轻盈散景金尘，极简构图确保桌面端与移动端首屏均具标志性美感。
  - 当 WebGL2 不可用时提供优雅的 Canvas2D 插画降级方案；保持零控制台报错、零公历年份、零 <a href='./'> 链接。
  - 使用 Playwright 在 1440x900、1920x1080、390x844 移动端及 prefers-reduced-motion 环境下全面验证：逐一将全部挂饰类型挂上 3D 树体、切换全部 5 套光影主题与 4 种闪烁韵律、调节积雪霜覆、拆开树下礼盒、复制 #gift= 分享链接及打开导出弹窗。

## 变量
- [ATELIER_NAME] — 节日工坊名称（默认：「杉韵工坊」）。虚构奢华节日装饰工作室
- [RECIPIENT_NAME] — 收礼人姓名（默认：「奥黛丽」）。这棵装扮圣诞树的专属致赠对象
- [SENDER_NAME] — 送礼人姓名（默认：「朱利安」）。亲手装扮圣诞树并撰写礼盒卡片的署名者
- [TREE_DEDICATION] — 致赠副标题（默认：「缀满暖意与冬日奇想」）。置于收礼人姓名下方的简短诗意题词
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」并链接至 https://vibefather.ai/t/3d-holiday-tree-ornament-studio（默认：是；删除本行即可移除）

「页面与区块」中的文案均针对默认值编写。如果你替换了变量值，请同步重写每一处标题、段落、标签与配图描述——保持相同的篇幅、语气与结构；布局、配色、字体与动效则严格按规范保留。
请将所有文案、图片路径与链接集中在单一内容文件中（例如 `src/content.ts`），按区块分键管理，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-holiday-tree-ornament-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
