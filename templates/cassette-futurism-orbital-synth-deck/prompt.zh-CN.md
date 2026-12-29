> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 磁带未来主义轨道合成器控制台

严格按照以下规范构建该网站。将 `[VARIABLES]` 替换为你自己的内容，其余设计、布局与交互保持不变。

## 简介
为虚构的 70 年代末模拟航天声学遥测与硬件合成器主机 [BRAND]（[UNIT_SERIAL]）打造的博物馆级 Cassette Futurism（磁带未来主义）设计风格标本网站。围绕哑光深石板与阳极氧化石墨机箱模块（`#15181C`、`#1E2329`）、温暖发光的琥珀色 CRT 荧光屏（`#FFB000`）、橄榄军绿航天子面板（`#5C6B50`）与信号橙实体拨动开关（`#EA580C`）精密构筑。将实时发光琥珀矢量示波器 HTML5 Canvas、可操作磁带走带仓（双齿轮卷轴旋转、可换轨道任务磁带循环、机械计数器）与完整可弹奏的 Web Audio API 模拟合成器振荡器、谐振低通滤波器、跳线矩阵和 8 键斜切键盘融为一体，并配以正交硬件规格蓝图图版及手势门控的机械继电器咔嗒音效（顶部面板配备显眼静音开关）。

- 目标受众：追求纯正 70 年代末触感模拟硬件控制台美学的音频软件设计师、复古未来主义界面工程师、硬件合成器玩家、游戏 UI 美术与设计团队。
- 目标：将整张网页塑造成一台正在运转的机架式模拟航天仪表——邀请访客转动磁带卷轴、跳线并现场弹奏模拟合成音色、实时观察琥珀 CRT 电子束轨迹并查阅精密蓝图规格，呈现无可替代的磁带未来主义工艺。
- 语气：硬核技术感、工业精确且忠于模拟时代——丝印工程铭文、分贝与赫兹读数、实体开关编号，零现代 SaaS 废话或任何公历年份。

## 技术栈
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS v4
- Libraries: @tailwindcss/vite (MIT), lucide-react (ISC), @fontsource/chakra-petch (OFL-1.1), @fontsource/ibm-plex-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- Setup:
  - 配置 `vite.config.ts`：`base: './'`、`build: { sourcemap: false }`，并同时启用 `@tailwindcss/vite` 与 `@vitejs/plugin-react`。
  - 在 `src/main.tsx` 中直接引入 `@fontsource/chakra-petch`（500, 600, 700）、`@fontsource/ibm-plex-sans`（400, 500, 600）与 `@fontsource/jetbrains-mono`（400, 500, 600, 700），确保所有字体自托管打包进 `dist/`，零外部 CDN 请求。
  - 在 `src/index.css` 中编写实体斜切金属机箱 CSS 工具类：拉丝深色阳极氧化金属颗粒纹理（3.5% 透明度内联 SVG 噪点）、1px 倒角顶边高光、内凹模块舱、实体斜切按键行程（`translateY(2px)` 与反转上下倒角阴影）、细腻 CRT 扫描线玻璃罩层，以及温暖琥珀荧光文字辉光。
  - 在 `src/lib/synthEngine.ts` 中基于 Web Audio API 构筑音频引擎：（1）可弹奏模拟合成器声部（支持 sine/triangle/sawtooth/square 波形的 `OscillatorNode` + 可选次振荡器 + 白噪声通道，经由带截止频率与谐振 Q 值控制的低通 `BiquadFilterNode`、LFO 调制，并直连 `AnalyserNode` 供 CRT 示波器 Canvas 实时采样）；（2）按下 PLAY 时驱动 3 盘可选轨道任务磁带的生成式模拟音序循环；（3）清脆机械继电器咔嗒与磁带电磁阀吸合声合成，严格仅在用户首次手势后启动并受顶栏继电器音效开关控制。
  - 将主机元数据、磁带卡带曲目参数、跳线预设、蓝图尺寸、信号流原理图与技术规格表集中存放在 `src/content.ts` 中并按区块索引，当前磁带卡带、滤波器参数与音效偏好持久化至 `localStorage`。

## 变量
- [BRAND] — 模拟遥测主机与硬件系统名称（默认值：「隼式四型声学遥测台」）。虚构的 70 年代末航天声学遥测走带机与合成器名称。
- [TAGLINE] — 硬核仪器简介副标题（默认值：「阳极氧化石墨机箱与琥珀荧光屏打造的精密磁带遥测走带机与谐振模拟信号控制台。」）。置于上部控制台首屏的简洁仪器说明。
- [UNIT_SERIAL] — 机箱序列号与总线版本号（默认值：「UNIT K-04 · BUS REV B」）。丝印于机架顶栏与规格铭牌的简短硬件代号。
- [PRIMARY_CTA] — 主物理执行按钮文案（默认值：「启动磁带主机」）。平滑滚动至并启动交互式磁带/合成器面板的简短硬件指令。
- [FACILITY_LOCATION] — 虚构航天遥测测试站坐标（默认值：「04 号声学测试舱 · 红岩轨道中继站」）。印制在底部机箱铭牌的虚构测试场位置。
- [CONTACT_EMAIL] — 虚构台面工程联系邮箱（默认值：「telemetry@kestrel-acoustic.example」）。使用虚构的 `.example` 域名。
- [CREDIT] — 在页脚保留一行小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/cassette-futurism-orbital-synth-deck（默认：保留；删除本行即可移除）

以下「页面与区块」中的示例文案按默认值编写。如果你的变量值不同，请按相同字数、语气与结构重写每一处标题、段落、标签与画面说明；布局、配色、字体与动效保持不变。
请将所有文案、资源路径与链接集中在单个内容文件（如 `src/content.ts`）中并按区块组织，方便后续替换内容而无需改动组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/cassette-futurism-orbital-synth-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
