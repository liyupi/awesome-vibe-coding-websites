> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 产品材质色板卡片

请严格按照下方规范构建此站点。将 [VARIABLES] 替换为你自己的内容，其余设计、交互与工程细节保持完全一致。

## 简介
面向 [BRAND] 的纯净画廊舞台（Pure Studio Stage）独立 UI 组件，居中置于均匀纯色暖洞石画廊画布（#F3F0E9）之上，全屏零常驻页头、零导航栏、零营销文案、零侧边栏与零页脚。舞台中央呈现一枚高转化奢华工业电商材质色板配置卡片：核心是一座由高 DPI 交互式 2D Canvas 实时渲染的原创雕塑感建筑桌面石碑与声学共鸣球体，具备真实指针跟随 3D 镜面高光、菲涅尔边缘反光、程序化微颗粒肌理与柔和接触阴影。点击 5 枚实体材质工艺胶囊（「拉丝钛金属」「窑烧陶土」「阳极氧化苔绿」「黑曜石陶瓷」「香槟黄铜」）可丝滑插值过渡雕塑表面的反射率、金属光泽、材质颗粒、等宽重量读数（420g–680g）与价格数字，并触发针对不同材质精准调校的手势解锁 Web Audio 金属/陶瓷轻叩声。静音开关、Controls 参数弹层（自动环绕灯光开关、影棚布光预设、重置）与可一键复制的 shadcn/Tailwind + React TypeScript 代码抽屉统一收纳于右下角一枚默认折叠的悬浮胶囊内，其外层 `fixed` 容器必须携带 `data-vf-stage-chrome` 属性。

