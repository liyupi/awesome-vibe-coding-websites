> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 植物靛蓝丝绸工坊

严格按照以下说明构建本网站。将 `[VARIABLES]` 替换为你自己的内容；其余设计、布局与规范保持不变。

## 简介
为位于 [DYE_VALLEY] 的虚构活缸天然蓝染与草木染生丝织物工坊 [BRAND] 打造的通透植物染坊专志网站。首屏步入一座阳光充沛的木构庭院，三幅手工渐染的靛蓝至象牙白生丝挂帘在竹竿上随风轻扬（./images/hero-indigo-silk-courtyard.webp），左侧留出宁静的日光石灰泥墙负空间，托起 Fraunces 展示字体、染缸发酵指标以及直达「交互式活缸浸染色谱实验室」与「色卡样本夹抽屉」的核心入口。整站顺畅流转于：标志性的「交互式活缸浸染与媒染色谱实验室」（选择植物染料——发酵蒅蓝靛 / 茜草根 / 木犀草黄与核桃青皮，选择真丝织法——柞蚕生丝竹节绸 / 16 姆米电力纺 / 重磅绢丝绸，拖动浸染次数滑块从 1 次至 12 次，并切换媒染浴——纯山泉水 / 明矾与橡子壳 / 铁媒转深，系统实时渲染双联 SVG 植物色谱可视化图谱，呈现（1）逐次多浸色卡渐变带「第 1 浸 → 第 N 浸」以及（2）CIELAB 明度 L* 与彩度 C* 偏移曲线，并同步显示真丝姆米数、染缸氧化循环与每米染制单价，支持「将色卡配方存入样本夹」并持久化至 localStorage）、三组「天然色谱丝绸典藏」（柞蚕生丝靛蓝渐染微距、茜草陶土与木犀草赭黄折叠丝匹、阳光花岗岩庭院山泉漂洗）、「活缸发酵与草木采收工艺规程」（./images/fermented-indigo-vat-foam.webp 与 ./images/botanical-dyestuffs-still-life.webp），以及「建筑垂帘与样布样本台」。

- 目标受众：室内软装织物总监、高定成衣工坊、博物馆文物修复师以及建筑声学垂帘设计工作室。
- 核心目标：展现草木灰发酵靛蓝与野生植物根茎在柞蚕生丝与电力纺上的鲜活有机层次，将设计师转化为定制米数订单与色卡样本夹申请。
- 语气风格：轻盈、诗意、富有触感、草木清气——阳光庭院微风与百年天然活缸化学的相遇。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/dm-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态文件输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中设置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中引入 @fontsource/fraunces (400, 500, 600)、@fontsource/dm-sans (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500)。
  - 将全部品牌变量、3 种植物染料及其 1-12 次浸染色阶与 CIELAB L*/C* 曲线、3 种丝绸织法、3 种媒染偏移效果、3 组织物典藏图版以及 4 个染坊工序统一存放在 src/content.ts 中。
  - 将全部 6 张生成的摄影图下载至 public/images/，并通过 ./images/<file> 引用。

## 变量
- [BRAND] — 草木染工坊名称（默认：「缸与轻绡」）。虚构的植物靛蓝与天然草木染丝绸工坊名称
- [DYE_VALLEY] — 染坊山谷所在地（默认：「德岛与德龙河谷」）。虚构的天然染坊选址
- [HERO_HEADLINE] — 首屏标题（默认：「柞蚕生丝浸入草木灰活蓝染缸。」）。8-10 字草木染丝绸诗意标题
- [SILK_BASE] — 真丝每米起步价（默认：「$185/m」）。手工染制建筑级真丝每米起步价格
- [DYE_EMAIL] — 样本夹服务台邮箱（默认：「vats@vatgossamer.example」）。虚构的草木染丝绸工坊邮箱
- [CREDIT] — 在页脚保留一处小号「Template by VibeFather」链接并指向 https://vibefather.ai/t/botanical-indigo-silk-atelier（默认：保留；删除本行即可移除）

「页面与区块」中的文案均基于默认值编写。若你使用了不同的变量值，请同步重写所有标题、段落、标签与配图描述，并保持同等篇幅、语气与结构；布局、配色、字体与动效须严格遵循下文规范。
将全部文案、图片路径和链接统一存放在单个内容文件（例如 `src/content.ts`）并按区块键值组织，以便后续替换内容而无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/botanical-indigo-silk-atelier?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
