> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 工业机械精密数控规格门户

严格按照以下规范构建该网站。将 `[VARIABLES]` 替换为你自己的内容，其余设计、布局与交互保持不变。

## 简介
为位于 [PLANT_ADDRESS] 的虚构德式重型精密数控加工与工业硬件制造商 [BRAND] 打造的工程规格展示门户。整站以拉丝枪灰钢（`#171A1F`）、铸铁板岩机架面板（`#20252D`）、阳极氧化铣削边框（`#424B5A`）与高辨识工业安全黄（`#F5B700`）为核心材质，配备冲压钢板倒角边框、精细 SVG 六角螺栓角标、利落斜纹警示色带、等宽公制公差标注（`±0.002 mm`）、首屏实时五轴摇篮转台毛坯预览、核心交互式五轴主轴转速 / 进给速度 / 合金切削模拟器与实时 HTML5 Canvas 刀路预览（5 种工业合金、实时主轴转速、进给率、轴向切深、3 种刀路模式、主轴中心出水开关、实时每齿进给量 / 材料去除率 / 热负荷遥测、滚动 G 代码监视器、`localStorage` 持久化及离线 PNG 工程图纸导出）、4 模块机床架构与 ISO 公制公差矩阵（配内联 SVG 剖面图）、三段式工业机械设计语法与一键复制硬件色票条，以及顶栏内置的 Web Audio 机械继电器声效开关。

- 目标受众：精密数控加工中心制造商、工业机器人与精密刀具工程师、制造业研发采购方、工业 UI 设计师，以及构建硬核硬件控制界面的前端开发者。
- 目标：交付博物馆级工业机械设计风格标本，仅用 100% 纯代码即在浏览器中呈现不容置疑的重钢工艺、等宽公制精度与机械阻尼触感。
- 语气：硬朗、严谨、机械感十足且以工程为先——立足德国 DIN 机床铭牌的清晰度、可核验公制公差与车间务实质感，严禁出现任何公历年份或营销空话。

## 技术栈
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS v4
- Libraries: @tailwindcss/vite (MIT), lucide-react (ISC), @fontsource/barlow-condensed (OFL-1.1), @fontsource/ibm-plex-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- Setup:
  - 配置 `vite.config.ts`：`base: './'`、`build: { sourcemap: false }`，并同时启用 `@tailwindcss/vite` 与 `@vitejs/plugin-react`。
  - 在 `src/main.tsx` 中直接引入 `@fontsource/barlow-condensed`（600, 700, 800）、`@fontsource/ibm-plex-sans`（400, 500, 600, 700）与 `@fontsource/jetbrains-mono`（400, 500, 600, 700），确保全部字体本地打包至 `dist/`，零外部字体 CDN 请求。
  - 在 `src/index.css` 中打造纯正工业机箱表面工具类：在 `#171A1F` 上叠加细腻定向拉丝枪灰金属光泽、冲压钢板斜角边框（1px 顶/左高光 `#424B5A` + 1px 底/右内凹暗缝 `#0B0D10` + 锐利内阴影）、克制的 45 度重复安全警示斜纹带（`#F5B700` 与 `#171A1F`，作为 6px–10px 窄警示饰条精准使用）、全部公制读数强制 `tabular-nums`，以及定制安全黄机加工风格滑杆。
  - 在 `src/components/ToolpathCanvas.tsx` 中使用 HTML5 Canvas 2D 渲染实时 60fps 五轴 CNC 切削刀路仿真：带游标边刻度的毫米坐标网格、按所选合金金属光泽动态着色的倒角毛坯截面、高亮安全黄（`#F5B700`）螺旋/叶轮/摆线切削轨迹、带实时 X/Y/Z/A/C 轴角指示的旋转硬质合金立铣刀头、运行时的定向切屑/冷却雾粒子，以及将刀路画布与遥测铭牌无污染合成的离线「导出规格图纸 PNG」功能。
  - 在 `src/lib/relayAudio.ts` 中使用 Web Audio API 合成清脆具象的工业机械继电器吸合声（短促带通滤波电磁阀瞬态叠加阻尼钢触点咔嗒声）与微妙旋钮棘轮刻度音，在切换合金、循环刀路或切换机床模式时触发——严格在用户手势后初始化，并由顶栏显眼的「继电器音效：关 / 开」开关控制。
  - 将全部数控机床技术参数、5 种合金切削力学曲线（单位切削力 Kc、安全线速度上限、导热系数）、3 套刀路预设、4 幅机械子系统 SVG 剖面图、ISO 公差表行与文案集中存放在 `src/content.ts`，并将模拟器参数持久化至 `localStorage`。

## 变量
- [BRAND] — 虚构精密数控机床制造商名称（默认值：「钢工精密数控」）。虚构的德式工业风格精密机械制造商名称。
- [TAGLINE] — 首屏工程使命宣言（默认值：「五轴矿物铸件加工中心，专为航空钛合金与淬硬模具钢稳定保持 ±0.002 mm 空间定位精度。」）。置于展示主标题下方、以公差参数立足的务实工程陈述。
- [PLANT_ADDRESS] — 虚构厂房车间与街道地址（默认值：「4 号装配车间 · 工业大道 18 号 · 斯图加特北区」）。虚构的工业厂区或制造基地地址。
- [PRIMARY_CTA] — 顶栏与首屏主按钮文案（默认值：「启动五轴切削模拟」）。平滑滚动至实时五轴主轴转速与 Canvas 刀路模拟器。
- [CONTACT_EMAIL] — 虚构工业工程技术部邮箱（默认值：「specs@stahlwerk-cnc.example」）。使用虚构的 `.example` 域名。
- [CREDIT] — 在页脚保留一行小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/industrial-machinery-spec-portal（默认：保留；删除本行即可移除）

以下「页面与区块」中的示例文案按默认值编写。如果你的变量值不同，请按相同字数、语气与结构重写每一处标题、段落、标签与画面说明；布局、配色、字体与动效保持不变。
请将所有文案、资源路径与链接集中在单个内容文件（如 `src/content.ts`）中并按区块组织，方便后续替换内容而无需改动组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/industrial-machinery-spec-portal?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
