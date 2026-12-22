> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 北欧建筑木屋工作室

请严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的内容，其余部分保持不变。

## 简介
为 [BRAND] 打造的纪念碑式北欧建筑旗舰网站——一家位于 [STUDIO_REGION] 的虚构预制正交胶合木（CLT）与全景玻璃荒野木屋建筑工作室。首屏在极具戏剧张力的蓝调暮色中展开，以隐匿于松林巨岩间、内部泛出温暖微光的炭化落叶松全景玻璃木屋（./images/hero-nordic-cabin-dusk.webp）为锚点，左侧沉静的松林夜色负空间承托 Fraunces 衬线展示标题、被动式保温传热系数 U 值读数，以及直达「交互式木屋配置器」与「场地评估档案抽屉」的主操作按钮。页面依次呈现：标志性的交互式木屋平面与离网能源配置器（切换 3 种建筑形制——S32 型 32m² 独居工作室、F58 型 58m² 双开间林间亭阁、C94 型 94m² 庭院隐居宅；选择外立面覆层「炭化落叶松 / 原生银雪松 / 直立锁边锌板」；开关离网加装模块「6.4kW 屋顶一体光伏」「悬挑雪松桑拿翼房」「燃木蓄热壁炉」，同时实时观赏利落的建筑级 SVG 俯视平面图动态重绘房间开间、玻璃景宽、米制尺寸标注、被动围护 U 值 W/m²K、CLT 净固碳吨数、吊装施工天数及实时交钥匙估价，并可保存至以 localStorage 持久化的侧滑「场地档案抽屉」）、三幅已建成作品与木构工艺专著画卷（湖景花旗松壁炉起居室、精密 CNC CLT 榫卯节点、悬挑峡湾桑拿露台）、与椴木建筑比例模型（./images/basswood-scale-model.webp）并置的「工厂预制至 4 天吊装落成」建造流程时间轴，以及场地可行性咨询底栏。

- 目标受众：北欧预制建筑工作室、可持续 CLT 木屋建造商、定制模块化住宅建筑师及建筑地产开发方。
- 目标：传递北欧建筑的静谧秩序、精密结构工程力与离网居住信心，将土地持有者高效转化为已配置的场地可行性档案咨询。
- 调性：沉静、结构化、蓝调微光、北欧式精准——斯堪的纳维亚建筑专著与精密木材加工厂的交汇。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/dm-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 生成静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中设置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中引入 @fontsource/fraunces (400, 500, 600)、@fontsource/dm-sans (400, 500, 600) 以及 @fontsource/jetbrains-mono (400, 500)。
  - 将所有品牌变量、3 种带精确 SVG 蓝图房间坐标的木屋形制、3 种外立面覆层规格、3 项离网模块加装包及 4 个吊装建造阶段统一存放在 src/content.ts 中。
  - 将全部 6 张生成摄影图下载至 public/images/ 并通过 ./images/<file> 相对路径引用。

## 变量
- [BRAND] — 建筑工作室名称（默认值：「林脊木构」）。虚构北欧建筑木屋工作室名称
- [STUDIO_REGION] — 工作室所在地区（默认值：「奥斯陆 & 哥德堡」）。虚构斯堪的纳维亚工作室城市
- [HERO_HEADLINE] — 首屏主标题（默认值：「精密预制木构居所，静默吊装入北欧林海。」）。凝练利落的建筑感主标题
- [BASE_TURNKEY] — 32m² 工作室起始价（默认值：「€128,000」）。交钥匙木屋起始价格
- [STUDIO_EMAIL] — 建筑咨询邮箱（默认值：「sites@skogspant.example」）。虚构建筑工作室联系邮箱
- [CREDIT] — 在页脚保留一个轻量的「Template by VibeFather」链接指向 https://vibefather.ai/t/nordic-architectural-timber-cabin-studio（默认值：yes；删除此行即可移除）

以下「页面与区块」中的文案基于默认值撰写。若你的变量值不同，请按相同篇幅、语气与结构重写每一处标题、段落、标签和配图描述；布局、色彩、字体与动效保持不变。
请将所有文案、图片路径与链接集中存放在单一内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/nordic-architectural-timber-cabin-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
