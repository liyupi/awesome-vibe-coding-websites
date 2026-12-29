> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 新拟态智能恒温器旋钮

请严格按照下方规范构建此站点。将 [VARIABLES] 替换为你自己的内容，其余设计、交互与工程细节保持完全一致。

## 简介
面向 [BRAND] 的纯净画廊舞台（Pure Studio Stage）独立 UI 组件，居中置于均匀纯色哑光瓷铝画布（#E8ECF2）之上，全屏零常驻页头、零导航栏、零营销首屏文案、零侧边栏与零页脚。舞台中央呈现一枚立体浮雕质感的新拟态（Neumorphism）软 UI 智能家居旋转恒温器控制台，房间名为「[ROOM_NAME]」（「[BRAND] · [SENSOR_TAG]」），纯粹由双向柔光雕塑成形（左上纯白高光 #FFFFFF + 右下冷灰建筑阴影 #C5CDD9），配备支持指针流畅拖拽的 270 度径向温度圆弧（16.0°C 至 28.0°C，0.5°C 精准刻度档位）、随温度从冰川青（16°C，#06B6D4）经植物翡翠绿（21°C，#10B981）平滑渐变至暖阳琥珀（28°C，#F59E0B）的发光环境色环、浮雕哑光中央旋钮（默认「Comfort」模式显示 21.5°C 利落等宽数字与室内实测温标）、4 枚激活时按压陷入凹槽的软 UI 模式胶囊（「Eco」「Comfort」「Cool」「Boost」）、清晰的室内「[HUMIDITY_LABEL]」读数（46% RH）、微调「-」/「+」实体按键，以及每步进 0.5°C 触发的柔和手势解锁 Web Audio 机械棘轮咔哒声。静音开关、Controls 参数弹层（°C / °F 单位切换、房间分区切换、重置 21.5°C）与可一键复制的 shadcn/Tailwind + React TypeScript 代码抽屉统一收纳于右下角一枚默认折叠的悬浮胶囊内，其外层 `fixed` 容器必须携带 `data-vf-stage-chrome` 属性。

