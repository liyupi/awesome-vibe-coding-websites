> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 磁带未来主义卡座播放器

请严格按照下方规范构建此站点。将 [VARIABLES] 替换为你自己的内容，其余设计、交互与工程细节保持完全一致。

## 简介
面向 [BRAND] 的纯净画廊舞台（Pure Studio Stage）独立 UI 组件，居中置于均匀纯色哑光阳极氧化石板灰画布（#15181C）之上，全屏零常驻页头、零导航栏、零营销文案、零侧边栏与零页脚。舞台中央呈现一枚 70 年代末磁带未来主义机械卡座播放器组件：拉丝深色阳极氧化铝机箱内置凹嵌透明烟熏玻璃磁带视窗，窗内原创磁带外壳配两枚 60fps 丝滑旋转的六辐机械卷轴（左右磁带卷径随播放进度实时此消彼长），下方嵌有发光琥珀 CRT 荧光遥测视窗（初始加载定格于 `01:24 / 04:00` 实时等宽进度计数，并配发光琥珀 CRT 双声道 L/R VU 电平表），底部排布五枚斜面实体机械走带按键（`PLAY`、`PAUSE`、`REW`、`FF`、`EJECT`）。点击 `PLAY` 触发真正 Web Audio 合成的温暖模拟复音合成器和弦进行（经柔和模拟低通润色，内置静音开关）并驱动实时 `AnalyserNode` 双声道 VU 电平表跃动，每次按压走带键均伴随清脆机械电磁继电器咔哒声，`REW`/`FF` 启动高速卷带电机声，`EJECT` 则平滑弹开烟熏玻璃磁带舱门。静音开关、Controls 参数弹层（3 套温暖模拟磁带曲目切换、磁带抖晃温润滤波开关、复位至 01:24）与可一键复制的 shadcn/Tailwind + React TypeScript 代码抽屉统一收纳于右下角一枚默认折叠的悬浮胶囊内，其外层 `fixed` 容器必须携带 `data-vf-stage-chrome` 属性。

