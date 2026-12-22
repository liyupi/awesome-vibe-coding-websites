> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 岛屿邮路游戏

请严格按照以下规范构建该网站。将 [VARIABLES] 替换为你自己的值，其余设计与实现细节保持不变。

## 简介
为[AUDIENCE]打造 [BRAND]——一款运行于虚构[SETTING]「[ISLAND_NAME]」之上的原创第三人称 3D 探索游戏。默认副标题为「三枚邮戳，一扇敞开的门。」玩家将徒步引导一位原创邮差，以任意顺序探访风之祠、河之祠与山之祠，各盖得一枚邮戳，随后开启朝北的神庙大门完成最终投递。整个产品就是 index.html 这一张可直接游玩的静态页面，以鲜活运转的 3D 岛屿本身作为首屏视觉锚点，不设任何营销落地页。

- 目标受众：独立开发者、前端工程师、设计师、创意编程学习者，以及偏爱舒缓探索体验的休闲玩家。界面须以简短说明、宽容的碰撞判定、清晰路标以及无倒计时无战斗的松弛节奏，友善迎接初次接触 3D 游戏的玩家，同时保持世界数据与游戏逻辑清晰易改。
- 核心目标：交付一套完整且零压力的游戏闭环：从邮局出发、沿着土路漫步、以任意顺序发现并激活三座小祠、目睹每枚邮戳盖入路线手账、集齐第三枚后开启神庙大门、跨过门槛并抵达带重玩与重置按钮的完成面板。在当前设备上保留已收集邮戳，并让键盘与触屏操作体验完全对等。
- 语气风格：温和、田园、充满好奇、富有手作触感且安静乐观。采用精炼原创的简体中文田野手账式文案、友善的路牌指引与细腻的环境细节。没有战斗、血条、倒计时、失败惩罚、说教文案、宏大奇幻设定、纸鹤吉祥物，也不提及任何现有游戏或 AI 产品。

## 技术栈
- 框架：Vite 6 + TypeScript 5
- 样式：原生 CSS
- 依赖库：three (MIT), lucide (ISC), @fontsource-variable/fraunces (OFL-1.1), @fontsource-variable/dm-sans (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 中输出静态文件。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 基于 Vite 原生 TypeScript 模板初始化，npm 脚本配置 dev=vite、build=tsc && vite build、preview=vite preview。切勿引入 React、物理引擎、大型游戏引擎或其他渲染框架。
  - 在 vite.config 中设置 base 为 './'、build.outDir 为 'dist'、build.emptyOutDir 为 true、build.sourcemap 为 false。开启 TypeScript 严格模式，仅在 dist/ 中输出静态文件。
  - 仅安装 three、lucide、@fontsource-variable/fraunces 与 @fontsource-variable/dm-sans 作为运行时依赖，外加 Vite 与 TypeScript 开发依赖。仅导入 Fraunces 600/700、DM Sans 400/500/600/700 以及实际使用到的 Lucide 图标。
  - 按以下模块组织代码：src/content.ts、main.ts、terrain.ts、scene.ts、player.ts、quests.ts、controls.ts、ui.ts、audio.ts 与 styles.css。将纯路线与碰撞数据和 Three.js 渲染逻辑解耦分离。
  - 将 BRAND、ISLAND_NAME、SETTING、AUDIENCE、TAGLINE、三座小祠名、路牌文字、目标提示、指引文案、弹窗文案、按钮标签与无障碍文案全部集中于 src/content.ts。当变量值改变时，同步重写与风貌相关的地名、植被配色与场景点缀，同时保持坐标、三邮戳机制与界面结构不变。
  - 根据 BRAND 与 ISLAND_NAME 派生稳定的 localStorage 键名与装饰随机种子。仅持久化已收集小祠 ID、完成状态与音效偏好；页面重载时恢复已集邮戳及已开启大门，但将邮差放回邮局门口起点，而非恢复到可能不安全的坐标。
  - 单一 index.html 内置 WebGL 画布与语义化 HTML 浮层。须等待 document.fonts.ready 后再绘制任何 CanvasTexture 路牌。全部字体、脚本、图标与代码生成视觉均本地打包，零远程资源或 API。
  - 仅对装饰性树木、灌木、岩石与落叶偏移使用确定性随机种子；路径样条、小祠位置、神庙坐标、碰撞体形状与任务结果保持完全确定。控制渲染开销、页面隐藏时自动暂停，并在卸载时完整释放所有几何体、材质、纹理、监听器、音频节点与渲染器。

## 变量
- [BRAND] — 邮政服务名称（默认值："琥珀驿邮"）。虚构的小型邮政机构名，用于页面标题、路线手账、邮局木屋与本地存档键名。
- [ISLAND_NAME] — 岛屿名称（默认值："琥珀屿"）。虚构岛名，用于欢迎文案、路线手账与通关面板。
- [SETTING] — 岛屿风貌设定（默认值："秋日林地海岛"）。世界的季节与地貌主题；可据此调整植被色点与场景点缀而不改动路线。
- [AUDIENCE] — 目标玩家群体（默认值："偏爱静谧探索的玩家"）。目标受众描述，自然融入帮助说明而非生硬元标签。
- [TAGLINE] — 游戏副标题（默认值："三枚邮戳，一扇敞开的门。"）。展示在游戏名称下方并在通关时呼应的一句原创标语。
- [CREDIT] — 在完成面板与帮助抽屉底部保留一行小字「Template by VibeFather」链接至 https://vibefather.ai/t/island-postal-route-game（默认：保留；删除此行即可移除）

「页面与区块」中的文案基于默认值编写。如果你的变量值不同，请按相同的篇幅、语气与结构重写所有标题、段落、标签与图片说明；布局、色彩、字体与动效规范保持不变。
将全部文案、图片路径和链接集中存放在单个内容文件（例如 `src/content.ts`）中并按区块分键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/island-postal-route-game?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