- 目标受众：使用 React 与 Tailwind CSS 探索地道新拟态软 UI 与硬件触感交互的产品设计师、智能家居前端工程师与设计系统创作者。
- 核心目标：在纯粹的 #E8ECF2 哑光瓷铝画布中央呈现一枚标志性的新拟态智能恒温器旋钮，让柔光浮雕与内凹阴影、冰川青至翡翠绿至暖阳琥珀的连续温感色环、指针顺滑旋控物理与精密机械棘轮刻度声浑然一体、触手可及。
- 整体调性：哑光瓷铝软 UI 雕塑感、建筑级极简克制、连续温感发光色环与精密机械旋钮触感。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：react (MIT)、react-dom (MIT)、lucide-react (ISC)、tailwindcss (MIT)、@tailwindcss/vite (MIT)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'`、`plugins: [react(), tailwindcss()]` 与 `build: { sourcemap: false }`。
  - 在 `src/main.tsx` 中引入自托管字体 `@fontsource/plus-jakarta-sans`（500, 600, 700）、`@fontsource/inter`（400, 500, 600）与 `@fontsource/jetbrains-mono`（400, 500, 600）；零外部 CDN 链接。
  - 组织清晰模块化目录：`src/content.ts`、`src/types/thermostat.ts`、`src/lib/thermalColor.ts`、`src/lib/detentAudio.ts`、`src/lib/exportTsx.ts`、`src/hooks/useReducedMotion.ts`、`src/components/RotaryDial.tsx`、`src/components/NeumorphismThermostat.tsx`、`src/components/StageCornerChrome.tsx`、`src/components/ControlsPopover.tsx`、`src/components/CodeDrawer.tsx`、`src/App.tsx`、`src/main.tsx` 与 `src/index.css`。
  - 关键要求：将右下角悬浮控制胶囊外层容器（含静音开关、Controls 弹层触发器与 Code 抽屉触发器）固定定位于 `fixed bottom-4 right-4`（距边 16px），并务必在该外层 `fixed` 包装元素上标注精确 HTML 属性 `data-vf-stage-chrome`，以便缩略图与悬停预览视频自动隐藏角落控制栏，同时在线演示保持 100% 可交互。
  - 关键要求：外层 100dvh 舞台视口严格保持均匀纯色 #E8ECF2 哑光瓷铝底面，严禁出现外围暗角、径向背景墙或漂浮装饰光斑。
  - 在 `src/index.css` 中定义纯粹精准的新拟态景深令牌，以 #E8ECF2 为基底、#FFFFFF 为左上柔光高光、#C5CDD9 为右下冷灰投影：浮雕外机壳（`box-shadow: -14px -14px 28px #FFFFFF, 14px 14px 28px #C5CDD9, inset 1px 1px 0 rgba(255,255,255,0.85)`）、浮雕中央陶瓷圆盘（`-8px -8px 18px #FFFFFF, 8px 8px 18px #C5CDD9`），以及圆环轨道槽与激活态模式胶囊的内凹阴影（`inset 5px 5px 10px #C5CDD9, inset -5px -5px 10px #FFFFFF`）。
  - 在 `src/lib/thermalColor.ts` 中编写 16.0°C 至 28.0°C 连续平滑 RGB/HSL 温感色彩插值：16.0°C 对应冰川青（#06B6D4）、21.0°C 对应植物翡翠绿（#10B981）、28.0°C 对应暖阳琥珀（#F59E0B），同步返回主弧描边色、柔和环境光晕与直觉气候状态文案（≤18.5°C 清凉制冷、19.0–23.0°C 平衡舒适、23.5–25.5°C 温和暖意、≥26.0°C 速热强效）。
  - 构建 `src/components/RotaryDial.tsx`（桌面端直径 256px，移动端紧凑 232px），采用稳健的 Pointer Events 极角计算（`pointerdown` + `setPointerCapture` + `pointermove`，基于圆心 `atan2` 精准映射至 135°–405° 开口向下的 270 度圆弧，以 0.5°C 步进平滑钳位在 `[16.0, 28.0]` 且绝无越界跳变，并支持 `role='slider'` 键盘方向键调温）。外环精绘 25 道径向精密刻度线、内凹环形轨道槽、随目标温度连续填充发光的 SVG 温感弧线、可拖拽陶瓷圆形拇指滑块（内嵌温感色点），以及中央浮雕瓷铝表盘展示大号高对比深石墨灰 #1E293B 等宽目标温度（21.5°C）、室内实测微标（Indoor 20.5°C）与气候状态副标。
  - 在 270 度圆弧底部开口两侧排布精致浮雕圆形「-」与「+」0.5°C 步进按键（清晰露出 16° 与 28° 端点刻度），点击微调即刻触发柔和机械棘轮声。
  - 在旋钮下方排布 4 枚智能家居模式胶囊：「Eco」（18.5°C，44% RH）、「Comfort」（21.5°C，46% RH，默认激活令首屏绽放温润翡翠色环）、「Cool」（17.0°C，42% RH）与「Boost」（26.0°C，48% RH）。点击任一模式胶囊即顺滑下压成地道新拟态内凹槽，点亮色环同色 LED 指示点，并驱动旋钮弧线与色环平滑滑向预设温度；手动旋调则自动同步状态。
  - 在 `src/lib/detentAudio.ts` 中纯用 Web Audio API 合成（零外部音频文件，严格由用户首次交互手势解锁）：每跨越一个 0.5°C 档位触发清脆机械旋钮棘轮咔哒声（2200Hz 11ms 短促带通点击叠加细腻 190Hz 陶瓷腔体微闷响），按下 4 枚模式胶囊时触发稍沉稳的双段柔触开关音。
  - 确保 `NeumorphismThermostat.tsx` 与 `StageCornerChrome` 彻底解耦，使代码抽屉可一键复制干净独立的 shadcn/Tailwind + React TypeScript 组件代码。

## 变量
- [BRAND] — 虚构智能家居品牌名（默认：「微岚智控」）。用于页面标题、顶栏眉标与导出 TSX 文件头的虚构建筑环境控制品牌名。
- [ROOM_NAME] — 房间分区名称（默认：「起居画室」）。显示于恒温器控制台左上角的当前温控房间名。
- [SENSOR_TAG] — 分区传感徽标（默认：「ZONE 01 · AUTO」）。紧凑等宽温控分区标识（严禁公历年份）。
- [HUMIDITY_LABEL] — 湿度指标标签（默认：「室内湿度」）。与室内相对湿度百分比读数搭配的简洁说明文字。
- [CREDIT] — 在页脚保留细小的「Template by VibeFather」署名链接至 https://vibefather.ai/t/neumorphism-smart-thermostat（默认：是；删除本行即可移除）

下方「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按相同长度、调性与结构改写全部标题、段落、标签与画面文案，同时完整保留布局、配色、字体与动效规范。
将全部文案、资源路径与链接集中维护在单一内容文件中（例如 `src/content.ts`），按区块键名组织，方便后续无需改动组件即可快速替换。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/components/neumorphism-smart-thermostat?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
