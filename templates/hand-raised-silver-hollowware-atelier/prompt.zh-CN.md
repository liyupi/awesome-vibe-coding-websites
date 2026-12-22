> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 手工锤揲银器工坊

严格按照以下说明构建此网站。仅替换其中的 [VARIABLES] 为你自己的内容，其余细节全部保留。

## 简介
为位于 [ATELIER_CITY] 的虚构手工锤揲 925 纯银与 958 不列颠银器工坊 [BRAND] 打造的雕塑美术馆级旗舰官网。首屏铺展清冽的北向天光画廊场景，亚光火山玄武岩展台上陈列一只手工锤揲缎面纯银注水执壶与带盖圆柱茶罐（./images/hero-silver-hollowware-vessels.webp），左侧留出利落的冷调画廊负空间，以 Fraunces 展示排版呈现主标题、银料成色读数，以及直达“交互式银器器型工作室”和“藏家定制档案抽屉”的主按钮。页面依次呈现：标志性的交互式银料成色与器物剖面工作室（可选银料成色：958 不列颠高纯银 / 925 精细纹银 / 硫化古韵纹银；器物廓形：竖棱注水执壶 / 圆柱茶罐 / 阔口礼仪钵；表面平锤肌理：镜面压光 / 细密缎面锤纹 / 粗犷横纹锻打，实时绘制建筑感 SVG 器物剖面图，标示精确底壁与口沿厚度 mm、初始银圆片直径 mm、成器克重与金衡盎司重量、锤揲与退火回次以及定制报价，并支持一键保存至持久化存于 localStorage 的侧滑藏家定制抽屉）、三图版常设馆藏画廊（美术馆石座器皿三联作、礼仪茶罐与弯柄茶则、缎面平锤微距光影）、钢砧锤揲与退火规程（./images/steel-stake-raising.webp 与 ./images/silversmith-hammers-bench.webp），以及私密画廊品鉴与建筑级餐桌器皿定制色带。

- 目标受众：当代银匠工坊、美术馆级工艺画廊、建筑餐具设计师以及贵金属手作器物藏家。
- 核心目标：礼赞整片银板无缝锤揲的严苛工艺、平锤微面的北光反射与传世贵金属的恒久价值，将藏家与策展人转化为定制器物委托。
- 语调风格：清冽通透、雕塑般克制、严整有序且历久弥新——北欧工艺美术馆与北向天光银匠铁砧工台的交汇。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/dm-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中设置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中引入 @fontsource/fraunces (400, 500, 600)、@fontsource/dm-sans (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500)。
  - 将全部品牌变量、3 种银料成色（958 不列颠银、925 纹银、硫化纹银）、3 种含 SVG 轮廓路径的器物廓形、壁厚 mm、克重与金衡盎司数据表、3 种平锤表面肌理、3 件馆藏版数作品及 4 个锤揲阶段集中维护在 src/content.ts 中。
  - 将全部 6 张生成的摄影作品下载至 public/images/ 并通过 ./images/<file> 引用。

## 变量
- [BRAND] — 银匠工坊名称（默认：「砧银工坊」）。虚构当代手工锤揲银器工作室名称
- [ATELIER_CITY] — 工坊所在城市（默认：「谢菲尔德 & 哥本哈根」）。虚构欧洲银匠工坊城市
- [HERO_HEADLINE] — 首屏主标题（默认：「整片纯银，在铁砧与木槌间徐徐拔高成器。」）。富有雕塑感的银艺主标题
- [VESSEL_BASE] — 定制器皿起步价（默认：「¥21,800」）。手工锤揲纯银器皿起订价格
- [ATELIER_EMAIL] — 画廊定制邮箱（默认：「bench@stakesilver.example」）。虚构银匠画廊联系邮箱
- [CREDIT] — 在页脚保留一处小号“Template by VibeFather”链接指向 https://vibefather.ai/t/hand-raised-silver-hollowware-atelier（默认：是；删除此行即可移除）

“页面与区块”中的文案按默认值撰写。若你的变量值不同，请按相同字数、语气和结构重写每一处标题、段落、标签与配图描述。布局、色彩、排版与动效保持原规范不变。
将全部文案、图片路径与链接统一存放在单一内容文件中（例如 `src/content.ts`），按区块键名组织，便于后续替换内容而无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/hand-raised-silver-hollowware-atelier?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
