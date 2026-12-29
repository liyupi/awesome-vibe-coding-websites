> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 模块化露营木屋配置器

严格按照下方规范构建本网站。将其中的 [VARIABLES] 替换为你自己的内容值，其余布局、色彩、字体与交互细节保持不变。

## 简介
为 [BRAND] 构建一款高转化率的 3D 建筑级模块化微木屋与离网后院工作室配置器官网。核心视觉锚点是一座坐落在风格化高山林间空地基座上的交互式 Three.js 3D 木屋，买家可实时切换占地尺寸（Studio 24、Loft 38、Sauna Wing 52）、外立面覆层（炭化雪松木、拉丝阳极铝、北欧天然落叶松）、全景三层玻璃幕墙、屋顶光伏阵列、室内木饰面以及日光 / 黄昏暖光室内照明模式，并实时联动更新 CAD 建筑面积遥测数据、同步 2D 建筑平面蓝图、分项报价计算器与右侧滑出式排产预订抽屉。

- 目标受众：注重建筑审美的房主、远程创业者、野奢营地与文旅土地持有者，以及寻找拎包入住式建筑级后院工作室与高山微木屋的离网居所买家。
- 核心目标：让潜在买家通过实时 3D 自由探索建筑比例、材质工艺与离网配置方案，借助联动平面蓝图核验空间尺寸，并直接锁定生产排期名额。
- 语气风格：建筑感、沉静、富有触感且以工程指标为导向：将北欧工作室的克制美学与严谨的结构参数、透明分项定价融为一体。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API 请求。
- 环境配置：
  - 在 vite.config.ts 中设置 base: './' 与 build: { sourcemap: false }，确保所有静态资源在相对子路径下正常解析且不输出 Source Map。
  - 在 src/main.tsx 中直接引入自托管字体 @fontsource/space-grotesk (500, 600, 700)、@fontsource/plus-jakarta-sans (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500, 600)。
  - 在 tailwind.config.js 中配置 fontFamily 字体令牌：display ('Space Grotesk')、sans ('Plus Jakarta Sans')、mono ('JetBrains Mono')，并映射整套建筑配色令牌。
  - 将所有品牌文案、木屋户型模块、外立面加价、平面图功能区坐标、墙体剖面参数、业主实地反馈与 FAQ 统一集中在 src/content.ts 中，替换变量即可联动更新全站。
  - 在 src/components/CabinScene3D.tsx 中使用 Three.js 纯代码程序化生成全部 3D 建筑几何与 PBR 木纹/金属 CanvasTexture，配备 ResizeObserver、pixelRatio <= 2 上限控制、指针拖拽旋转轨道及组件卸载时的完整 GPU 资源释放。
  - 在 body 上启用 overflow-x: clip，并确保所有网格与遥测条均可响应式换行，保证 1440px 桌面端与 390px 移动端均实现零横向溢出。

## 变量
- [BRAND] — 木屋工作室品牌名称（默认值：「北原木构」）。展示在顶栏、页面标题、预订抽屉与页脚的虚构装配式建筑木屋品牌。
- [PRODUCT_LINE] — 模块化木屋系列名称（默认值：「卡利奥系列」）。展示在首屏主标题上方及蓝图标题栏中的简短建筑产品线名。
- [HERO_HEADLINE] — 首屏主标题（默认值：「面向离网原野的精密原木庇护所。」）。位于 3D 配置器上方的精炼建筑主张主标题。
- [STUDIO_LOCATION] — 预制工厂所在城市（默认值：「蒙大拿 · 博兹曼」）。展示在页脚与 CNC 预制工艺流程中的虚构工坊驻地。
- [PRIMARY_CTA] — 主预订按钮文案（默认值：「预订排产名额」）。点击后展开右侧分项报价预订抽屉的主操作按钮文案。
- [CREDIT] — 在页脚保留一行克制的「Template by VibeFather」链接，指向 https://vibefather.ai/t/3d-modular-camper-cabin-configurator（默认保留；删除本行即可移除）

下方「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按相同字数篇幅、克制语气与结构重写每一处标题、段落、标签与画面说明；布局、配色、字体与动效规范保持不变。
请将全部文案、图片路径与链接集中保存在单一内容文件中（例如 `src/content.ts`），按区块键名组织，便于后续无需改动组件即可快速替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-modular-camper-cabin-configurator?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
