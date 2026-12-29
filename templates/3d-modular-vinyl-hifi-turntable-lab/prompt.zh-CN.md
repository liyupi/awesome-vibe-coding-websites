> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 模块化黑胶 Hi-Fi 唱机工坊

请严格按照下方规范构建本网站。用你的自定义内容替换 `[VARIABLES]` 中的变量，其余设计、交互与工程规范保持不变。

## 简介
构建交互式 Three.js 3D 发烧级皮带驱动黑胶唱机与配套甲类电子管唱放配置工坊店面 [BRAND]，呈现由 [WORKSHOP_CITY] 手工调校的 [DECK_MODEL]（价格单位：[CURRENCY_SYMBOL]，交付周期：[LEAD_TIME]）。访客可自由环绕观赏配有持续旋转细纹黑胶转盘与外露传动皮带的雕塑感程序化 3D 唱机，切换底座材质（手擦美国胡桃木、喷砂阳极银铝、烟熏北欧白蜡木），定制碳纤维/钛合金/拉丝黄铜唱臂与实心黄铜/不锈钢/钨钢配重锤及唱片镇，切换 33.3/45 RPM 转速体验真实转盘惯性与唱臂落针联动动画，试听基于本地 Web Audio API 合成的温暖模拟黑胶律动并观察双模拟 VU 电平表实时摆动，以及滑出定制工坊规格结算抽屉——全部 100% 本地运行，零外部 3D/音频/CDN 素材，且全站零公历年份与日期。

- 目标受众：黑胶唱片收藏家、Hi-Fi 发烧友、精品声学工业工坊、中古奢华家居音响品牌，以及打造明亮展厅级 3D 硬件电商的创意工程师。
- 核心目标：让收藏者在柔和日光 3D 舞台中细品定制皮带驱动唱机与微光电子管唱放的每处材质工艺，听见随 33/45 RPM 与电子管暖度实时变化的温润 Web Audio 黑胶律动，审阅精密声学参数并一键下单预约定制。
- 品牌语气：中古现代静奢格调与温润棉纸建筑级工艺：美术馆式克制留白、温厚实木与精车黄铜质感、从容衬线排版节奏与可信 Hi-Fi 工程精度。

## 技术栈
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API 调用。
- Setup:
  - 在 vite.config.ts 中设置 base: './' 与 build: { sourcemap: false }，确保相对静态资源路径正确解析且不生成 Source Map。
  - 在 src/main.tsx 中本地引入 @fontsource/cormorant-garamond（500、600、700）、@fontsource/plus-jakarta-sans（400、500、600、700）与 @fontsource/jetbrains-mono（500、600、700），并在 tailwind.config.ts 中映射为 display/serif、sans 与 mono 字体族。
  - 将全部品牌变量（[BRAND]、[DECK_MODEL]、[WORKSHOP_CITY]、[CURRENCY_SYMBOL]、[LEAD_TIME]）、3 款底座材质（手擦美国胡桃木、喷砂阳极银铝、烟熏北欧白蜡木——含整机质量 kg、工艺说明、色块 HEX 与价差）、3 款唱臂组件（9 英寸编织碳纤维、9 英寸缎面钛合金、10 英寸拉丝香槟黄铜）、3 款配重与唱片镇组合（实心精车黄铜、喷砂不锈钢、哑光黑曜钨钢）、3 款黑胶压片色标（暖赭工作室版、钴蓝爵士版、鼠尾草环境音版）、配套甲类电子管唱放开关以及 3 项工坊结账配件集中管理在 src/content.ts 中。
  - 严格使用程序化 Three.js 几何体与程序化 CanvasTexture（温润胡桃木纹、烟熏白蜡木纹、拉丝银铝、同心高光黑胶纹路、印刷纸质唱片圆标、黄铜滚花纹理）构建 3D 唱机与双三极管唱放前级，置于浅暖纸色画廊基座舞台（#F6F1E7 背景）配合柔和三点日光与灯丝暖光点光源，带阻尼 OrbitControls、严格按 33.3 RPM / 45 RPM 比例的连续转盘旋转，以及落针/抬臂时的平滑运动学唱臂摆动。
  - 在 src/audio/vinylSynth.ts 中实现本地 Web Audio API 温暖模拟黑胶律动合成器，通过柔和的 WaveShaper 电子管饱和染色、低通音色滤波、轻柔滤波黑胶炒豆底噪及驱动双模拟 VU 表的立体声 AnalyserNode，演奏舒缓的中古电钢/模拟铺底和弦进行。切换 33.3/45 RPM 平滑改变播放速度与谐波暖度；AudioContext 仅在用户显式点击（落针试听/播放）后初始化，页面加载默认静音。
  - 以 [BRAND] 为命名空间，将底座材质、唱臂、配重/唱片镇、黑胶压片色标、电子管唱放开关、RPM 转速（33 或 45）、电子管暖度值及结算配件持久化至 localStorage。

## 变量
- [BRAND] — 发烧音响工坊品牌名（默认值：「木声唱研」）。显示在顶栏、底座铭牌与规格结算单中的虚构中古唱机与 Hi-Fi 工坊名称。
- [DECK_MODEL] — 旗舰皮带驱动唱机型号（默认值：「Reference One · 皮带驱动参考级」）。展示在顶部工坊栏与逐项规格清单中的型号短标。
- [WORKSHOP_CITY] — 声学工坊地点（默认值：「苏黎世 · 聆听工坊」）。展示在规格抽屉与低调页脚署名处的虚构工作室副标题。
- [CURRENCY_SYMBOL] — 定价货币符号（默认值：「¥」）。用于基础整机价、升级配件价差与结算总额前缀。
- [LEAD_TIME] — 手工装配交付周期说明（默认值：「10–14 天台架手工校准发货」）。展示在结算抽屉内的相对交付说明（严禁公历日期）。
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」链接至 https://vibefather.ai/t/3d-modular-vinyl-hifi-turntable-lab（默认：保留；删除本行即可移除）

下方「页面与区块」中的示例文案按默认值编写。若你的自定义变量值不同，请按相同字数篇幅、品牌语气与信息结构重写全部标题、段落、标签与参数说明；版式布局、配色体系、字体层级与动效规范保持不变。
请将全部文案、材质目录与配置集中存放在单一内容文件（例如 `src/content.ts`）中并按区块索引，方便后续无需改动组件代码即可一键替换。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-modular-vinyl-hifi-turntable-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
