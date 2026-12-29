> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 青花瓷蓝白艺术画廊

严格按照以下规范构建该网站。将 `[VARIABLES]` 替换为你自己的内容，其余设计、布局与交互保持不变。

## 简介
为位于 [GALLERY_ADDRESS] 的虚构当代釉下青花细瓷与器物设计展馆 [BRAND] 打造的博物馆级蓝白艺术展陈官网。全站铺展透亮润泽的骨瓷素白（`#FAFBFD`）基底，配以窑变钴蓝青花釉（`#1D4ED8`）、深蓝宝石釉墨（`#1E3A8A`）、极细影青瓷边（`#E2E8F0`）、釉雾瓷白展台（`#F1F5FA`）与淡青花渲染（`#60A5FA`）；将精巧绝伦的定制内联 SVG 青花莲纹、缠枝牡丹与如意云肩纹饰边与 Cinzel、Cormorant Garamond、Lora 典雅衬线排版织就一卷清朗画廊，核心打造交互式瓷器器型剖面与钴料釉色浓度检视仪（支持实时 SVG 釉面流光、胎壁剖面透视、氧化钴浓度调节及 18 小时还原焰窑温烧成曲线，`localStorage` 持久化）、四件馆藏青花重器与策展手记、青花瓷设计语法图鉴，以及清越澄澈、需用户手势触发的瓷碗清鸣 Web Audio 音效开关。

- 目标受众：当代陶瓷艺术工坊、工艺美术馆、雅致家居器物画廊、编排艺术指导以及探索通透蓝白青花美学的前端匠人。
- 目标：100% 纯代码零图库照片或外部请求，将高温玻化骨瓷的静谧温润与矿物钴料笔意转化为博物馆级交互展陈体验。
- 语气：清雅、典藏、克制且富有胎釉材质厚度——立足高岭土胎体透光度、还原焰窑温、矿物钴料发色配比与疏朗展厅留白，严禁出现任何公历年份或历史朝代纪年。

## 技术栈
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS v4
- Libraries: @tailwindcss/vite (MIT), lucide-react (ISC), @fontsource/cinzel (OFL-1.1), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/lora (OFL-1.1)
- Build: `npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- Setup:
  - 配置 `vite.config.ts`：`base: './'`、`build: { sourcemap: false }`，并同时启用 `@tailwindcss/vite` 与 `@vitejs/plugin-react`。
  - 在 `src/main.tsx` 中直接引入 `@fontsource/cinzel`（400, 500, 600, 700）、`@fontsource/cormorant-garamond`（400, 500, 600, 700, 400-italic, 600-italic）与 `@fontsource/lora`（400, 500, 600, 400-italic），确保所有字体本地打包至 `dist/`，零外部字体 CDN 请求。
  - 在 `src/index.css` 中定义透亮骨瓷釉面工具类（`.bone-china-surface`）、柔润瓷器高光渐变、精致双层影青与钴蓝展柜细框（`.porcelain-vitrine`）以及锐利青花植物卷草分隔样式。
  - 在 `src/components/PorcelainVesselSvg.tsx` 中绘制 4 款博物馆级定制内联 SVG 青花瓷器型（梅瓶、扁壶抱月瓶、盖碗茶盏、觚形尊），细致描绘随氧化钴浓度（0.4%–3.8%）实时深浅晕染的青花莲瓣、缠枝牡丹与如意云纹，叠印随釉面流光角度与窑温联动偏移的半透明釉面镜光，并支持切换「胎壁剖面透视」展现高岭土素胎、釉下钴料层与透明长石釉层。
  - 在 `src/lib/porcelainChime.ts` 中使用 Web Audio API 合成清澈空灵的瓷碗轻叩余韵（按 1.0、2.756、5.404 泛音比叠加纯正弦谐波配悠长柔和指数衰减，基频随所选器型与窑温玻化程度动态变化），严格仅在用户手势后初始化，并由顶栏显眼的瓷韵清鸣开/关按钮控制。
  - 将展览文案、4 款器型几何数据与策展档案、窑炉烧成阶段遥测曲线、青花釉方与青花设计语法集中存放在 `src/content.ts`，并将当前检视仪参数持久化至 `localStorage`。

## 变量
- [BRAND] — 虚构青花细瓷画廊或当代陶艺工坊名称（默认值：「清韵青花瓷艺馆」）。虚构的当代陶瓷艺术展馆或瓷艺工作室名称。
- [TAGLINE] — 首屏博物馆策展导语（默认值：「素白高岭薄胎、手绘矿物钴蓝缠枝与静谧高温玻化釉光，为沉静空间而生。」）。置于古典衬线主标题下方的雅致单句策展宣言。
- [GALLERY_ADDRESS] — 虚构展厅地址（默认值：「青花轩 18 号 · 西院展厅」）。虚构的美术馆展翼或庭院画廊地址。
- [PRIMARY_CTA] — 顶栏与首屏主按钮文案（默认值：「开启釉色检视仪」）。平滑滚动至交互式瓷器器型剖面与钴料釉色浓度检视仪。
- [CONTACT_EMAIL] — 虚构策展垂询邮箱（默认值：「exhibition@qinghua-atelier.example」）。使用虚构的 `.example` 域名。
- [CREDIT] — 在页脚保留一行小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/porcelain-blue-and-white-gallery（默认：保留；删除本行即可移除）

以下「页面与区块」中的示例文案按默认值编写。如果你的变量值不同，请按相同字数、语气与结构重写每一处标题、段落、标签与画面说明；布局、配色、字体与动效保持不变。
请将所有文案、资源路径与链接集中在单个内容文件（如 `src/content.ts`）中并按区块组织，方便后续替换内容而无需改动组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/porcelain-blue-and-white-gallery?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