- 目标受众：使用 React 与 Tailwind CSS 打造复古未来主义实体器材播放器与 Web Audio 模拟乐器界面的创意开发者、音频设计师、复古科幻 UI 爱好者与设计工程师。
- 核心目标：在纯粹的 `#15181C` 哑光阳极氧化石板灰舞台中央呈现一枚极具标志性的 70 年代末磁带未来主义机械卡座播放器，让烟熏玻璃下旋转的六辐卷轴、发光琥珀 CRT 双声道 VU 电平表、斜面机械走带键、温暖模拟合成器和弦与清脆电磁继电器咔哒声带来令人欲罢不能的实体操控感。
- 整体调性：70 年代末航天工业器材工艺、哑光阳极氧化石板灰精密感、暖琥珀 CRT 荧光温度与厚重机械继电器触感。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：react (MIT)、react-dom (MIT)、lucide-react (ISC)、tailwindcss (MIT)、@tailwindcss/vite (MIT)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/ibm-plex-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'`、`plugins: [react(), tailwindcss()]` 与 `build: { sourcemap: false }`。
  - 在 `src/main.tsx` 中引入自托管字体 `@fontsource/space-grotesk`（500, 600, 700）、`@fontsource/ibm-plex-sans`（400, 500, 600）与 `@fontsource/jetbrains-mono`（400, 500, 600, 700）；零外部 CDN 链接。
  - 组织清晰模块化目录：`src/content.ts`、`src/types/deck.ts`、`src/lib/tapeAudioEngine.ts`、`src/lib/exportTsx.ts`、`src/hooks/useReducedMotion.ts`、`src/components/CassetteBaySvg.tsx`、`src/components/AmberVuMeter.tsx`、`src/components/TransportKeyBank.tsx`、`src/components/CassetteTapeDeck.tsx`、`src/components/StageCornerChrome.tsx`、`src/components/ControlsPopover.tsx`、`src/components/CodeDrawer.tsx`、`src/App.tsx`、`src/main.tsx`、`src/index.css`。
  - 关键要求：将右下角悬浮控制胶囊外层容器（含静音开关、Controls 弹层触发器与 Code 抽屉触发器）固定定位于 `fixed bottom-4 right-4`（距边 16px），并务必在该外层 `fixed` 包装元素上标注精确 HTML 属性 `data-vf-stage-chrome`，以便卡片缩略图与悬停预览视频自动隐藏角落控制栏，同时在线演示保持 100% 可交互。
  - 关键要求：外层 100dvh 舞台视口严格保持均匀纯色 `#15181C`！绝不可让琥珀 CRT 辉光或径向渐变外溢至视口边缘；所有荧光晕染与倒角光影均严格限制在居中卡座机壳内部。
  - 在 `src/components/CassetteBaySvg.tsx` 中绘制高工艺原创矢量磁带置入凹嵌烟熏玻璃视窗（`bg-[#0B0D10]` 配斜向玻璃反光细纹与柔和橄榄灰边框）：呈现原创奶白与橄榄条纹纸质磁带贴标（`[TAPE_TITLE]`、`[TAPE_SPEC]`）、深色半透明带桥、主导轴压带轮与两枚由 `requestAnimationFrame` 60fps 驱动旋转的六辐机械卷轴（SVG `<g>` 严格居中轴心旋转）。根据播放进度 `positionSec / 240`（初始静息位置 `84s` 对应 `01:24 / 04:00`）实时计算供带轮（左）与收带轮（右）磁带卷径，让磁带随走带与倒带肉眼可见地在两轮之间转移；按下 `EJECT` 时平滑弹起倾斜磁带舱门并亮起凹嵌 `NO TAPE · PRESS EJECT TO LOAD` 琥珀提示。
  - 在 `src/components/AmberVuMeter.tsx` 中构建下沉式暗黑琥珀 CRT 荧光视窗（`bg-[#0C0A06]` 配细腻 CRT 扫描微栅格与暖 `#FFB000` 荧光晕）：展示锐利等宽磁带计数器（`01:24 / 04:00`）、走带状态徽章（`STANDBY`、`PLAY`、`PAUSE`、`REW <<`、`FF >>`、`EJECTED`）、计数器下方细长可点击/拖拽进度条，以及双声道（`CH-L` / `CH-R`）分段发光琥珀至橙红（`#FFB000` -> `#EA580C`）CRT VU 电平表配峰值保持点。即便在初始 `STANDBY` 待机态未点击前，也呈现克制温润的琥珀基线微光（`-20 dB` 轻呼吸刻度）确保首帧即鲜活有神，点击播放后实时接入 Web Audio `AnalyserNode` 驱动动态电平。
  - 在 `src/components/TransportKeyBank.tsx` 中构建五枚厚实斜面机械走带实体键（`PLAY`、`PAUSE`、`REW`、`FF`、`EJECT`）：顶部金属倒角高光、凹陷键槽、丝印技术标识、激活态琥珀/朱红指示灯条，以及锁止下压态（`translateY(2px)` + 更深内阴影，如播放时 `PLAY` 保持机械锁止，`REW`/`FF` 高速穿梭直至按下 `PAUSE`/`PLAY`，`EJECT` 解锁全键并弹开烟熏玻璃舱门）。
  - 在 `src/lib/tapeAudioEngine.ts` 中纯用 Web Audio API 合成（零外部音频文件，严格由首次点击解锁）：（1）每次按压走带键合成逼真机械电磁继电器咔哒声（95Hz 低中频撞击 + 1800Hz 带通金属触点清脆瞬态，约 35ms），`EJECT` 配更沉厚的双段弹簧锁扣声；（2）按下 `PLAY` 后驱动温暖模拟复音和弦进行调度器（Controls 中可选 3 套虚构磁带曲目：「轨道漂流 Orbital Drift」Fmaj9 -> Em7 -> Dm9 -> Cmaj7、「地平线夜曲 Horizon Nocturne」Am9 -> Fmaj7 -> Dm9 -> E7sus4、「阳极晨光 Anodized Dawn」Dmaj9 -> Bm7 -> Gmaj7 -> A6），由微失谐温暖锯齿波与三角波经模拟低通滤波器（`950Hz` 柔和谐振 + 慢速 LFO 磁带微抖晃调制）送入主 `GainNode` 与立体声分路 `AnalyserNode` 驱动双通道 VU 表；（3）`REW`/`FF` 合成柔和高速马达卷带声；（4）前面板与右下角胶囊均提供即时闭音静音开关。
  - 确保 `CassetteTapeDeck.tsx` 与 `StageCornerChrome` 彻底解耦，使代码抽屉可一键复制干净独立的 shadcn/Tailwind + React TypeScript 组件代码。

## 变量
- [BRAND] — 虚构音频硬件品牌（默认：「矢量声学」）。丝印于阳极氧化前面板与导出 TSX 文件头的虚构 70 年代工业音响厂商名。
- [MODEL_CODE] — 机身型号与走带代号（默认：「CT-78 · ANALOG TRANSPORT」）。印制于机箱右上边框的精炼等宽型号铭文（严禁公历年份）。
- [TAPE_TITLE] — 磁带外壳贴标名（默认：「ORBITAL DRIFT · SIDE A」）。透过烟熏玻璃窗可见的磁带外壳纸标曲目名。
- [TAPE_SPEC] — 磁带配方规格签（默认：「CR-O2 · C-60 · DOLBY OFF」）。印制于磁带纸标上的紧凑磁性配方技术标注。
- [CREDIT] — 在页脚保留细小的「Template by VibeFather」署名链接至 https://vibefather.ai/t/cassette-tape-audio-deck-widget（默认：是；删除本行即可移除）

下方「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按相同长度、调性与结构改写全部标题、段落、标签与画面文案，同时完整保留布局、配色、字体与动效规范。
将全部文案、资源路径与链接集中维护在单一内容文件中（例如 `src/content.ts`），按区块键名组织，方便后续无需改动组件即可快速替换。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/components/cassette-tape-audio-deck-widget?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
