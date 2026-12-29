> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 家庭屋顶光伏与储能测算器

请严格按照以下规范构建该网站。将 [VARIABLES] 替换为你的自有内容，其余设计、结构与交互细节全部保持一致。

## 简介
为服务于 [REGION] 住宅业主的清洁能源品牌 [BRAND] 打造高转化商用 3D 家庭屋顶光伏板与家用储能省电测算器。首屏核心是一个沐浴在日光下的交互式 Three.js 3D 现代住宅建筑模型：访客可直接点击屋顶斜面增减哑光黑 [PANEL_MODEL] 光伏阵列，拖动实时日照时辰与季节滑块让方向太阳光沿轨迹运转并投射清晰建筑阴影，在车库外墙按需堆叠模块化 [BATTERY_MODEL] 储能电池包，同时实时观看年电费节省金额、电网电费抵扣率、停电离网续航时长与预估回本周期即时跳动更新。

- 目标受众：评估屋顶光伏与家用备电储能的住宅业主、户用清洁能源安装商，以及推出直面家庭用户的 3D 选配器的能源科技创业团队。
- 核心目标：让业主在预约勘测之前亲手排布屋顶阵列、模拟光照角度、选配储能电池并核算当地电价，将好奇浏览高效转化为高意向定制方案预约。
- 语气风格：建筑级、工业精密、透明克制且沉稳——像一台面向家庭微电网的高精度清洁科技工程仪表，杜绝夸张营销口号。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出纯静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 初始化配置：
  - 在 Vite 中配置 `base: './'` 与 `build.sourcemap: false`，确保静态产物在任意嵌套子路径下均可正常运行且不含任何 source map。
  - 在 `src/main.tsx` 中引入 `@fontsource/space-grotesk`（500、600、700）、`@fontsource/plus-jakarta-sans`（400、500、600、700）与 `@fontsource/jetbrains-mono`（400、500、600），并在 `tailwind.config.js` 中分别映射至 `font-display`、`font-sans` 与 `font-mono`。
  - 将全部品牌文案、区域日照辐照系数、屋顶建筑预设、硬件规格参数、停电负载电器清单、安装流程节点与常见问题统一集中到 `src/content.ts`，以便替换变量即可整体改写全站内容。
  - 将 Three.js 住宅模型、可点击屋顶阵列斜面、动态太阳弧光定向照明与模块化车库储能壁挂单元拆分至 `src/scene/` 下的独立模块中，卸载时完整释放 WebGL 资源，并在 WebGL 初始化失败时自动切换为同步联动的等距交互式 SVG 屋顶图降级方案。
  - 为所有实时 kW、kWh、金额、百分比与回本周期读数启用 `tabular-nums`；在 `html`/`body` 上设置 `overflow-x: clip`，并确保在 1440x900 桌面端与 390x844 移动端均实现零横向溢出。

## 变量
- [BRAND] — 清洁能源公司名称（默认：「曦岭能源」）。虚构的户用光伏与家庭储能品牌名。
- [REGION] — 服务区域或气候带（默认：「华北晴朗高原区」）。体现于当地默认电价梯队与日照文案的地理服务区域。
- [PANEL_MODEL] — 光伏组件型号名（默认：「HR-440 曜石双面」）。虚构的哑光黑单晶光伏板产品型号。
- [BATTERY_MODEL] — 家用储能电池型号名（默认：「储核 VaultCore 14」）。虚构的模块化住宅壁挂储能电池单元名称。
- [CONTACT_EMAIL] — 报价咨询邮箱（默认：「design@helioridge.example」）。展示在页脚与定制方案弹窗中的虚构联系邮箱。
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」并链接至 https://vibefather.ai/t/3d-solar-home-roof-battery-estimator（默认保留；删除本行即可移除）

以下「页面与区块」中的示例文案均按默认值编写。若你的变量值不同，请按相同篇幅、语气与信息结构改写所有标题、段落、标签与配图说明；布局、配色、字体与动效保持原规范不变。
请将全部文案、图片路径与链接集中维护在单一内容文件（例如 `src/content.ts`）中并按区块索引，确保后续替换内容时无需改动组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-solar-home-roof-battery-estimator?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
