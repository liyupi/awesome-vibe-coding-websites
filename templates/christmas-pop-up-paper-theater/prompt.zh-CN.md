> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 圣诞立体纸剧场

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
由 [STUDIO_NAME] 打造一座非凡的、传家宝级维多利亚剪纸立体圣诞剧场与可寄赠礼物工作室，开场即呈现一幅已展开的金色背光跨页，献给 [RECIPIENT_NAME]，来自 [SENDER_NAME]，标题为‘[GIFT_HEADLINE]’。风格仿若博物馆级发光纸艺影子盒，置于温暖的红木与天鹅绒书桌之上（`#171110` 书桌、`#FBF6EC` 毛边棉浆卡纸、`#A6262F` 威尼斯绯红丝带、`#1E4638` 深冷杉绿、`#D4A853` 烫金箔、温暖 `#FFB85C` 后台 LED 辉光），构建一个丰富的多模块 WebGL/Three.js + Canvas2D 立体弹出引擎：(1) **5 个可翻转剪纸立体章节**（`01 · Snow-Arched Pine Forest`、`02 · Lantern Alpine Hamlet`、`03 · Hearthside Toymaker Mantel`、`04 · Midnight Sleigh & Constellation Sky`、`05 · Engraved Gold-Foil Dedication`），每章由 **7 层精密深度分层纸艺剪影** 构成，安装在动态折叠 V 形铰链上，可物理升起（`0° → 180°` 折叠滑块或平滑章节翻转编排），具备真实定向投射纸影、程序化纤维棉纸法线/凹凸纹理，以及温暖琥珀色背光窗孔；(2) **丝滑视差与可点击故事挂饰**——平滑阻尼指针/拖拽轨道视差，让访客在纸拱之间窥视，漂移的深度排序雪花粒子穿行于剪纸树木前后，每章另有 3 个可交互点击挂饰（烟囱猫头鹰振翅、闪烁北极星风铃、雪橇铃爆发、壁炉余烬闪耀、秘密情书丝带）；(3) **程序化 Web Audio 折纸与钢片琴音景**——切换章节时触感清脆的纸张折痕/翻页拟音，4 段原创冬季旋律中温暖闪烁的钢片琴音乐盒琶音，轻柔壁炉/风声环境滑块，以及静音安全的手势解锁；(4) **礼物个性化工作室与收礼人拆封模式**——在 *Theater Stage*（干净全出血礼物体验）与 *Customize Gift* 抽屉之间切换，可编辑收礼人、寄件人、标题、3 行献词信、背光暖度、降雪密度，以及 4 款奢华纸张版本（`Heirloom Ivory & Crimson`、`Prussian Midnight & Gold`、`Nordic Pine & Birch`、`Champagne Frost`），将整个定制剧场编码为 **零后端可分享 `#gift=` URL**（该 URL 直接以收礼人拆封模式打开，并带有动画丝带揭开开场！）；以及 (5) **真正的离线纪念品导出**——真实 **`MediaRecorder` 60fps 动画立体贺卡 `.webm`**，带同步钢片琴音频，**2x 高 DPI 可打印贺卡 `.png`**（带金箔边框与献词），以及 JSON 礼物备份。

- 受众：设计爱好者、情侣、家庭、创意人士，以及希望寄送难忘触感交互式圣诞纪念品而非扁平电子贺卡的品牌。
- 目标：让访客感受到在浏览器中捧着一座发光手工维多利亚纸剧场的惊叹，在 30 秒内完成定制，并作为一份真挚的节日礼物分享出去。
- 基调：温暖、诗意、触感博物馆级工艺：纸张纤维、金箔字体、琥珀灯笼辉光与精致钢片琴钟声。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：three（MIT）、@types/three（MIT）、lucide-react（ISC）、@fontsource/cormorant-garamond（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → 静态文件输出到 `dist/`。无后端、无服务端代码、无外部 API。
- 配置：
  - 配置 vite.config.ts，设置 base: './' 和 build: { sourcemap: false }。将 three 拆分为独立的 vendor chunk。
  - 在 src/main.tsx 中本地打包纯拉丁字符的 @fontsource/cormorant-garamond（500、600、700、600-italic）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 在 src/engine/ 下架构 18+ 个模块化 TypeScript 文件（paperTextures.ts 程序化棉麻纤维 + 毛边 alpha 遮罩 + 金箔高光 canvas 纹理，chapterSilhouettes.ts 高精度程序化 SVG/Path2D 模切剪影生成器，覆盖全部 5 个章节 x 7 个深度层，包括层叠松枝、带镂空发光窗户的高山屋顶、维多利亚壁炉钟/圣诞袜、驯鹿雪橇剪影、星座花丝与植物花环，popupStage.ts Three.js 铰链纸飞机几何体，带投射阴影的平行光、后台琥珀色体积光平面、雪花粒子层、射线检测可点击故事挂饰与平滑相机视差，paperAudio.ts 程序化 Web Audio 钢片琴音乐盒 + 清脆翻纸噪声包络 + 雪橇铃铛声 + MediaStreamDestination 捕获，filmExporter.ts 真实 60fps WebM 与 2x 可打印卡片 PNG 生成器）、src/presets/（chapters.ts、paperEditions.ts）、src/store/（theaterStore.ts，含 #gift= URL base64url 编解码与 localStorage）以及 src/components/（TopHeader.tsx、TheaterCanvas.tsx、ChapterRail.tsx、GiftCustomizerDrawer.tsx、DedicationOverlay.tsx、ShareExportModal.tsx）。
  - 打开后立即进入 Chapter 02（'Lantern Alpine Hamlet'），已展开至 100%，带发光背光高山小屋、层叠奶油色/深红色/松绿色剪纸拱门、金箔 '[GIFT_HEADLINE]' 标题横幅，以及穿过温暖琥珀色光束的细微飘雪，使桌面端与移动端首屏截图都令人惊叹。
  - 确保在 WebGL2 不可用时优雅降级为 Canvas2D 视差，零控制台错误、零日历年份、零 <a href='./'> 链接。
  - 在 Playwright 中于 1440x900、1920x1080、390x844 移动端以及 prefers-reduced-motion 下，对全部 5 个章节、折叠拉杆拖动、纸张版本切换、挂饰点击、礼物 URL 生成和导出弹窗进行彻底验证。

## 变量
- [STUDIO_NAME] — 纸艺剧场工作室名称（默认：“Atelier Papier”）。虚构的文具工作室品牌
- [RECIPIENT_NAME] — 礼物收件人姓名（默认：“Clara”）。收到圣诞剧场的人
- [SENDER_NAME] — 礼物寄件人姓名（默认：“Arthur & Mei”）。节日礼物来自谁
- [GIFT_HEADLINE] — 立体剧场标题（默认：“A Winter Eve Keepsake”）。显示在剧场舞台口上的烫金标题
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/christmas-pop-up-paper-theater（默认：是；删除此行即可移除）

“页面与区块”下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/christmas-pop-up-paper-theater?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
