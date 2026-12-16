> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 3D Bespoke Eyewear Frame Studio

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [BRAND] 打造一个博物馆级的奢华 3D 定制眼镜工坊与光学适配配置器，展示 '[FRAME_EDITION]'（'[ATELIER_ORIGIN]'，[CURRENCY]）。整体采用温暖的洞石画廊象牙色（`#F5F2EC`）、浓缩咖啡皮革色（`#1C1917`）、拉丝香槟金（`#B08D57`）与深邃光学墨色，工作台设有主视觉 Three.js WebGL 工作室展台，精细倒角的程序化眼镜框静置于一块质感细腻的暖色石灰岩板上，投下柔和的画廊聚光灯阴影。用户可在 5 种真正各具特色的参数化 3D 轮廓之间切换（Crown Panto、Bold Architectural Square、Titanium Wire Navigator、Sculpted Oval Acetate、Geometric Octagon），从 7 种程序化 PBR 镜框饰面中选择（Amber Havana Tortoiseshell、Espresso Horn、Translucent Champagne Crystal 透出内部金属镜腿芯、Smoked Olive Acetate、Brushed Raw Titanium、Matte Obsidian、Brushed Rose Gold），配置 7 种透射式光学与太阳镜片（Clear Anti-Reflective，带微妙的青绿色 AR 光泽、Warm Amber Gradient、Forest G-15 Polarized、Cobalt Tint、Photochromic Transition 切换、Rose Mirror、Blue-Light Filter），自定义毫米级尺寸（`Lens 44–56mm`、`Bridge 16–24mm`、`Temple 135–150mm`），同时观察 3D 镜框几何体与同步的 **2D 正交光学蓝图与面部适配图** 实时变形，切换 **Animated Folding Temples** 与 **Exploded Assembly View**（分离前框、镜片、5 铰链铰链、鼻托与线芯镜腿！），添加自定义镜腿内侧镌刻（`e.g. M. VANCE · 07/50`），切换 4 种工作室灯光背景（Warm Travertine Daylight、Gallery Charcoal、Sunlit Terracotta、Optical Studio White），并导出 **2x 4-Angle Studio Lookbook PNG**、**Dimensioned Optical Spec Card SVG**、**Printable Optician Prescription Sheet PDF** 或 **JSON configuration**。

- 受众：奢华眼镜 DTC 创始人、独立验光师、工业产品设计师与定制零售顾客。
- 目标：交付一个触感惊艳、转化率极高的 3D 奢华产品配置器，在首帧即散发工艺质感与精密光学工程气息。
- 基调：静谧的米兰奢华工坊：触感温暖、衬线编辑式优雅、锐利精准的光学毫米级遥测。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：three（MIT）、lucide-react（ISC）、@fontsource/cormorant-garamond（OFL-1.1）、@fontsource/plus-jakarta-sans（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 配置 vite.config.ts，设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包纯拉丁字符的 @fontsource/cormorant-garamond（500、600、700）、@fontsource/plus-jakarta-sans（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 在 src/engine/ 下架构 13+ 个模块化 TypeScript 文件（eyewearGeometry.ts 构建带斜面的挤出前框圈，具有真正的钥匙孔/鞍形鼻梁、曲面雕塑镜片、5 铰链金属铰链、钛制鹅颈臂上的硅胶鼻托、符合人体工学的弧形醋酸纤维/金属镜腿，带有可见的内部花丝芯线；pbrMaterials.ts 程序化 CanvasTexture 哈瓦那玳瑁纹、角纹、拉丝钛微颗粒和自定义雕刻内镜腿 CanvasTexture；scene3d.ts 包含工作室照明、基座阴影捕捉器、阻尼轨道和相机预设、动画镜腿折叠和爆炸视图）、src/presets/（editions.ts 包含 5 个精选收藏版）、src/store/（eyewearStore.ts 包含 50 步撤销/重做）、src/components/（TopBar.tsx、Viewport3D.tsx、ConfiguratorRail.tsx、OpticalFitHUD.tsx、SpecOrderSheet.tsx）和 src/exporters/（exportEyewear.ts）。
  - 在 src/engine/pbrMaterials.ts 中，为哈瓦那玳瑁纹（温暖的琥珀色/红木色/浓咖啡色有机斑驳）、京都角纹和拉丝阳极氧化钛生成丰富的多倍频程序化 CanvasTexture 贴图，使近距离 3D 检查看起来像真正的手工制品。
  - 在 src/components/OpticalFitHUD.tsx 中，渲染同步的 2D 建筑毫米光学图纸（`48 □ 21 — 145`）+ 脸宽对比剪影（窄/中/宽适配指示器 + 总框宽 mm + 根据醋酸纤维/钛体积计算出的估计重量克数！）。
  - 实现真正的离线导出：2x Studio Lookbook PNG（4 个相机角度合成到编辑画廊表上，带有框架遥测数据！）、光学蓝图 SVG、JSON 配置保存/加载和 `@media print` 配镜师委托卡 PDF。
  - 在 Playwright 中于 1440x900、1920x1080、390x844 移动端和 prefers-reduced-motion 下，对所有 5 种框架轮廓、玳瑁纹/水晶/钛材料、折叠和爆炸动画、光学适配视图以及导出进行彻底验证，确保零控制台错误。

## 变量
- [BRAND] — 光学工坊名称（默认：“Veloce Ottica”）。虚构的奢华眼镜品牌
- [FRAME_EDITION] — 精选镜框型号（默认：“Crown Panto No. 07”）。默认加载的轮廓版本
- [ATELIER_ORIGIN] — 工艺原产地标语（默认：“Hand-Finished · Sabae / Milan”）。编辑式工艺说明文字
- [CURRENCY] — 定制订单货币（默认：“USD”）。定制订单摘要所用货币
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/3d-bespoke-eyewear-frame-studio（默认：是；删除此行即可移除）

“页面与区块”下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/3d-bespoke-eyewear-frame-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
