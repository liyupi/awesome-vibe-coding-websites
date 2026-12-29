> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 热成像红外光学实验室

严格按照以下规范构建该网站。将 `[VARIABLES]` 替换为你自己的内容，其余设计、布局与交互保持不变。

## 简介
为位于 [LAB_LOCATION] 的虚构前沿红外热成像光学与材料实验室 [BRAND] 打造的科学仪器级暗色展示官网。全站以深紫外曜石黑（`#07061A`）为基底，构建正宗的伪彩热成像光谱梯度（`#2E1065` → `#C026D3` → `#F97316` → `#FEF08A`），搭配深空实验面板（`#110E2E`）与锐利光谱冰白文字（`#F4F3FF`）；核心呈现一块带校准开尔文温度刻度侧边栏的实时交互式 HTML5 Canvas 热力扩散成像舱——指针滑动与点击会在建筑剪影上辐射出平滑扩散的热羽流，支持在 Ironbow、Inferno 与 Arctic 三套热像调色板间实时切换（`localStorage` 持久化），同时内置实时材料发射率与普朗克黑体辐射校准台、四款红外光学模组结构蓝图、热成像设计语法图鉴，以及克制精准、需用户手势触发的光学声呐提示音 Web Audio 开关。

- 目标受众：红外成像实验室、光子学工程师、材料科学团队、硬科技创业公司以及探索正宗科学热视觉暗色界面的前端开发者。
- 目标：100% 纯代码零外部素材，交付无可挑剔的科学热成像视觉语言——实时二维热扩散模拟、校准开尔文仪器刻度、真实伪彩色阶与锐利暗色遥测界面。
- 语气：科学严谨、仪器级精密、通透发光且克制克重——扎根于开尔文温标校准、LWIR 长波微米波段、材料发射率系数与热光学工程，严禁出现任何公历年份或日期。

## 技术栈
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS v4
- Libraries: @tailwindcss/vite (MIT), lucide-react (ISC), @fontsource/chakra-petch (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- Setup:
  - 配置 `vite.config.ts`：`base: './'`、`build: { sourcemap: false }`，并同时启用 `@tailwindcss/vite` 与 `@vitejs/plugin-react`。
  - 在 `src/main.tsx` 中直接引入 `@fontsource/chakra-petch`（500, 600, 700）、`@fontsource/inter`（400, 500, 600, 700）与 `@fontsource/jetbrains-mono`（400, 500, 600），确保所有字体本地打包至 `dist/`，零外部字体 CDN 请求。
  - 在 `src/index.css` 中定义深紫外曜石黑底色（`#07061A`）、校准光学准星细线、精致热谱渐变边框点缀以及随当前热像调色板（Ironbow、Inferno、Arctic）联动的伪彩色阶 CSS 变量。
  - 在 `src/components/ThermalCanvasChamber.tsx` 中基于高速二维标量热扩散网格与 HTML5 Canvas `ImageData` 实现流畅热力模拟：组件挂载首帧即预热发光的建筑热轮廓（建筑穹顶、光伏微网或陶瓷窑炉核心）以呈现震撼第一屏；指针移动平滑注入扩散热羽流，点击触发高能热脉冲，动态十字准星实时回报校准开尔文与摄氏度点温，右侧校准开尔文温标栏实时映射当前伪彩查找表（Ironbow、Inferno、Arctic）；在 `prefers-reduced-motion` 下渲染一幅清晰校准的静态热成像图并支持点击采样点温。
  - 在 `src/lib/sonarAudio.ts` 中使用 Web Audio API 合成细腻精准的光学声呐探测音与柔和校准锁定提示音（1320 Hz 与 880 Hz 短促正弦/三角波脉冲配利落指数衰减），严格仅在用户手势后初始化，并由顶栏显眼的声呐音频开/关按钮控制。
  - 将实验室元数据、3 套科学伪彩查找表（Ironbow、Inferno、Arctic）、3 组建筑热靶标剪影、6 种材料发射率档案、4 款红外光学模组蓝图与热成像设计语法集中存放在 `src/content.ts`，并将当前调色板与材料校准参数持久化至 `localStorage`。

## 变量
- [BRAND] — 虚构红外光学与热成像实验室名称（默认值：「焰镜光谱光学实验室」）。虚构的光子学或热成像研发机构名称。
- [TAGLINE] — 首屏科学热成像宣言句（默认值：「精准校准长波红外成像、亚 20mK 微测辐射热光学系统与实时热羽流遥测。」）。置于展示主标题下方的简练工程导语。
- [LAB_LOCATION] — 虚构光子学实验室园区地点（默认值：「B 号光学馆 · 埃因霍温」）。虚构的实验楼宇与城市。
- [PRIMARY_CTA] — 顶栏与首屏主按钮文案（默认值：「启动校准工作台」）。平滑滚动至材料发射率与光谱校准台。
- [CONTACT_EMAIL] — 虚构实验室垂询邮箱（默认值：「lab@pyrolens-optics.example」）。使用虚构的 `.example` 域名。
- [CREDIT] — 在页脚保留一行小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/thermal-infrared-optics-lab（默认：保留；删除本行即可移除）

以下「页面与区块」中的示例文案按默认值编写。如果你的变量值不同，请按相同字数、语气与结构重写每一处标题、段落、标签与画面说明；布局、配色、字体与动效保持不变。
请将所有文案、资源路径与链接集中在单个内容文件（如 `src/content.ts`）中并按区块组织，方便后续替换内容而无需改动组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/thermal-infrared-optics-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
