> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 电动水翼冲浪板发布与定制

严格按照下方规范构建本网站。将其中的 [VARIABLES] 替换为你自己的内容值，其余布局、色彩、字体与交互细节保持不变。

## 简介
为 [BRAND] 打造旗舰级 Three.js 3D 交互式电动水翼冲浪板新品发布与定制配置官网，核心聚焦旗舰型号 [CRAFT_MODEL]。在风格化动态焦散水波平面之上，交互式 3D 碳纤维电动水翼板支持买家实时切换板体容积（95L Explorer、75L All-Water、58L Pro Carve）、碳纤维编织涂装（原色 3K 碳纤斜纹、海盐雪花石膏、信号氧化橙）、水翼翼展规格（Cruiser 1600、Carving 1200、Speed 880）、锂电池包续航档位以及「静态浮水 / 水翼飞航」悬浮高度——同步驱动磨砂玻璃速度与续航遥测仪表盘、联动流体动力学剖面浏览器、可操作无线手控油门模拟器与右侧滑出式定制排产预订抽屉。

- 目标受众：高性能水上运动玩家、近海游艇船主、艇载接驳玩具买家，以及关注精密复合材料硬件的电动水翼艇定制客群。
- 核心目标：以实时交互式 3D 展现航空级复合材料工艺，透明量化水翼升阻与续航指标，并将高意向访客转化为定制排产预订。
- 语气风格：精密海洋工程感、清澈日光通透度、富有触感的工业笃定感，以及扎实的水动力学实测数字，拒绝浮夸修辞。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API 请求。
- 环境配置：
  - 在 vite.config.ts 中设置 base: './' 与 build: { sourcemap: false }，确保静态文件在相对子路径下顺畅加载且不输出 Source Map。
  - 在 src/main.tsx 中直接引入自托管字体 @fontsource/space-grotesk (500, 600, 700)、@fontsource/inter (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500, 600)。
  - 在 tailwind.config.js 中配置 fontFamily 字体令牌：display ('Space Grotesk')、sans ('Inter') 与 mono ('JetBrains Mono')，并定义磨砂日光雪花白、碳石墨黑、远洋焦散青与信号航空橙色彩令牌。
  - 将全部品牌文案、板体容积参数、碳纤维涂装、翼展水动力学数据、电池续航算法、海试实测日志与 FAQ 集中保存在 src/content.ts 中。
  - 在 src/components/HydrofoilScene3D.tsx 中使用 Three.js 纯代码构建全部 3D 水翼板几何体（曲面甲板、EVA 防滑垫、立柱桅杆、后掠碳纤前水翼、机身、尾稳定翼、涵道喷水推进器）、动态焦散水波平面以及程序化 3K 碳纤维编织 CanvasTexture PBR 贴图，配备 ResizeObserver、pixelRatio <= 2 上限、指针拖拽轨道旋转及组件卸载时的完整 GPU 资源释放。
  - 在 body 上强制启用 overflow-x: clip，并让每一处极简网格、遥测 HUD、SVG 图表与抽屉都能响应式适配，确保 1440px 桌面端与 390px 移动端均实现零横向溢出。

## 变量
- [BRAND] — 海洋科技品牌名称（默认值：「驭翼海工」）。展示在顶栏、遥测徽章、预订抽屉与页脚的虚构电动水翼艇制造商。
- [CRAFT_MODEL] — 旗舰水翼板型号代号（默认值：「VF-01 远洋版」）。展示在首屏 HUD 与技术规格单中的简短虚构产品型号。
- [HERO_HEADLINE] — 首屏新品发布主标题（默认值：「掠过辽阔水面的静谧碳纤飞行。」）。搭配 3D 水翼舞台的精炼工业风主标题。
- [HARBOR_CITY] — 复合船厂所在港城（默认值：「罗德岛 · 纽波特」）。展示在海试注记与页脚的虚构海洋制造港湾。
- [PRIMARY_CTA] — 主预订按钮文案（默认值：「预订定制排产」）。点击后展开分项定制结账预订抽屉的主行动按钮。
- [CREDIT] — 在页脚保留一行克制的「Template by VibeFather」链接，指向 https://vibefather.ai/t/3d-electric-hydrofoil-surfboard-launch（默认保留；删除本行即可移除）

下方「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按相同字数篇幅、克制语气与结构重写每一处标题、段落、标签与画面说明；布局、配色、字体与动效规范保持不变。
请将全部文案、图片路径与链接集中保存在单一内容文件中（例如 `src/content.ts`），按区块键名组织，便于后续无需改动组件即可快速替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-electric-hydrofoil-surfboard-launch?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
