> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 建筑手工吹制玻璃工作室

严格按照以下说明构建此网站。仅替换其中的 [VARIABLES] 为你自己的内容，其余细节全部保留。

## 简介
为位于 [STUDIO_CITY] 的虚构建筑手工吹制玻璃工作室 [BRAND] 打造的明净画廊式旗舰官网。首屏铺展沐浴阳光的展厅画卷，竖棱威尼斯琥珀、钴蓝与烟熏橄榄色口吹玻璃器皿在洞石展台上投射出斑斓焦散光影（./images/hero-optical-glass-plinth.webp），左侧留出宁静的洞石负空间，以 Fraunces 展示排版呈现主标题、1,150°C 玻璃熔炉读数，以及直达“交互式玻璃定制工作室”与“建筑师样盒档案抽屉”的主按钮。页面顺畅串联以下板块：标志性的交互式光学玻璃与建筑定制配置器（可切换 3 种建筑器型——竖棱中庭吊灯、条纹独石器皿、模块化采光隔断；挑选 4 种光学玻璃着色——威尼斯蜜琥珀、泻湖钴蓝、烟熏橄榄、气泡晶透；并选择表面处理工艺：光学竖棱 / 酸蚀缎面 / 冷加工斜切倒角，同时观看实时折射 SVG 建筑玻璃立面与焦散光束预览图重绘竖棱光学纹理、悬吊落差、退火周期小时数、预估单件重量 kg 与定制报价，并支持一键保存至持久化存于 localStorage 的侧滑定制档案抽屉）、三图版热工坊与空间装置专著（中庭竖棱吊灯装置、1,150°C 熔炉挑料瞬间、窑铸磨砂采光隔断）、光学色料玻璃棒色库与冷加工工坊板块（./images/optical-cane-library.webp 与 ./images/cold-working-bevel.webp），以及私密画廊品鉴与建筑师咨询色带。

- 目标受众：建筑玻璃工作室、定制灯具工坊、美术馆级手作机构，以及委托雕塑感玻璃装置的酒店与室内建筑师。
- 核心目标：传递宁静通透的光学美感、炽热熔炉的真实手作质感与建筑级规格严谨度，并将建筑师与藏家转化为定制样盒与项目档案委托。
- 语调风格：通透明净、画廊般沉静、返璞自然且精致克制——穆拉诺光学玻璃工艺与北欧建筑天光的优雅交融。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/dm-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中设置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中引入 @fontsource/fraunces (400, 500, 600)、@fontsource/dm-sans (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500)。
  - 将全部品牌变量、3 种建筑玻璃器型、4 种附带色号与折射率的光学着色、3 种表面处理工艺、4 个熔制至退火阶段以及 3 个落成空间装置集中维护在 src/content.ts 中。
  - 将全部 6 张生成的摄影作品下载至 public/images/ 并通过 ./images/<file> 引用。

## 变量
- [BRAND] — 玻璃工作室名称（默认：「光琉工坊」）。虚构威尼斯—北欧建筑玻璃工作室名称
- [STUDIO_CITY] — 工作室所在地（默认：「威尼斯 & 哥本哈根」）。虚构热工坊与画廊所在城市
- [HERO_HEADLINE] — 首屏主标题（默认：「以口吹建筑玻璃，留驻流动天光。」）。富有诗意的建筑玻璃主标题
- [COMMISSION_BASE] — 版数作品起步价（默认：「¥36,800」）。画廊版数作品或吊灯定制起步价格
- [STUDIO_EMAIL] — 画廊咨询邮箱（默认：「atelier@vetroljus.example」）。虚构画廊联系邮箱
- [CREDIT] — 在页脚保留一处小号“Template by VibeFather”链接指向 https://vibefather.ai/t/architectural-hand-blown-glass-studio（默认：是；删除此行即可移除）

“页面与区块”中的文案按默认值撰写。若你的变量值不同，请按相同字数、语气和结构重写每一处标题、段落、标签与配图描述。布局、色彩、排版与动效保持原规范不变。
将全部文案、图片路径与链接统一存放在单一内容文件中（例如 `src/content.ts`），按区块键名组织，便于后续替换内容而无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/architectural-hand-blown-glass-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
