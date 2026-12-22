> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 触感模拟 Hi-Fi 收音机控制台

请严格按照以下说明构建本网站。将 `[VARIABLES]` 替换为你自己的内容，其余部分保持不变。

## 简介
一款极致触感、致敬中世纪德式工业设计美学的桌面模拟收音机与 Web Audio 环境音乐控制台，面向 [BRAND]（[MODEL_CODE] · [EDITION_LINE]）。通体采用暖陶瓷米白、哑光拉丝铝、信号工业橙、森林绿与岩墨刻度盘精工打造；实体台式接收机沉稳安放于静谧工作室桌面中央，集成精密圆形穿孔扬声器网罩、温润琥珀背光玻璃 FM 频率刻度窗（88.0–108.0 MHz）、双路弹跳模拟 VU 电平表、实时磷光琥珀 Canvas 示波器、带阻尼配重的可拖拽旋转 FM 调谐飞轮、可拖拽机加工低音/中音/高音/音量旋钮，以及带弹簧挡位手感的机械按键（电源、黑胶爆豆声、磁带暖度、立体声拓宽、睡眠定时）。按下电源键瞬间点亮暖琥珀背光，并通过纯代码 Web Audio API 实时合成 5 个风格迥异的环境电台，在拨动调谐刻度时呈现逼真的台间调频沙沙白噪。

- 目标受众：设计师、创意开发者、音频发烧友、专注应用构建者，以及钟爱触感工业界面工艺的产品团队。
- 核心目标：在浏览器中锻造一件令人过目难忘、美术馆级收藏质感的实体硬件器物，首帧即呈现工业设计经典轮廓，且每一次旋拧、按压与聆听都鲜活真实。
- 整体调性：功能主义工业之美——诚实的几何秩序、精密的触感阻尼、温润模拟怀旧气质、零霓虹电竞浮夸套路。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 `vite.config.ts` 中设置 `base: './'` 与 `build: { sourcemap: false }`，确保相对路径资源在任意环境下正确解析。
  - 在 `src/main.tsx` 中直接引入 `@fontsource/space-grotesk`（500、600、700）、`@fontsource/inter`（400、500、600）与 `@fontsource/jetbrains-mono`（400、500）。
  - 在 `src/radioEngine.ts` 中构建纯净无杂音的纯 Web Audio API 声音合成引擎（严格仅在用户点击实体电源按键或电台预设键后初始化），沿 88.0–108.0 MHz 频段排布 5 个特色程序化声景电台：`89.4 MHz「暖调 Lo-Fi 和弦」`（经滤波微失谐的电钢和弦进行）、`93.2 MHz「高山细雨与雪松」`（塑形立体声粉红/布朗雨声与轻风）、`97.8 MHz「午夜磁带长音」`（丰润五度泛音叠层与缓速 LFO 磁带抖晃）、`101.6 MHz「演播室节拍爵士」`（轻柔鼓刷律动与温厚低音贝斯）、`105.8 MHz「短波天文台」`（轻灵单音信标与大气微光），电台之间平滑混入带通滤波 FM 调谐沙沙静电声；内置真实 `BiquadFilter` 三段均衡器（低音/中音/高音）、可选黑胶爆豆声与磁带饱和度开关、机械开关按压咔嗒声，以及驱动双模拟 VU 指针与实时示波器的 `AnalyserNode`。
  - 在 `src/content.ts` 中集中维护品牌变量、电台频点、电台节目注记及键盘快捷键（`Space` 电源、`←/→` 微调频率、`1–5` 电台预设、`M` 静音）。
  - 确保台式实体接收机即便在按下电源键之前也尽显精致触感美学（柔和待机暖微光 + 清晰醒目的信号橙色提示「按下电源开启调频」），并在 1440x900 桌面端与 390x844 移动端严丝合缝，零水平溢出与零控制台报错。

## 变量
- [BRAND] — 工业音频工坊品牌名（默认：“声铸工坊”）。虚构的中世纪德式工业音频品牌
- [MODEL_CODE] — 硬件接收机型号编码（默认：“T-64”）。机身铭刻型号印记
- [EDITION_LINE] — 机身丝印副标题（默认：“高保真模拟接收机”）。面板小号铭刻说明字样
- [CREDIT] — 在页脚保留一处小巧的“Template by VibeFather”链接指向 https://vibefather.ai/t/tactile-analog-hi-fi-radio-console（默认：保留；删除本行即可移除）

下方「页面与区块」中的文案均基于默认值编写。如果你的变量值不同，请按相同的字数篇幅、语调与结构改写所有标题、段落、标签与画面文案。布局、配色、字体与动效保持不变。
请将所有文案、图片路径与链接集中保存在单个内容文件（例如 `src/content.ts`）中并按区块索引，以便后续替换内容时无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/tactile-analog-hi-fi-radio-console?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
