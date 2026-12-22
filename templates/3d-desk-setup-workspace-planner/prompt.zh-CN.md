> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 桌面配置工作区规划器

请严格按照以下说明构建本网站。将 `[VARIABLES]` 替换为你自己的内容，其余部分保持不变。

## 简介
一款富有触感工业设计风格的 3D 升降桌与人体工学工作区配置器，面向 [BRAND]（“ [TAGLINE] ”，默认配置方案为“ [SETUP_NAME] ”，价格以 [CURRENCY] 计价）。场景置身于温暖的建筑感工作室房间内（阳极氧化炭黑、暖胡桃木、拉丝铝材、钨丝琥珀微光），访客可环绕观察细节丰富的程序化 Three.js 工作站，流畅演示双电机钢架在坐姿（73 cm）与站姿（112 cm）之间的升降动画，并支持默认静音的可选 Web Audio 伺服电机低鸣与挡位咔嗒声；输入用户身高（150–205 cm）即可实时验证人体工学角度（手肘 90°、视线与屏幕上沿对齐、视距、膝部净空）；自由切换桌面木纹/亚麻油毡饰面与宽深尺寸，配置多屏显示器方案（单台 38" 超宽带鱼屏、双 27" 横屏、32" 主屏 + 27" 竖屏代码组合），开关模块化配件（胡桃木桌面增高架、近场监听音箱、客制化 75% 机械键盘 + 毛毡桌垫、屏幕挂灯、墙面洞洞板、桌下理线槽、人体工学网布椅），切换日光 / 黄金黄昏 / 深夜工作室灯光与氛围 LED 色温，实时查看物料清单（BOM）总价，并支持导出工作室 3D PNG 渲染图或可打印的硬件规格单。

- 目标受众：软件工程师、UI/UX 设计师、音视频创作者、人体工学办公家具品牌以及远程协作团队。
- 核心目标：将令人惊叹的 3D 工业硬件写实感与真正实用的人体工学姿态计算、分项 BOM 规划相结合，让用户立刻想要亲手定制并保存理想桌面。
- 整体调性：富有触感的北欧工业设计、严谨专业的人体工学工程感、静谧温暖的工作室氛围。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 `vite.config.ts` 中设置 `base: './'` 和 `build: { sourcemap: false }`。
  - 在 `src/main.tsx` 中本地打包引入 `@fontsource/space-grotesk`（500、600、700）、`@fontsource/inter`（400、500、600）与 `@fontsource/jetbrains-mono`（400、500）。
  - 构建程序化 Three.js 工作站引擎（`src/engine/deskScene.ts`），包含真实倒角桌面几何体、程序化 Canvas 木纹/亚麻油毡 PBR 材质贴图（北美胡桃木、烟熏橡木、哑光炭黑亚麻油毡、桦木多层板）、可流畅执行垂直升降动画的伸缩式双电机钢制桌腿、逼真的显示器边框及代码绘制的高清 Canvas 屏幕贴图（呈现清晰的 IDE 代码界面与设计画布 UI）、多关节显示器支架臂、胡桃木桌面增高架、编织音盆书架式近场监听音箱、带立体键帽的 75% 机械键盘与羊毛毡桌垫、顶部非对称屏幕挂灯、墙面洞洞板、桌下理线脊椎、建筑感背景墙与地板以及柔和投影。
  - 实现实时人体工学姿态算法（`src/engine/ergonomics.ts`），计算理想坐姿桌高、理想站姿桌高、显示器上沿与视线对齐度、最佳视距（cm）、手肘弯曲评分，并提供可交互的人体工学侧视立面 SVG 叠层或相机预设视角。
  - 集成细腻可选的 Web Audio API 触控咔嗒声与轻柔电动升降伺服微鸣（严格保持默认静音，仅在用户点击顶栏声音开关后启用）。
  - 提供 4 套一键精选预设方案（资深工程师双屏堆叠、创意总监胡桃木桌面、极简 38" 超宽带鱼屏、音频制作人工作站），完整支持 localStorage 持久化、离线 3D 工作室 PNG 导出、JSON 配置导出，以及整洁的 `@media print` 桌面配置与人体工学规格 PDF 打印样式。
  - 将 [BRAND]、[SETUP_NAME]、[TAGLINE]、[CURRENCY]、材质饰面、外设规格与预设方案集中存放于 `src/content.ts`。遵循 `prefers-reduced-motion`，并确保在 1440x900 与 390x844 分辨率下零控制台报错、无水平溢出。

## 变量
- [BRAND] — 工作区配置器品牌名（默认：“时构桌艺”）。虚构的人体工学硬件工作室名称
- [SETUP_NAME] — 默认桌面配置标题（默认：“资深工程师胡桃木桌面”）。初始激活的配置预设名称
- [TAGLINE] — 工作室简短标语（默认：“为你的姿态精密调校的工作站。”）。凝练的工业设计主张
- [CURRENCY] — 物料清单货币代码（默认：“CNY”）。实时桌面 BOM 计价所使用的货币代码
- [CREDIT] — 在页脚保留一处小巧的“Template by VibeFather”链接指向 https://vibefather.ai/t/3d-desk-setup-workspace-planner（默认：保留；删除本行即可移除）

下方「页面与区块」中的文案均基于默认值编写。如果你的变量值不同，请按相同的字数篇幅、语调与结构改写所有标题、段落、标签与画面文案。布局、配色、字体与动效保持不变。
请将所有文案、图片路径与链接集中保存在单个内容文件（例如 `src/content.ts`）中并按区块索引，以便后续替换内容时无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-desk-setup-workspace-planner?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
