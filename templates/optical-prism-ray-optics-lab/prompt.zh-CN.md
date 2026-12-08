> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 光学棱镜射线光学实验室

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一个交互式暗房射线光学与棱镜色散实验场（[BRAND]，默认基材 '[DEFAULT_GLASS]'，初始场景 '[DEFAULT_PRESET]'）。在触感十足的 M6 光学面包板 Canvas 上，直接计算真实的多重反射几何射线-多边形与射线-圆弧交点，并使用 Cauchy 波长相关折射率。

- 受众：物理爱好者、教育工作者、创意技术专家、工业设计师，以及热爱触感交互式模拟的工程专业学生。
- 目标：交付一个瞬间令人着迷、科学上真实可信的光折射工作台，邀请访客在 1 秒内抓起一块玻璃棱镜，在屏幕上扫出彩虹。
- 基调：阳极氧化暗房精密实验室——哑光黑曜石光学面包板、铣削黄铜/铝制元件环、发光的加色光谱射线，以及清晰的等宽角度遥测。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 始终在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，以便 dist/index.html 加载相对路径的 ./assets/... 脚本和样式表（绝不使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/space-grotesk（500、600、700）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500、600）。
  - 构建一个干净、确定性的 2D 几何光线追踪引擎（`src/lib/opticsEngine.ts`），支持光线-线段相交、基于柯西色散 `n(λ) = A + B/λ²` 的斯涅尔定律折射（覆盖 7–15 个光谱波段，`400nm–700nm`）、全内反射、菲涅耳反射次级光线、等边/直角棱镜、平面镜、50/50 分束镜以及凸透镜（通过平滑多面折射弧或精确圆弧相交来近似）。
  - 在清晰的 HiDPI（`devicePixelRatio`）HTML5 Canvas 上渲染光学平台，带有细微的 M6 螺纹孔面包板网格、发光的 `globalCompositeOperation = 'lighter'` 光谱泛光、可交互的拖拽移动主体手柄、拖拽旋转环形手柄、实时法向量与角度弧（`θi`、`θr`），以及即时 Save PNG 截图。

## 变量
- [BRAND] — 光学实验室工作台名称（默认：“SpectraBench”）。虚构的物理与光学游乐场名称
- [DEFAULT_GLASS] — 默认玻璃色散材料（默认：“SF11 Dense Flint”）。初始棱镜基底材料
- [DEFAULT_PRESET] — 默认光学实验预设（默认：“Newton Rainbow Dispersion”）。首次绘制时加载的场景
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/optical-prism-ray-optics-lab（默认：是；删除此行即可移除）

“页面与区块”下的文案是按默认值编写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/optical-prism-ray-optics-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
