> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 定制眼镜镜架工作室

请严格按照下方说明构建该网站。将 [VARIABLES] 替换为你自己的值；其余部分保持不变。

## 简介
为 [BRAND] 打造一座美术馆级奢华 3D 定制眼镜工坊与光学适配配置器，主推「[FRAME_EDITION]」（「[ATELIER_ORIGIN]」，计价货币：[CURRENCY]）。整体采用暖调洞石画廊象牙白（`#F5F2EC`）、浓缩咖啡皮革黑（`#1C1917`）、拉丝香槟金（`#B08D57`）与深邃光学墨色，核心舞台为 Three.js WebGL 展台底座——精雕倒角的程序化眼镜镜架静置于温润石灰岩石板之上，映衬柔和的画廊聚光投影。用户可在 5 款结构迥异的参数化 3D 镜框廓形间自由切换（皇冠潘托、建筑感粗框方架、钛金属细丝飞行员架、雕塑椭圆板材架、几何八边形），挑选 7 种程序化 PBR 镜框材质（琥珀哈瓦那玳瑁、浓缩咖啡牛角纹、可透视内部金属镜腿芯线的半透明香槟水晶、烟熏橄榄绿板材、拉丝原生钛、哑光黑曜石、拉丝玫瑰金），配置 7 种透射式光学与太阳镜片（带微妙青绿镀膜反光的透明防反射镜片、暖琥珀渐变、森林绿 G-15 偏光、钴蓝染色、光致变色切换、玫瑰镜面、防蓝光滤镜），精细调节毫米级尺寸（`镜片宽 44–56mm`、`鼻梁宽 16–24mm`、`镜腿长 135–150mm`）并实时观察 3D 镜架几何与同步的 **2D 正交光学蓝图及脸型贴合图示** 动态形变；还支持切换 **动态折叠镜腿** 与 **爆炸拆解组装视图**（将前框、镜片、五齿铰链、鼻托与带金属芯线的镜腿逐层分离），自定义镜腿内侧激光镌刻（如 `L. SHEN · 07/50`），切换 4 种影棚布光背景（暖洞石日光、画廊炭灰、日光赤陶、光学影棚纯白），并支持离线导出 **2x 四视角影棚画册 PNG**、**带尺寸标注的光学规格卡 SVG**、**可打印验光师处方定制单 PDF** 或 **JSON 配置文件**。

- 受众：高端眼镜 DTC 品牌创始人、独立验光师、工业产品设计师及高端定制零售消费者。
- 目标：在首帧即传递令人惊叹的触感工艺与精密光学工程美学，打造具备超高转化力的 3D 奢品定制配置器。
- 语调：静谧的米兰高定工坊气质：温润触感、衬线编辑格调，以及分毫不差的毫米级光学遥测精度。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包引入 @fontsource/cormorant-garamond（500、600、700）、@fontsource/plus-jakarta-sans（400、500、600）与 @fontsource/jetbrains-mono（400、500）。
  - 模块化组织 13 个以上 TypeScript 文件，分布于 src/engine/（eyewearGeometry.ts 负责构建带真实钥匙孔/马鞍式鼻梁的倒角挤出前框、弧面雕塑镜片、五齿金属铰链、钛合金鹅颈臂硅胶鼻托，以及内置可见雕花金属芯线的人体工学弧形板材/金属镜腿；pbrMaterials.ts 负责生成哈瓦那玳瑁、牛角纹理、拉丝钛微纹理与镜腿内侧自定义镌刻的 CanvasTexture；scene3d.ts 负责影棚布光、展台投影接收面、阻尼轨道相机与预设视角、镜腿折叠动画与爆炸拆解视图）、src/presets/（editions.ts 含 5 款藏家甄选预设）、src/store/（eyewearStore.ts 支持 50 步撤销/重做）、src/components/（TopBar.tsx、Viewport3D.tsx、ConfiguratorRail.tsx、OpticalFitHUD.tsx、SpecOrderSheet.tsx）以及 src/exporters/（exportEyewear.ts）。
  - 在 src/engine/pbrMaterials.ts 中，为哈瓦那玳瑁（暖琥珀/桃花心木/深咖有机斑纹）、京都牛角细纹与拉丝阳极氧化钛生成细腻的多倍频程序化 CanvasTexture 贴图，使近距离 3D 检视呈现真实手工质感。
  - 在 src/components/OpticalFitHUD.tsx 中，渲染同步联动的 2D 建筑制图感毫米级光学图纸（`48 □ 21 — 145`）与脸宽适配轮廓图（窄脸 / 标准 / 宽脸贴合度指示 + 镜架总宽 mm + 根据板材/钛合金体积实时估算的克重）。
  - 实现真正的离线导出能力：2x 影棚画册 PNG（将 4 个机位视角合成为附带光学参数的编辑画廊海报）、光学蓝图 SVG、JSON 配置存取，以及基于 `@media print` 的验光师定制委任卡 PDF。
  - 在 Playwright 中针对 1440x900、1920x1080、390x844 移动端及 prefers-reduced-motion 模式进行全面校验，覆盖全部 5 款镜框廓形、玳瑁/水晶/钛材质、折叠与爆炸拆解动画、光学适配视图及导出功能，确保零控制台报错。

## 变量
- [BRAND] — 光学工坊名称（默认：「微光镜坊」）。虚构的高端眼镜品牌名
- [FRAME_EDITION] — 主推镜架型号（默认：「皇冠潘托 07 号」）。默认加载的廓形款式
- [ATELIER_ORIGIN] — 工艺产地标语（默认：「手工精制 · 鲭江 / 米兰」）。编辑感工艺副题
- [CURRENCY] — 定制计价货币（默认：「CNY」）。用于定制订单汇总的货币单位
- [CREDIT] — 在页脚保留一行小巧的「Template by VibeFather」链接并指向 https://vibefather.ai/t/3d-bespoke-eyewear-frame-studio（默认：保留；删除本行即可移除）

「页面与区块」中的文案均按默认值编写。若你的变量值不同，请按相同长度、语调与结构改写每一处标题、段落、标签与图示说明；布局、色彩、排版与动效保持原样。
请将所有文案、图片路径与链接集中保存在单一内容文件中（例如 `src/content.ts`），并按区块作为键名组织，以便后续无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-bespoke-eyewear-frame-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
