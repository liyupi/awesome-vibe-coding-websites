> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 模块化 Eurorack 合成器工坊

请严格按照下方规范构建本网站。用你的自定义内容替换 `[VARIABLES]` 中的变量，其余设计、交互与工程规范保持不变。

## 简介
构建交互式 Three.js 3D 定制 Eurorack 模块化合成器机箱配置器与浏览器实时声学实验室 [BRAND]，重点展示由 [WORKSHOP_CITY] 手工装配的 [CHASSIS_SERIES]（价格单位：[CURRENCY_SYMBOL]，交付周期：[LEAD_TIME]）。访客可自由环绕浏览程序化建模的 84HP 3U 精加工铝合金扁平机箱、切换侧板材质、在 5 个实时机架槽位间替换原创 VCO/VCF/Delay/Sequencer/Envelope/Wavefolder 模块并实时重算 3D 几何模型与 HP/mA 功耗、在 3.5mm 插孔间连线发光悬垂的 3D 硅胶跳线，并通过 8 步音序器与试听琴键弹奏真实的 Web Audio API 模拟合成器音色，配合 60fps 实时 CRT 示波器波形显示与滑出式定制报价清单抽屉——全程 100% 本地运行，零外部素材、零后端接口、零公历年份与日期。

- 目标受众：电子音乐人、声音设计师、硬件合成器玩家、精品音频硬件电商门店以及探索交互式 3D 硬件配置器与 Web Audio 声学体验的创意开发者。
- 核心目标：让访客在实时交互 3D 中可视化组装定制 84HP Eurorack 机箱，听见随模块与跳线路径实时变化的模拟风格合成器音色，精准校核 HP 槽宽与电源毫安余量，并一键导出或预约定制装机报价。
- 品牌语气：富有机械触感的工业工程美学与磁带未来主义声学实验室气质：利落丝印标尺、精密校准的荧光遥测读数、扎实的硬件工艺细节，零浮夸噱头。

## 技术栈
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API 调用。
- Setup:
  - 在 vite.config.ts 中设置 base: './' 与 build: { sourcemap: false }，确保相对静态资源路径正确解析且不生成 Source Map。
  - 在 src/main.tsx 中本地引入 @fontsource/space-grotesk（500、600、700）、@fontsource/inter（400、500、600）与 @fontsource/jetbrains-mono（500、600、700），并在 tailwind.config.ts 中配置 display、sans 与 mono 字体族。
  - 将全部品牌变量（[BRAND]、[CHASSIS_SERIES]、[WORKSHOP_CITY]、[CURRENCY_SYMBOL]、[LEAD_TIME]）、3 款机箱侧板材质（原色拉丝铝、哑光碳黑阳极氧化、手擦胡桃木侧板）、8 款原创虚构 Eurorack 模块（PG-101 Dual VCO 18HP、PG-204 Ladder VCF 16HP、PG-310 Analog Delay 16HP、PG-408 8-Step Sequencer 20HP、PG-502 Dual ADSR Env 14HP、PG-601 Sub-Harmonic Osc 18HP、PG-705 Stereo Wavefolder 16HP、PG-809 Clock & LFO Hub 14HP——每款包含 HP 宽度、+12V/-12V 毫安功耗、价格、面板主题、旋钮数、插孔坐标与简介）、4 套预设跳线方案、4 条可开关硅胶跳线路径与默认 8 步音序音符统一集中在 src/content.ts 中。
  - 严格使用程序化 Three.js 网格、程序化 CanvasTexture 丝印面板与拉丝金属粗糙度贴图、带阻尼的 OrbitControls、射线检测点击选中机架槽位、TubeGeometry 悬垂悬链线发光硅胶跳线以及精调三点光+轮廓光构建 3D 机箱场景，确保暗色阳极铝机箱与彩色跳线在 WebGL 中明锐清晰，零外部 .glb 或 HDRI 文件。
  - 在 src/audio/synthEngine.ts 中实现本地 Web Audio API 模拟合成器引擎，包含双失谐振荡器（sawtooth/square/triangle）、带谐振的低通 BiquadFilter、反馈式 DelayNode、连接 LFO 跳线时生效的 LFO 调制、驱动 60fps HTML Canvas CRT 示波器的 AnalyserNode 以及 8 步时钟调度器。AudioContext 仅在用户首次点击交互后初始化，默认静音/停止直至用户主动触发。
  - 以 [BRAND] 为命名空间，将当前 5 槽位模块配置、机箱侧板材质、激活跳线列表、合成器参数（波形、截止频率、谐振、延迟时间、BPM、8 步门控开关）以及报价配件勾选项持久化至 localStorage。

## 变量
- [BRAND] — 模块合成器工作室品牌名（默认值：「跳线矩阵工坊」）。展示在顶栏、机箱铭牌丝印与定制报价单中的虚构硬件工坊名称。
- [CHASSIS_SERIES] — 旗舰 Eurorack 机箱型号标签（默认值：「Skiff-84 · 3U 精加工铝合金机箱」）。显示在页头徽章与报价汇总中的硬件系列短标。
- [WORKSHOP_CITY] — 硬件装配工作室地点（默认值：「波特兰 · 模拟装配工坊」）。展示在规格抽屉与页脚署名处的虚构工坊副标题。
- [CURRENCY_SYMBOL] — 模块与报价货币符号（默认值：「¥」）。用于机箱底价、模块单价与总报价前缀。
- [LEAD_TIME] — 定制装机交付周期说明（默认值：「4–6 个工作日台架测试发货」）。展示在报价抽屉内的相对交付文案（严禁公历日期）。
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」链接至 https://vibefather.ai/t/3d-modular-synthesizer-eurorack-lab（默认：保留；删除本行即可移除）

下方「页面与区块」中的示例文案按默认值编写。若你的自定义变量值不同，请按相同字数篇幅、品牌语气与信息结构重写全部标题、段落、标签与参数文案；版式布局、配色体系、字体层级与动效规范保持不变。
请将全部文案、模块目录与配置集中存放在单一内容文件（例如 `src/content.ts`）中并按区块索引，方便后续无需改动组件代码即可快速替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-modular-synthesizer-eurorack-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
