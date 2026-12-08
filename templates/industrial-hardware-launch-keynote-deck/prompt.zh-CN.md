> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 工业硬件发布主题演讲幻灯片

完全按照以下描述构建此网站。将 [VARIABLES] 替换为您自己的值；其余所有内容保持不变。

## 简报
为 [BRAND] 打造一套 12 页 16:9 工业硬件发布主题演讲幻灯片，揭晓 [PRODUCT_NAME]（[TAGLINE]）。遵循严谨的 Dieter Rams / 慕尼黑精密美学：哑光黑曜石（#0B0C0E）、阳极氧化石墨（#16181C）、喷砂银（#D4D8DF）与利落的信号橙（#FF5500），并以 4 张真实照片级影棚硬件图版为视觉锚点，图版下载自 https://media.vibefather.ai/assets/e815be2f-acba-4781-a5f6-2c193b5a05cd/。全部 12 页聚焦的 16:9 幻灯片均保持干净的演示留白（绝不堆砌文字墙）：(01) 全出血主视觉揭晓，使用 hw-hero-anodized-device.webp（设备置于右侧玄武岩边缘，平静的左侧黑曜石画布上呈现纪念碑式的 [BRAND] + [PRODUCT_NAME] 展示字体 + 'Press -> or Space' 提示）；(02) 设计论点与三条物理原则；(03) 一体成型工艺分屏，使用 hw-machined-chassis-macro.webp + 0.02mm CNC 倒角标注；(04) 内部架构与爆炸图 BoM，使用 hw-exploded-components-flatlay.webp，配可点击的元件标注芯片；(05) 交互式声学与电池遥测模拟器（真正可交互：输出增益 dB、采样率 48/96kHz 与空间 DSP 模式的实时滑块，动态重绘 SVG 频率响应曲线，并实时更新电池续航小时数、热余量与 THD+N 规格）；(06) 触感界面解剖（滚花旋转编码器、触觉微动开关、声学端口阵列）；(07) 工业设计工作室流程，使用 hw-design-studio-desk.webp + 材质色板规格；(08) 竞品基准对比表（重量、机身、续航、延迟对比通用市场品类）；(09) 制造与良率就绪度（3 阶段 PVT->MP 产线里程碑，不含日历年份）；(10) 单位经济性与硬件毛利结构（BoM、CNC、组装、毛利率 SVG 瀑布图）；(11) 版本阵容与定价（Standard Obsidian / Founders Titanium / Studio Kit）；(12) 结尾预购与媒体联系（[CONTACT_EMAIL]）。完整演示控制：键盘（Left/Right/Space/Home/End）、触摸滑动、点击箭头、低调的底部进度条 + 幻灯片计数器、G 缩略图总览网格、N 演讲者备注 + 实时倒计时/已用计时器、F 全屏切换，以及严格的 @media print CSS，每张横向页面渲染 1 页清晰的 16:9 幻灯片并隐藏 UI 外框。

- 受众：硬件创始人、工业设计工作室、消费电子团队，以及展示新实体设备的 Kickstarter/预购产品负责人。
- 目标：交付一场博物馆级、可交互的 16:9 硬件发布主题演讲，感觉像一场标志性的工业设计媒体简报会，并能干净地导出为 PDF。
- 基调：精确、工程诚实、触感、低调奢华——机加工金属与严谨的瑞士比例。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/space-grotesk（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/space-grotesk（500、600、700）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 从 https://media.vibefather.ai/assets/e815be2f-acba-4781-a5f6-2c193b5a05cd/ 下载全部 4 张工作室照片到 public/images/，并通过 ./images/*.webp 引用——切勿热链。
  - 在 src/index.css 中编写 @media print 规则，使用 @page { size: 16in 9in; margin: 0; }，使每张幻灯片都能干净地每页打印一张，并隐藏导航界面元素。
  - 将所有 12 张幻灯片、演讲者备注、遥测物理参数和 BoM 规格集中到 src/content.ts 中。

## 变量
- [BRAND] — 硬件工作室名称（默认："Klangwerk"）。虚构的工业音频/硬件公司名称
- [PRODUCT_NAME] — 旗舰设备型号（默认："Field-01 Pocket Synth"）。虚构的旗舰硬件型号名称
- [TAGLINE] — 主题演讲副标题（默认："Machined aluminum acoustics for anywhere."）。简洁的 5-7 词硬件定位语
- [CONTACT_EMAIL] — 媒体与投资者联系方式（默认："press@klangwerk.example"）。虚构的硬件工作室邮箱
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/industrial-hardware-launch-keynote-deck（默认：是；删除此行即可移除）

页面与区块（Pages & Sections）下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/industrial-hardware-launch-keynote-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
