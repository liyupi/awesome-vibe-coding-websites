> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 奢华行李箱工坊

请严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的内容，其余部分保持不变。

## 简介
为 [BRAND] 打造一座博物馆级 Three.js 3D 高定硬壳与皮具行李箱工坊工作室，呈献「[CASE_EDITION]」（「[ATELIER_STAMP]」，[CURRENCY]）。以巴黎与苏黎世静谧高定箱包沙龙为格调，选用温润石灰岩象牙白（`#F5F2EC`）、意式浓缩咖小牛皮（`#1C1917`）、拉丝香槟金（`#B08D57`）与暖绒面托盘（`#EBE5DA`），将一只精细压槽的程序化 3D 铝合金与皮革行李箱陈列于倒角石材画廊展台之上，呈现锐利的金属光泽与柔和棚拍阴影。核心功能包含：（1）4 种高定旅行箱尺寸廓形（`国际登机箱 36L · 55×40×23cm`、`加大登机箱 44L · 56×45×25cm`、`中型托运箱 68L · 68×45×27cm`、`远征硬箱 96L · 76×42×37cm`），实时变形真实三维尺寸、容积升数与精确空箱自重 kg；（2）触感材质与五金工艺——6 款程序化 PBR 箱壳饰面（香槟沟槽合金、原色拉丝银、烟熏钛金、哑光黑曜石、高山苔藓绿合金、全粒面荔枝纹马鞍皮）、5 种手工缝制马具皮包边与护角配色（干邑棕、浓缩咖、陶土红、森林绿、曜石黑）、4 种五金金属（拉丝黄铜、缎面钛金、抛光铬银、哑光黑）覆盖箱锁、铆钉与万向轮毂，以及 4 款高定内衬（沙色 Alcantara 翻毛皮、人字纹亚麻、深酒红羊毛、岩灰斜纹布）；（3）**标志性 3D 动态机械结构**——一键触发**`180° 平展开箱`**，让行李箱平缓倾倒至水平并沿左侧铰链顺滑翻开箱盖，清晰展示模块化收纳袋、真皮束衣带与拉链网布隔层（支持切换`收纳套件`：极简版、商务西装折叠套件、摄影师防震隔层！），以及一键**`拉出拉杆`**，让双管伸缩铝合金拉杆顺滑升起！（4）**实时 3D 皮革姓名缩写烫印**——输入最多 3 位字母缩写（如 `A.L.V`），选择烫印工艺（`烫金`、`烫银`、`无色压印`），即可在垂挂的 3D 皮革行李牌上实时渲染精确字样，并通过`铭牌特写`相机胶囊拉近细赏！（5）**交互式航司客舱尺寸合规检测器**——SVG 正交行李箱与机舱行李架适配量规，将精确外部 cm/in 尺寸对照 6 项通用国际航空标准（`欧盟紧凑登机`、`跨大西洋标准`、`美国国内线`、`支线通勤`、`标准托运`、`超规托运`）逐一校验，标示绿色「符合登机」或琥珀色「建议托运」徽章；（6）真正离线多格式导出（2x 四视角工作室型录 PNG——闭合 3/4、开箱内构、铭牌特写、侧视轮廓——带尺寸标注的规格 SVG、JSON 配置保存/加载，以及 `@media print` 高定箱包定制证书 PDF）。

- 受众：奢华箱包 DTC 品牌创始人、高定皮具匠人、工业产品设计师以及讲究品位的常旅客。
- 目标：交付一款具惊人触感与超高转化力的奢华 3D 配置器，其沟槽金属光泽、平展开箱动效与实时烫印铭牌宛若亲临巴黎定制沙龙。
- 语调：巴黎与苏黎世交融的静谧箱包世家优雅感：金属精密工艺、温润马鞍皮具匠心、沉静典雅的字体排印。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 中输出静态文件。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地引入纯拉丁字体的 @fontsource/cormorant-garamond (500, 600, 700)、@fontsource/plus-jakarta-sans (400, 500, 600) 和 @fontsource/jetbrains-mono (400, 500)。
  - 规划 14+ 个模块化 TypeScript 文件，分布在 src/engine/（luggageModel.ts、cabinSizer.ts 将精确外部 cm/in 尺寸、容积 L 与空重 kg 对照 6 项全球航空登机标准校验、materialsPbr.ts 程序化波纹阳极氧化金属凹凸/法线/反照率贴图、荔枝纹全粒面皮革肌理、人字纹内衬及实时 CanvasTexture 3 字母烫印行李牌贴图、luggageGeometry.ts 构建两片带真实横向棱槽几何体的铰链对开箱壳、铆接倒角护角、双金属搭扣锁、真皮顶/侧提手、动态双管伸缩拉杆、4 组内嵌双排万向轮组件及精致内衬与可切换模块化收纳袋/西装夹/摄影隔层、scene3d.ts 奢华影棚布光含柔和金属轮廓反光、石材展台投影捕捉与阻尼相机预设：3/4 主视角、开箱内构、铭牌特写、顶提手）、src/presets/（editions.ts 含 4 款典藏定制箱）、src/store/（luggageStore.ts 含 50 步撤销/重做）、src/components/（TopBar.tsx、Viewport3D.tsx、ConfiguratorRail.tsx、CabinSizerView.tsx、CommissionCardView.tsx）与 src/exporters/（exportLuggage.ts）。
  - 确保 180° 平展开箱动画顺滑且符合物理支点（沿左侧脊缝铰链平稳翻开，绝不穿模穿透底座展台！），令展开与自定义内部收纳组件的过程充满满足感。
  - 实现完整离线导出：2x 四视角工作室型录 PNG、带标注航空适配 SVG、JSON 配置保存/加载，以及 `@media print` 工坊高定委托证书 PDF。
  - 在 1440x900、1920x1080、390x844 移动端及 prefers-reduced-motion 下执行全面 Playwright 校验，覆盖全部 4 种箱体尺寸、箱壳/皮革饰面、180° 平展开箱动画、拉杆伸展动画、实时铭牌烫印更新、航司尺寸校验视图与导出功能，确保零控制台报错。

## 变量
- [BRAND] — 行李箱工坊品牌（默认：「行旅高定工坊」）。虚构的奢华旅行箱包品牌
- [CASE_EDITION] — 主推箱款型号（默认：「登机箱 36L · 香槟合金版」）。初始加载的行李箱典藏版本
- [ATELIER_STAMP] — 工艺材质副标题（默认：「阳极氧化合金与手工马具皮」）。工坊工艺铭文
- [CURRENCY] — 定制报价货币代码（默认：「CNY」）。用于高定订单计价的货币代码
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/3d-luxury-luggage-atelier-studio 的小字「Template by VibeFather」链接（默认：是；删除此行即可移除）

「页面与区块」中的文案均针对默认值编写。如果你的变量值不同，请相应重写所有标题、段落、标签与画面内容——保持相同的字数长度、语调与结构。布局、色彩、字体与动效保持原描述不变。
将所有文案、图片路径与链接集中存放在同一个内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-luxury-luggage-atelier-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
