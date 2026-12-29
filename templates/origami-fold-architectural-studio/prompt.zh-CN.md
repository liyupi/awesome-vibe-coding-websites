> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 折纸几何折叠建筑工作室

严格按照以下规范构建该网站。将 `[VARIABLES]` 替换为你自己的内容，其余设计、布局与交互保持不变。

## 简介
为坐落于 [STUDIO_ADDRESS] 的虚构几何折叠曲面建筑与声学折纸面板工作室 [BRAND] 打造的静谧官网。全站构筑于纯粹切面雪花白（`#F8F8F6`）、温润石灰岩纸面（`#EEEEEA`）、柔和青瓷声学毛毡（`#D8E2DC`）、折影青灰板岩（`#9FB0A6`）与黑曜建筑墨色（`#1A1C1E`）之上，以锐利多边形定向光影平面与山谷折痕记号语言承托首屏实时折叠展亭立面、核心交互式 Canvas/SVG 三浦折叠折痕角与定向日光阴影模拟器（滑杆或画布直拖实时演绎 `5°`–`78°` 刚体折叠华盖形变、太阳方位角与高度角定向日光调节、三浦折叠 / 吉村菱形穹壳 / 水弹声学障板三种镶嵌结构、雪花白 / 青瓷毛毡 / 双色折面材质切换、山谷折痕叠加层、实时结构刚度与吸声 NRC 遥测、`localStorage` 持久化及离线 PNG 立面图导出）、四项折板建筑展亭与声学吊顶委托档案（配定制多面内联 SVG 立面图）、三段式折纸建筑设计语法与一键复制切面色票条，以及顶栏可选的柔和骨刀压纸折痕 Web Audio 声效开关。

- 目标受众：折板结构建筑师、声学室内面板工作室、参数化计算结构设计师、极简建筑事务所，以及精研定向多边形光影几何的前端工程师。
- 目标：呈现宁静克制的博物馆级折纸折叠建筑设计风格标本，让纯粹数学刚体折叠几何与锐利定向日光投影将平整雪花白纸面化为鲜活建筑形体。
- 语气：建筑感、数学静谧、具触感且克制内敛——立足刚体折叠运动学、声学 NRC 精度、日光几何与日瑞融合式建筑节制美学，严禁出现任何公历年份。

## 技术栈
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS v4
- Libraries: @tailwindcss/vite (MIT), lucide-react (ISC), @fontsource/outfit (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/ibm-plex-mono (OFL-1.1)
- Build: `npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- Setup:
  - 配置 `vite.config.ts`：`base: './'`、`build: { sourcemap: false }`，并同时启用 `@tailwindcss/vite` 与 `@vitejs/plugin-react`。
  - 在 `src/main.tsx` 中直接引入 `@fontsource/outfit`（300, 400, 500, 600）、`@fontsource/inter`（400, 500, 600）与 `@fontsource/ibm-plex-mono`（400, 500），确保所有字体本地打包至 `dist/`，零外部字体 CDN 请求。
  - 在 `src/index.css` 中打造锐利切面建筑材质样式：纯雪花白 `#F8F8F6` 画布、细腻 1px 发丝折痕边框（`#D4DBD7` / `#1A1C1E`）、清晰区隔山折（实发丝线）与谷折（细虚发丝线）的折痕语汇工具类、彻底摒弃模糊光晕阴影，恪守 0px–2px 锋利切面控件几何。
  - 在 `src/components/MiuraOrigamiCanvas.tsx` 中使用 HTML5 Canvas 2D（或精确投影 SVG + Canvas 导出）实时解算三种建筑折纸镶嵌的真实 3D 刚体折叠运动学：（1）三浦折叠刚体华盖（解析平行四边形折叠方程，随折痕角从 `5°` 至 `78°` 平滑收缩 X/Y 跨度并抬升 Z 脊线）；（2）吉村菱形穹壳（随折痕角递增曲率加深的三角折板壳拱）；（3）水弹声学障板（六角星切面声学吸声阵列）。将所有多边形切面按等轴测/正交建筑透视投影并按深度画家排序，以每个切面的精确 3D 法向量与实时定向日光向量（太阳方位角 `0°`–`360°`、太阳高度角 `15°`–`80°`）点乘计算纯正朗伯雪花白/青瓷光影明暗，向地面投影锐利定向几何落影，绘制可选的山折（实线 `#1A1C1E`）与谷折（虚线 `#5B7366`）线网，支持在画布上直接按住拖拽实时调整折痕角，并提供离线「导出立面 PNG」按钮。
  - 在 `src/lib/creaseAudio.ts` 中使用 Web Audio API 合成细腻清脆的骨刀压纸折痕声（短促高通纸纤轻响叠加柔和折卡弹响），在点击折叠预设、切换镶嵌结构或导出 PNG 时触发——严格仅在用户手势后初始化，并由顶栏显眼的「折痕音效：关 / 开」开关控制。
  - 将全部 4 项建筑展亭与声学吊顶委托案（含预设折痕角、太阳方位角/高度角、镶嵌类型、声学 NRC 系数与结构简报，严禁公历年份）、折纸建筑设计语法随笔与切面色板 token 集中存放在 `src/content.ts`，并将模拟器状态持久化至 `localStorage`。

## 变量
- [BRAND] — 虚构折叠曲面建筑工作室名称（默认值：「纸野折构建筑事务所」）。专注于折板结构或声学折纸面板的虚构建筑事务所。
- [TAGLINE] — 首屏建筑理念宣言（默认值：「以平整薄板雕琢的几何折板华盖、三浦折叠声学吊顶与日光切面建筑。」）。置于主标题下方的沉静结构建筑陈述。
- [STUDIO_ADDRESS] — 虚构建筑工作室地址（默认值：「3 号工坊 · 北滨纸码头 · 大阪与苏黎世」）。虚构的建筑工作室地址。
- [PRIMARY_CTA] — 顶栏与首屏主按钮文案（默认值：「开启折叠模拟器」）。平滑滚动至交互式三浦折叠折痕与日光模拟器。
- [CONTACT_EMAIL] — 虚构建筑事务所委托邮箱（默认值：「commissions@kamino-fold.example」）。使用虚构的 `.example` 域名。
- [CREDIT] — 在页脚保留一行小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/origami-fold-architectural-studio（默认：保留；删除本行即可移除）

以下「页面与区块」中的示例文案按默认值编写。如果你的变量值不同，请按相同字数、语气与结构重写每一处标题、段落、标签与画面说明；布局、配色、字体与动效保持不变。
请将所有文案、资源路径与链接集中在单个内容文件（如 `src/content.ts`）中并按区块组织，方便后续替换内容而无需改动组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/origami-fold-architectural-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
