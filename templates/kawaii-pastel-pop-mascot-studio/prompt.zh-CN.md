> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 软萌粉彩波普贴纸手作工坊

严格按照以下规范构建该网站。将 `[VARIABLES]` 替换为你自己的内容，其余设计、布局与交互保持不变。

## 简介
为位于 [SHOP_CORNER] 的虚构甜美软萌数字文具与贴纸手作工坊 [BRAND] 打造的粉彩波普风格官网。全站立足奶油牛奶白（`#FFFDF9`）与柔桃奶油底（`#FFF4EA`），跃动草莓牛奶粉（`#FF8FAB`）、奶油黄（`#FFE066`）、薄荷汽水绿（`#80ED99`）、蓝莓天空蓝（`#A2D2FF`），并以温润的 `2.5px` 浓咖棕圆角描边与墨字（`#432818`）配偏移糖果硬阴影勾勒绘本般治愈轮廓。页面融合圆润 Q 弹的 Fredoka 展示标题与亲切 Nunito 正文、8 枚 100% 原创定制内联 SVG 云朵/麻薯/星星/青蛙/布丁萌物贴纸（零第三方角色撞脸）、支持 3 档文具心情切换的交互式首屏萌物挂卡吸塑展柜、核心交互式拖拽盖章贴纸板设计工坊（从 8 枚原创 SVG 萌物贴纸中盖章贴放、指针平滑拖拽排布、切换 4 种纸面底纹、自定义贴纸板标题与缩放倾角、`localStorage` 本地保存，并支持基于 HTML5 Canvas 离线导出真实 2 倍高清 PNG 贴纸图）、4 套带实时手作购物篮计数的文具手作套装卡、附可复制糖果色票的粉彩可爱风设计语法，以及显眼且需用户手势触发的 Web Audio 木琴清脆啵啵音效开关。

- 目标受众：独立贴纸文创店、手账与文具创作者、趣味消费级应用、角色插画师，以及打造治愈系粉彩交互玩具的前端创作者。
- 目标：100% 纯代码零外部图片，精准呈现日式糖果粉彩模切贴纸板、温润浓咖棕绘本粗描边与 Q 弹手作乐趣，并内建真正可用的离线高清 PNG 导出功能。
- 语气：欢快、软糯、Q 弹且充满手作温情——洋溢甜美文具魅力、精致模切质感与触感趣味，严禁出现任何公历年份或版权角色影射。

