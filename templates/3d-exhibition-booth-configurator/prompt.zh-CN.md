> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 3D 展位配置器

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一个参数化 Three.js 3D 展位与贸易展台设计器，面向 [BRAND]，为 [EXHIBITOR_NAME]（'[WALL_TAGLINE]'）在 [CITY] 展示模块化展位。场景设定在建筑风格的日光展厅内，点缀国际钴蓝、信号珊瑚色与温暖天然橡木百叶，用户可切换展位占地（3x3m Inline、6x3m Linear、6x6m Island、4x4m Corner），切换 7 个模块化 3D 展位组件（背光品牌墙、接待演示柜台、悬挂式顶部桁架、双 4K 演示亭、休息座椅舱、发光产品展台、建筑木百叶墙），直接在发光的 3D 张拉织物墙上实时编辑参展商主标题与标语，更换地面饰面与品牌强调色，切换展厅环境光 vs 戏剧性聚光灯照明 + 计量尺寸与访客视线，查看实时逐项搭建/租赁预算 + 电力 kW 负载，并离线导出 2400x1350 的 3D + 2D 俯视平面图与 BOM PNG。

- 受众：活动营销人员、筹划贸易展的 B2B SaaS 与硬件初创公司、展览搭建工作室，以及空间建筑师。
- 目标：交付一个即刻清晰易读、工艺精湛的 3D 展览规划工作室，具备真实的空间数学、即时预算/kW 透明度，以及真正可用的离线规格表导出。
- 基调：建筑般的精确、瑞士展览式的清晰、温暖可触的材料、高管级质感。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：three（MIT）、@types/three（MIT）、lucide-react（ISC）、@fontsource/space-grotesk（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }，以便相对资源 URL 在任何子路径下都能正常工作。
  - 在 src/main.tsx 中导入 @fontsource/space-grotesk（500、600、700）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 初始化 WebGLRenderer，使用 antialias: true、preserveDrawingBuffer: true、PCFSoftShadowMap、ACESFilmicToneMapping，并在 WebGL 失败时提供清晰的 Canvas2D 平面图回退——控制台零错误。
  - 通过实时动态 CanvasTexture 渲染背光张力织物品牌墙图形和悬挂桁架标识，该纹理根据 [EXHIBITOR_NAME]、[WALL_TAGLINE] 和所选品牌强调色实时更新。
  - 在 src/content.ts 中集中管理品牌变量、占地预设（3x3m、6x3m、6x6m、4x4m）、模块化组件定价与 kW 电气额定值、地面材料预设和相机角度。
  - 实现离线 2400x1350 PNG 规格表导出，组合捕获的 3D 展位透视图、带米制网格和通道净空箭头的清晰矢量绘制 2D 俯视平面布局、电气 kW 汇总以及逐项 BOM 表。

## 变量
- [BRAND] — Booth studio 平台名称（默认："Standform"）。虚构的展览配置器平台名称
- [EXHIBITOR_NAME] — 3D 墙面上的参展商品牌标题（默认："VERIDIAN LABS"）。在 3D 背光墙上实时渲染的粗体品牌标识
- [WALL_TAGLINE] — 展位墙面副标题（默认："Next-Gen Spatial Robotics · Booth 412"）。渲染在 3D 灯箱墙上的简短辅助文案
- [CITY] — 展览搭建城市（默认："Frankfurt"）。导出的平面图规格表上的城市署名
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/3d-exhibition-booth-configurator（默认：是；删除此行即可移除）

Pages & Sections 下的文案是按默认值编写的。如果你的值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/3d-exhibition-booth-configurator?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
