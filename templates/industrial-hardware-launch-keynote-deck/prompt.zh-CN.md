> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 工业硬件发布主题演讲幻灯片

请严格按照以下说明构建此网站。仅替换其中的 [VARIABLES] 为你自己的内容，其余部分保持不变。

## 简介
为 [BRAND] 打造一套 12 页 16:9 工业硬件发布主题演讲幻灯片，正式揭晓旗舰产品 [PRODUCT_NAME]（[TAGLINE]）。秉承克制严谨的德国慕尼黑精密工业美学：哑光黑曜石（#0B0C0E）、阳极氧化石墨（#16181C）、喷砂银（#D4D8DF）与利落信号橙（#FF5500），并由从 https://media.vibefather.ai/assets/e815be2f-acba-4781-a5f6-2c193b5a05cd/ 下载的 4 张照片级棚拍工业硬件实景图锚定视觉。全部 12 页聚焦 16:9 幻灯片均保留克制的演讲留白（绝不堆砌大段文字）：(01) 全画幅主视觉揭晓，采用 hw-hero-anodized-device.webp（硬件主体置于右侧玄武岩边缘，左侧沉静黑曜石画布呈现宏大的 [BRAND] + [PRODUCT_NAME] 展示排版及「按 -> 或空格键继续」引导）；(02) 设计主张与三大物理原则；(03) 一体化机身工艺分栏，展示 hw-machined-chassis-macro.webp 与 0.02mm CNC 倒角标注；(04) 内部架构与爆炸物料清单（BoM），搭配 hw-exploded-components-flatlay.webp 与可点击零部件标注标签；(05) 交互式声学与续航遥测模拟器（真正可交互：实时调节输出增益 dB、采样率 48/96kHz 与空间 DSP 模式滑块，动态重绘 SVG 频响曲线并实时更新电池续航小时数、热裕度与 THD+N 失真指标）；(06) 触控界面解剖（滚花旋钮编码器、触觉微动开关、声学开孔阵列）；(07) 工业设计工作室流程，展示 hw-design-studio-desk.webp 与材质色板参数；(08) 竞品基准对比表（重量、机身材质、续航与延迟对比通用市场品类）；(09) 量产与良率准备度（不含公历年份的三阶段 PVT->MP 产线里程碑）；(10) 单位经济模型与硬件毛利堆栈（BoM、CNC 加工、组装与毛利 SVG 瀑布图）；(11) 版本阵容与定价（标准黑曜石版 / 创始钛金属版 / 录音室套装）；(12) 终页预售与媒体联络（[CONTACT_EMAIL]）。配备完整演示控制：键盘导航（Left/Right/Space/Home/End）、触屏滑动、左右点击箭头、精致底部进度条与页码计数、G 键缩略图总览网格、N 键演讲者备注 + 实时计时器、F 键全屏切换，以及严格的 @media print CSS 规则，每页横向纸张精准打印 1 张无界面干扰的 16:9 幻灯片。

- 受众：硬件创始人、工业设计工作室、消费电子研发团队，以及筹备众筹/预售发布会的实体产品负责人。
- 目标：交付一套博物馆级、可交互的 16:9 硬件发布主题演示，既呈现标志性工业设计媒体发布会的质感，又能整洁导出为 PDF。
- 调性：精密、工程坦诚、富有触感、低调奢华——切削金属工艺与严谨瑞士比例的融合。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中设置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中引入 @fontsource/space-grotesk (500, 600, 700)、@fontsource/inter (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500)。
  - 将全部 4 张棚拍照片从 https://media.vibefather.ai/assets/e815be2f-acba-4781-a5f6-2c193b5a05cd/ 下载至 public/images/，并通过 ./images/*.webp 引用——严禁外链盗链。
  - 在 src/index.css 中编写 @media print 规则并声明 @page { size: 16in 9in; margin: 0; }，确保每页幻灯片单独成页且自动隐藏导航控件。
  - 将全部 12 页幻灯片内容、演讲者备注、遥测物理参数与 BoM 规格集中存放于 src/content.ts。

## 变量
- [BRAND] — 硬件工作室名称（默认：「声工坊」）。虚构工业音频/硬件公司名称
- [PRODUCT_NAME] — 旗舰设备型号（默认：「Field-01 口袋合成器」）。虚构旗舰硬件型号名称
- [TAGLINE] — 主题演讲副标题（默认：「随行而动的一体切削铝制声学仪器。」）。精炼的硬件定位标语
- [CONTACT_EMAIL] — 媒体与投资人联络邮箱（默认：「press@shenggongfang.example」）。虚构硬件工作室邮箱
- [CREDIT] — 在页脚保留指向 https://vibefather.ai/t/industrial-hardware-launch-keynote-deck 的小号「Template by VibeFather」链接（默认：是；删除本行即可移除）

下方「页面与区块」中的文案均针对默认值编写。如果你的变量值不同，请按相同字数、调性与结构改写每一处标题、段落、标签与图像。布局、配色、字体与动效保持不变。
请将所有文案、图片路径与链接集中保存在单个内容文件（例如 `src/content.ts`）中并按区块索引，以便日后无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/industrial-hardware-launch-keynote-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