## 技术栈
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS v4
- Libraries: @tailwindcss/vite (MIT), lucide-react (ISC), @fontsource/fredoka (OFL-1.1), @fontsource/nunito (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- Setup:
  - 配置 `vite.config.ts`：`base: './'`、`build: { sourcemap: false }`，并同时启用 `@tailwindcss/vite` 与 `@vitejs/plugin-react`。
  - 在 `src/main.tsx` 中直接引入 `@fontsource/fredoka`（500, 600, 700）、`@fontsource/nunito`（500, 600, 700, 800）与 `@fontsource/jetbrains-mono`（500, 600），确保所有字体本地打包至 `dist/`，零外部 CDN 请求。
  - 在 `src/index.css` 中定义可爱文具手作样式工具类：奶油波点手账纸底纹（`.stationery-dot-bg`）、标志性 `2.5px` 浓咖棕圆角框（`.kawaii-card`，`border: 2.5px solid #432818` 配偏移硬阴影如 `4px 4px 0 #432818` 或 `5px 5px 0 #FF8FAB`）、Q 弹按压下沉反馈（`translate(2px, 2px)`）、荷叶边粉彩胶带分隔带以及在 `prefers-reduced-motion` 下优雅关闭的微弹跳动画。
  - 在 `src/components/MascotStickers.tsx` 中绘制 8 枚 100% 原创超萌几何模切内联 SVG 吉祥物贴纸（每枚均配加厚牛奶白 `#FFFDF9` 模切白边、温润 `#432818` 浓咖线稿、`#FF8FAB` 粉嫩腮红与水润高光点——纯原创造型，零撞脸任何真实 IP）：（1）麻薯云团宝、（2）瞌睡奶油星、（3）薄荷汽水小蛙、（4）草莓牛奶布丁、（5）蓝莓茶杯小熊、（6）糖霜蝴蝶结、（7）蜜桃弯月梦、（8）开心明信片信封。同时导出 React SVG 组件与纯独立 SVG 字符串构造器，供离线 Canvas PNG 导出器以无污染的 2 倍清晰度直接绘制每枚萌物。
  - 在 `src/components/StickerSheetDesigner.tsx` 中实现核心交互式拖拽盖章贴纸板设计器：首次加载即预置 5 枚可爱排布的贴纸，支持 4 种纸面底纹（「奶油方格」「草莓波点」「薄荷格纹」「奶油条纹」）、实时可编辑贴纸板标题、从 8 枚贴纸托盘中点选并在画布任意处点击盖章、顺滑的鼠标与触控指针边界内自由拖拽、选中贴纸虚线草莓环与缩放（`S` / `M` / `L`）、倾角（`-18°` 至 `+18°`）、复制、删除控制、「恢复可爱排版」与「清空贴纸板」按钮、`localStorage` 全状态持久化，以及真正可用的「导出高清贴纸板 PNG」按钮——将底纹纸面、装饰边框、自定义标题与全部已贴 SVG 贴纸绘制到 2 倍离屏 HTML5 Canvas 并触发本地 PNG 下载。
  - 在 `src/lib/xylophoneAudio.ts` 中使用 Web Audio API 合成轻快清脆的五声音阶木琴/马林巴啵啵音效（C5–E5–G5–A5–C6–D6 柔和正弦与微弱三次谐波铃音，导出 PNG 时响起欢快 3 音琶音，盖章/落位伴随清脆气泡啵音），严格仅在用户手势后初始化并由顶栏显眼的木琴音效开关控制。
  - 将全部商店文案、8 枚原创贴纸定义、默认初始贴纸排版、4 套文具手作包（价格、内容物、标签色与 SVG 预览类型）、3 组首屏文具心情主题与粉彩可爱语法集中存放在 `src/content.ts`，并将已放贴纸、纸板主题/标题与手作购物篮记录持久化至 `localStorage`。

## 变量
- [BRAND] — 虚构粉彩可爱风数字文具与贴纸手作工坊名称（默认值：「云朵麻薯手作铺」）。虚构的欢快粉彩贴纸店或数字文具工坊名称。
- [TAGLINE] — 首屏粉彩文具店欢迎宣言（默认值：「Q 弹粉彩模切贴纸、软萌手账纸板与元气口袋萌物，随手盖章、自由排布、一键导出。」）。置于圆润 Fredoka 主标题下方的甜美精炼单句。
- [SHOP_CORNER] — 虚构手作铺街角或摊位门牌（默认值：「三叶草游廊 · 12 号铺」）。虚构的可爱店铺坐标，不含真实品牌或公历年份。
- [PRIMARY_CTA] — 顶栏与首屏主按钮文案（默认值：「打开贴纸工坊」）。平滑滚动至交互式拖拽盖章贴纸板设计器。
- [CONTACT_EMAIL] — 虚构手作铺联系邮箱（默认值：「studio@mochicloud-craft.example」）。使用虚构的 `.example` 域名。
- [CREDIT] — 在页脚保留一行小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/kawaii-pastel-pop-mascot-studio（默认：保留；删除本行即可移除）

以下「页面与区块」中的示例文案按默认值编写。如果你的变量值不同，请按相同字数、语气与结构重写每一处标题、段落、标签与画面说明；布局、配色、字体与动效保持不变。
请将所有文案、资源路径与链接集中在单个内容文件（如 `src/content.ts`）中并按区块组织，方便后续替换内容而无需改动组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/kawaii-pastel-pop-mascot-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