- 目标受众：使用 React 与 Tailwind CSS 打造触感材质色板配置器的奢华工业品牌、设计工程师与电商产品团队。
- 核心目标：在温暖的 `#F3F0E9` 洞石舞台中央呈现一枚典藏级奢华材质色板卡片，让原创雕塑声学球体即时响应指针布光，并在拉丝钛金属、窑烧陶土、阳极氧化苔绿、黑曜石陶瓷与香槟黄铜间流畅切换出令人信服的物理光泽、等宽规格与材质叩击声。
- 整体调性：暖洞石画廊极简主义、静奢工业美学、物理材质真实感与精密触感。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：react (MIT)、react-dom (MIT)、lucide-react (ISC)、tailwindcss (MIT)、@tailwindcss/vite (MIT)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'`、`plugins: [react(), tailwindcss()]` 与 `build: { sourcemap: false }`。
  - 在 `src/main.tsx` 中引入自托管字体 `@fontsource/cormorant-garamond`（500, 600, 700）、`@fontsource/inter`（400, 500, 600）与 `@fontsource/jetbrains-mono`（400, 500, 600）；零外部 CDN 链接。
  - 组织清晰模块化目录：`src/content.ts`、`src/types/material.ts`、`src/lib/materialAudio.ts`、`src/lib/orbRenderer.ts`、`src/lib/exportTsx.ts`、`src/hooks/useReducedMotion.ts`、`src/components/SculptedOrbCanvas.tsx`、`src/components/SwatchPillBar.tsx`、`src/components/MaterialSwatchCard.tsx`、`src/components/StageCornerChrome.tsx`、`src/components/ControlsPopover.tsx`、`src/components/CodeDrawer.tsx`、`src/App.tsx`、`src/main.tsx`、`src/index.css`。
  - 关键要求：将右下角悬浮控制胶囊外层容器（含静音开关、Controls 弹层触发器与 Code 抽屉触发器）固定定位于 `fixed bottom-4 right-4`（距边 16px），并务必在该外层 `fixed` 包装元素上标注精确 HTML 属性 `data-vf-stage-chrome`，以便缩略图与悬停预览视频自动隐藏角落控制栏，同时在线演示保持 100% 可交互。
  - 外层 100dvh 舞台画布严格保持纯均匀实色 `#F3F0E9`，严禁出现覆盖视口边缘的大面积径向渐变、触边颗粒边框或暗角边界！
  - 在 `src/content.ts` 中为 [BRAND] 的「[PRODUCT_NAME]」精确定义 5 款物理材质工艺（全程严禁任何公历年份或日期；含完整材质物理参数 `baseRGB`、`shadowRGB`、`specRGB`、`rimRGB`、`metalness`、`roughness`、`clearcoat`、`grainType`、`finishCode`、`weightGrams`、`priceUsd`、`surfaceNote`）：(1)「拉丝钛金属」（默认激活——`#C6C9CE` 径向水平微拉丝光泽，metalness 0.88、roughness 0.28、460g、$380，「五级钛径向拉丝缎面」）、(2)「窑烧陶土」（`#B85D43` 无釉矿物细砂颗粒，metalness 0.06、roughness 0.78、590g、$340，「注浆窑烧粗陶哑光」）、(3)「阳极氧化苔绿」（`#4C5D4F` 细腻喷砂哑光阳极氧化铝，metalness 0.62、roughness 0.44、420g、$360，「微珠喷砂三级硬质氧化」）、(4)「黑曜石陶瓷」（`#1D1F24` 深邃钢琴清漆釉面与锐利双镜面高光及清脆菲涅尔边光，metalness 0.18、roughness 0.12、clearcoat 0.96、680g、$440，「玻化黑瓷高光清釉」）以及 (5)「香槟黄铜」（`#C8AE7D` 温润浓郁的金属各向异性流光与柔和金边，metalness 0.94、roughness 0.22、640g、$490，「手工抛光建筑黄铜」）。
  - 在 `src/lib/orbRenderer.ts` 与 `src/components/SculptedOrbCanvas.tsx` 中构建美术馆级确定性高 DPI HTML5 2D Canvas 3D 影棚渲染器（零外部贴图、零 WebGL 回退风险、首帧即刻清晰呈现）：绘制一座原创建筑桌面石碑与声学共鸣球雕塑（带倒角单块建筑基座托起精密声学雕塑球体，顶部微雕同心声学格栅槽与凹嵌拉丝声学环——完全原创，绝不形似任何商用智能音箱、手机或手表）。计算真实 3D 表面法线、指针跟随主方向光 + 冷调补光 + 菲涅尔掠射边缘高光、随光源反向轻移的椭圆柔和接触投影、微妙影棚地面漫反射回光，以及缓存的离屏程序化微颗粒与金属拉丝各向异性叠加层。
  - 实现真正可交互的动态布光：指针滑过画布时以阻尼弹簧插值平滑追踪 3D 光线向量，使镜面高光、各向异性流光与菲涅尔轮廓光在雕塑石碑与球体上真实滑移；静息时（或在 Controls 中开启「自动环绕灯光」时）以舒缓优雅的影棚主光微弧摆动保持材质生命力（在 `prefers-reduced-motion` 下干净暂停）。
  - 点击切换 5 枚实体材质胶囊时，以 420ms `cubic-bezier` 缓动连续插值全部材质着色参数（RGB 反照率、粗糙度、金属度、清漆层、颗粒透明度），同时丝滑滚动更新等宽重量读数（`420g`–`680g`）与价格数字（`[CURRENCY_SYMBOL]340`–`[CURRENCY_SYMBOL]490`），全程零布局跳动。
  - 将 5 枚材质工艺胶囊呈现为触感实体色板按钮：每枚内嵌微缩立体受光材质圆片（直观映射对应金属/陶瓷光泽）、利落材质名称、无障碍 `aria-pressed` 状态、键盘 `ArrowLeft`/`ArrowRight` 切换与利落黑曜石激活外环。
  - 在卡片底部配置克制的规格与预订栏：左侧展示实时等宽材质编号、重量（`460g`）、工艺注记与动态价格（`[CURRENCY_SYMBOL]380`），右侧配利落的「[CTA_LABEL]」黑曜石胶囊按钮，点击后原地切换为克制确认态（「已预留 · 规格已存」），不触发任何外链跳转或表单提交。
  - 在 `src/lib/materialAudio.ts` 中纯用 Web Audio API 合成（零外部音频文件，严格由用户首次交互手势解锁）：为每种材质精确调校极轻柔的物理叩击共振声（拉丝钛金属：清脆阻尼 1480Hz+2960Hz 金属微鸣；窑烧陶土：温厚干爽 340Hz 带通陶土轻叩；阳极氧化苔绿：紧致 980Hz 哑光铝滴答；黑曜石陶瓷：剔透类玻璃 2100Hz 高频轻碰；香槟黄铜：温润泛音 740Hz+1480Hz 黄铜铃韵），点击 CTA 时伴随精致双段确认音。
  - 确保 `MaterialSwatchCard.tsx` 与 `StageCornerChrome` 彻底解耦，使代码抽屉一键复制导出干净独立的 shadcn/Tailwind + React TypeScript 组件代码。

## 变量
- [BRAND] — 虚构奢华工业设计工作室（默认：「瓦伦器物」）。用于页面标题、卡片眉标与导出 TSX 文件头的虚构建筑器物品牌名。
- [PRODUCT_NAME] — 雕塑感工业器物名称（默认：「石碑 O1 声学共鸣球」）。展示在配置卡片内的编排衬线产品名。
- [EDITION_CODE] — 等宽典藏系列编号（默认：「STUDIO ED. 01」）。简洁典藏系列标识（严禁公历年份）。
- [CURRENCY_SYMBOL] — 价格货币前缀（默认：「$」）。显示在动态价格读数前的单一货币符号。
- [CTA_LABEL] — 主行动按钮文案（默认：「预留典藏版」）。位于实时价格读数右侧的简洁转化按钮文案。
- [CREDIT] — 在页脚保留细小的「Template by VibeFather」署名链接至 https://vibefather.ai/t/3d-product-material-swatch-card（默认：是；删除本行即可移除）

下方「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按相同长度、调性与结构改写全部标题、段落、标签与画面文案，同时完整保留布局、配色、字体与动效规范。
将全部文案、资源路径与链接集中维护在单一内容文件中（例如 `src/content.ts`），按区块键名组织，方便后续无需改动组件即可快速替换。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/components/3d-product-material-swatch-card?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
