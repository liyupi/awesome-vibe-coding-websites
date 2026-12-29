> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 限量球鞋定制发售旗舰店

请严格按照下方规范构建本网站。将文中的 [VARIABLES] 替换为你自己的数值，其余版式、材质与交互细节保持不变。

## 简介
为机能鞋履工作室 [BRAND] 打造的旗舰级 3D 交互限量球鞋定制与发售商城，围绕原创雕塑感竞速跑鞋 [MODEL_NAME]（零真实商业品牌标志或商标轮廓）构建高转化体验。页面核心是一座支持光线投射点选的 Three.js 3D 球鞋旋转展台：访客可直接点击五个雕塑分区（中底缓震、飞织鞋面、后跟外骨骼、鞋带孔环、大底纹路）实时定制配色与程序化 PBR 材质，切换三套棚拍灯光方案，查看动态刷新的克重与能量回弹遥测指标，一键载入秀场预设方案，勾选美码/欧码/厘米尺码，并在极致顺滑的右侧滑出抽屉中完成本地限量发售席位预订。

- 目标受众：球鞋收藏家、机能潮流爱好者、工业设计玩家，以及追求个性化定制限量科技跑鞋的电商消费者。
- 核心目标：以即时的 3D 分区定制互动建立强烈掌控感与作品归属感，结合限量发售稀缺机制高效驱动下单转化。
- 语气风格：凌厉、充满动能、画廊级机能街头美学——极具冲击力的窄体秀场展示标题搭配严谨真实的生物力学工程数据。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/barlow-condensed (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build: { sourcemap: false }`，确保所有静态资源均以相对路径稳定解析且不输出源码映射。
  - 在 `src/main.tsx` 中直接引入 `@fontsource/barlow-condensed`（600、700、800）、`@fontsource/inter`（400、500、600）与 `@fontsource/jetbrains-mono`（400、500、600），并在 `tailwind.config.js` 中映射到 `font-display`、`font-sans` 与 `font-mono`。
  - 完全使用程序化 Three.js 几何体（`ExtrudeGeometry` 弧形滚动中底、人体工学分层鞋面、外骨骼后跟稳定架、分段鞋带孔与管状编织鞋带、几何刀锋大底齿块）构建原创雕塑感性能跑鞋，按分区实现 `Raycaster` 点击与悬停选中，严禁出现任何可辨识的商用球鞋标志或轮廓。
  - 在 `src/three/textures.ts` 中使用本地 HTML5 `CanvasTexture` 程序化生成哑光微绒、工程透气针织、编织碳板与战术防撕裂网格的凹凸及粗糙度贴图，并通过 `three/examples/jsm/environments/RoomEnvironment.js` 与 `PMREMGenerator` 合成棚拍反射光，零外部 HDRI 或贴图链接。
  - 将全部品牌标识、鞋款文案、5 大定制分区、色卡、含克重与刚度变化的 PBR 材质参数、4 套秀场预设、生物力学解剖热点、尺码库存及发售通行证信息集中在由模板变量驱动的单一强类型模块 `src/content.ts` 中。
  - 全站仅使用相对发售倒计时（如剩余 `03:42:18`）与限量批次号（`EDITION 01 · 142 / 500 PAIRS`），严禁在前端界面任何位置显示公历日期或版权年份。
  - 全局尊重 `prefers-reduced-motion`，关闭转盘持续待机自转并将镜头视角切换改为利落直跳，同时完整保留指针拖拽旋转、3D 光线点选、灯光切换与抽屉操作。

## 变量
- [BRAND] — 鞋履设计实验室名称（默认值：「动能实验所」）。展示在顶栏、首屏与发售通行证上的虚构机能鞋履工作室名称。
- [MODEL_NAME] — 限量球鞋型号（默认值：「动能竞速 Velo-01」）。贯穿定制台主标题与工程参数表的原创雕塑感跑鞋代号。
- [DROP_LABEL] — 限量发售批次徽章（默认值：「第一批次 · 档案棚拍限定版」）。显示在定制器上方的大写发售序列标识。
- [BASE_PRICE] — 定制起售价（默认值：「¥1,999」）。选配碳板材质升级前的基础定制零售价格。
- [STUDIO_ADDRESS] — 实验室工坊地址（默认值：「深圳市南山区先锋原型工坊 204 号」）。展示在黑曜石页脚中的虚构制鞋工坊街道地址。
- [CREDIT] — 在页脚保留一行小号「Template by VibeFather」署名链接并指向 https://vibefather.ai/t/3d-limited-sneaker-customizer-drop-store（默认：开启；删除本行即可移除）

下方「页面与区块」中的示例文案按默认值撰写。若你修改了变量值，请同步改写每一处标题、段落、标签与图示说明，保持同等篇幅、语气与信息结构；版式、配色、字体与动效规范维持不变。
请将全部文案、素材路径与链接集中存放在单个内容文件（如 `src/content.ts`）中并按区块索引，便于后续替换内容而无需改动组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-limited-sneaker-customizer-drop-store?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
