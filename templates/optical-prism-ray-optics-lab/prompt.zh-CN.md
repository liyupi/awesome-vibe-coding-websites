> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 光学棱镜光线实验室

请严格按照以下说明构建本网站。将 [VARIABLES] 替换为你自己的内容；其余部分保持不变。

## 简介
一款交互式暗室几何光学与棱镜色散实验台（[BRAND]，默认玻璃基材「[DEFAULT_GLASS]」，初始场景「[DEFAULT_PRESET]」）。在富有触感的 M6 光学面包板 Canvas 上直接计算真实的多重反弹几何光线-多边形与光线-圆弧求交，并结合随波长变化的柯西（Cauchy）色散折射率。

- 目标受众：物理爱好者、教育工作者、创意技术人、工业设计师以及热爱触感交互式仿真的工科学生。
- 核心目标：提供瞬间引人入胜、科学严谨的光学折射实验台，让访客 1 秒内就忍不住抓起玻璃棱镜在屏幕上扫出绚丽彩虹。
- 整体调性：阳极氧化暗室精密实验室——哑光黑曜石光学面包板、精铣黄铜/铝合金元件旋环、发光加色光谱光束，以及锐利等宽角度遥测读数。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要求：
  - 始终在 `vite.config.ts` 中设置 `base: './'` 和 `build.sourcemap: false`，确保 `dist/index.html` 通过相对路径 `./assets/...` 加载脚本与样式表（绝不使用绝对路径 `/assets/...`）。
  - 在 `src/main.tsx` 中引入 `@fontsource/space-grotesk`（500、600、700）、`@fontsource/inter`（400、500、600）与 `@fontsource/jetbrains-mono`（400、500、600）。
  - 构建简洁确定性的二维几何光线追踪引擎（`src/lib/opticsEngine.ts`），支持光线-线段求交、含柯西色散公式 `n(λ) = A + B/λ²` 的 7–15 波段（`400nm–700nm`）斯涅尔定律折射、全内反射、菲涅耳次级反射光线、等边/直角棱镜、平面反射镜、50/50 分束镜与凸透镜（通过平滑多面折射圆弧或精确圆弧求交实现）。
  - 在锐利的高清（`devicePixelRatio`）HTML5 Canvas 上渲染光学实验台，配备细腻的 M6 螺纹孔面包板网格、发光 `globalCompositeOperation = 'lighter'` 光谱辉光、可拖拽移动的元件本体手柄、可拖拽旋转的外圈手柄、实时法线向量与角度弧标（`θi`、`θr`），以及一键保存 PNG 截图功能。

## 变量
- [BRAND] — 光学实验室工作台名称（默认：「光谱实验台」）。虚构物理光学实验场名称
- [DEFAULT_GLASS] — 默认玻璃色散材料（默认：「SF11 重火石玻璃」）。初始棱镜基材
- [DEFAULT_PRESET] — 默认光学实验预设（默认：「牛顿彩虹色散」）。首帧加载的实验场景
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」链接至 https://vibefather.ai/t/optical-prism-ray-optics-lab（默认：是；删除此行即可移除）

「页面与区块」中的文案均针对默认值编写。如果你替换了变量值，请同步改写每一处标题、段落、标签与配图说明——保持相近长度、语气与结构。布局、配色、字体与动效保持原样。
请将所有文案、图片路径和链接集中存放在单一内容文件中（例如 `src/content.ts`），按区块键名组织，方便日后直接替换内容而无需改动组件。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/optical-prism-ray-optics-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
