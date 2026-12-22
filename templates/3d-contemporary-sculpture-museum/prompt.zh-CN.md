> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 当代雕塑博物馆

严格按照以下说明构建本网站。将 `[VARIABLES]` 替换为你自己的内容；其余所有规范保持不变。

## 简介
为位于 [CITY] 的 [BRAND] 打造一座可漫游、可环绕观览的 Three.js 3D 当代艺术雕塑馆，呈现由 [CURATOR_NAME] 策展的「[EXHIBITION_TITLE]」特展。展馆坐落于阳光倾泻的粗野主义洞石混凝土中庭之内，顶部格栅天窗将充满戏剧张力的暖色日光束投射在五件原创程序化 3D 雕塑装置之上。访客可自由旋转/平移视角，点击任意雕塑或按下数字键 1–5（以及上一件/下一件导览箭头），丝滑飞入私密的展厅最佳观赏构图，同时展开侧滑策展展签抽屉；还可自由切换「晨光天窗」「正午禅意」「夜场展厅射灯」三种建筑光影模式，借助交互式 2D 展馆平面小地图自由导航，按需开启柔和的 Web Audio 展厅共振泛音，并打开支持打印的展览画册视图。

- 目标受众：博物馆、当代艺术画廊、建筑事务所、文化艺术基金会以及展示空间 3D 展览的数字艺术家。
- 目标：在首帧即营造出静谧高雅的建筑美术馆氛围——真实沐浴阳光的混凝土墙面、温润的洞石肌理、美术馆级程序化雕塑以及如丝顺滑的镜头调度。
- 语气与格调：建筑级静谧感、策展学术知性、温润画廊日光、克制内敛的美术馆平面排版。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 输出静态文件。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 在 `vite.config.ts` 中设置 `base: './'` 与 `build: { sourcemap: false }`，确保相对路径资源在任意子目录下均可正常加载。
  - 在 `src/main.tsx` 中直接导入 `@fontsource/cormorant-garamond`（500、600、700）、`@fontsource/plus-jakarta-sans`（400、500、600）与 `@fontsource/jetbrains-mono`（400、500）。
  - 为 `WebGLRenderer` 配置 `antialias: true`、`preserveDrawingBuffer: true`、`PCFSoftShadowMap` 与 `ACESFilmicToneMapping`，并在 WebGL 不可用时提供清晰的 Canvas2D 建筑立面降级画面——全程零控制台报错。
  - 通过程序化生成洞石石灰岩与磨光混凝土 `CanvasTextures`，赋予中庭墙面、展台基座与水磨石地面真实触感与日光漫反射，避免廉价平滑的无纹理多边形观感。
  - 将品牌变量、全部 5 件雕塑装置信息（作品名、尺寸、材质、策展评述、相机聚焦坐标）、光影氛围预设及键盘快捷键（1-5、←/→、Esc）统一收拢在 `src/content.ts` 中。
  - 在 `src/audio.ts` 中纯通过 Web Audio API 合成克制的可选青铜钟鸣/展厅空间共振泛音（仅在用户交互后初始化，默认静音并配备安静的音效开关），同时内置支持 `@media print` 的整洁展览画册弹窗。

## 变量
- [BRAND] — 美术馆或艺术机构名称（默认：「索尔当代艺术基金会」）。虚构的当代艺术基金会名称
- [EXHIBITION_TITLE] — 展览名称（默认：「重力与日光之形」）。当前雕塑展标题
- [CURATOR_NAME] — 策展人署名（默认：「埃琳娜·马尔凯蒂」）。展厅展签上的虚构策展人姓名
- [CITY] — 展馆所在城市（默认：「米兰」）。页眉与印刷画册中标注的城市
- [CREDIT] — 在页脚保留一处小巧的「Template by VibeFather」链接，指向 https://vibefather.ai/t/3d-contemporary-sculpture-museum（默认：是；删除此行即可移除）

「页面与区块」下的文案按上述默认值撰写。如果你的变量值不同，请相应重写所有标题、段落、标签与图片说明——保持相近长度、语气与结构；布局、色彩、字体与动效严格按规范保留。
将所有文案、图片路径与链接集中存放在同一内容文件中（例如 `src/content.ts`），按区块键值索引，方便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-contemporary-sculpture-museum?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
