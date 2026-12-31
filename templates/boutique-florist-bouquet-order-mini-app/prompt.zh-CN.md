> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 精品花艺手捧定制小程序

严格按照以下规范构建本网站。将文中的 [VARIABLES] 替换为你的目标内容；其余结构、配色、排版与交互细节保持不变。

## 简介
为位于 [CITY] [NEIGHBORHOOD]、由首席花艺设计师 [CURATOR] 主理的独立植物花艺工作室 [BRAND]，打造一款温暖手抄纸杂志奢华风格的移动优先 Web 应用。该小程序支持顾客浏览当季精选花艺作品、按枝实时组合定制手捧花束并查看色彩和谐度分析、自由搭配日本原麻或手工桑皮牛皮包装纸与真丝缎带、实时预览手写书法礼品贺卡、预约当日同城闪送或花房自提，并在基于 localStorage 的购物袋中管理订单——在手机、平板与桌面端全视口原生自适应呈现，绝不使用任何伪造手机边框。

- 目标受众：在 [CITY] 订购当日达手工定制花束的注重审美赠礼者、本地精品空间主理人与植物花艺爱好者。
- 核心目标：引导访客从当季花材探索顺畅过渡到沉浸式手捧花材搭配、手写卡片撰稿，并安心完成当日同城配送下单。
- 语气风格：克制、富有纸张触感与植物志质感的轻奢杂志风——宛如手抄纸装帧的花艺图鉴般温润从容，同时配以清晰标价、诚恳的花材养护说明与毫不费力的交互体验。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/caveat (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 初始化配置：
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false }，确保所有打包后的 JS、CSS、字体及 public/images/* 资源在静态托管环境下通过相对路径正常加载。
  - 在 src/main.tsx 中引入自托管 Fontsource CSS：@fontsource/cormorant-garamond（400、500、600、700、400-italic、500-italic）、@fontsource/plus-jakarta-sans（400、500、600、700）、@fontsource/caveat（400、500、600）与 @fontsource/jetbrains-mono（400、500）。严禁加载任何外部 CDN 字体。
  - 将全部工作室文案、精选花束目录、当季花材数据、包装布纸、真丝缎带、贺卡短语模板、配送区域、相对配送时段、花材养护手风琴条目及初始预置数据集中保存在类型完备的单文件 src/content.ts 中，并按模板变量参数化。
  - 创建独立的 src/storage.ts 持久化模块封装 localStorage（带安全 JSON 容错）及逼真的初始演示数据（购物袋中预置 1 款精选花束 + 1 款定制花束、2 套已保存定制配方、1 笔近期已送达花房订单），确保任何页面首次打开均不留空白。
  - 采用基于 window.location.hash 同步的哈希路由（#/、#/compose、#/studio、#/bag），支持直接链接访问与浏览器前进/后退；空哈希或未知路由默认回退至 #/。
  - 在项目初始化时将「素材」章节列出的 3 张 VibeFather 植物静物摄影图下载至 public/images/，在页面中以 ./images/<file>.webp 相对路径引用，并在项目根目录的 ASSETS.md 中登记来源。

## 变量
- [BRAND] — 花艺工作室名称（默认：「花瓣工坊」）。展示于顶部刊头、左侧导航栏、订单票据与贺卡火漆压印的虚构独立花艺品牌名。
- [CITY] — 同城配送城市（默认：「成都」）。花艺工作室当日配送车队所服务的城市。
- [NEIGHBORHOOD] — 旗舰花房街区（默认：「雪松巷花房」）。用于花房自提指引与页脚地址的虚构街区或花房位置。
- [CURATOR] — 首席花艺设计师（默认：「佐藤真莲」）。署名于花房理念随笔与花束签名卡片的虚构创始人或主理花艺师。
- [CURRENCY] — 货币显示代码（默认：「CNY」）。用于花材单价、包装加价与购物袋合计显示的三位货币代码（USD、GBP、EUR、CNY）。
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」链接至 https://vibefather.ai/t/boutique-florist-bouquet-mini-app（默认：开启；删除本行即可移除）

「页面与区块」中的示例文案均基于默认值撰写。若你修改了变量值，请同步改写所有标题、正文、标签与文案使其契合新设定——保持相近长度、语气与结构；布局、色彩、字体与动效严格维持不变。
将全部文案、图片路径与链接集中存放在单个内容文件（例如 `src/content.ts`）中并按区块分键组织，便于后续无需修改组件代码即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/boutique-florist-bouquet-order-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
