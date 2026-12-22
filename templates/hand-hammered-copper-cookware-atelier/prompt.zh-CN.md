> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 手工锤纹铜锅具工坊

严格按照以下说明构建此网站。仅替换其中的 [VARIABLES] 为你自己的内容，其余细节全部保留。

## 简介
为位于 [ATELIER_TOWN] 的虚构 3mm 手工锤打挂锡纯铜锅具工坊 [BRAND] 打造的诺曼底铜匠旗舰官网。首屏铺展沐浴在晨光中的石灰岩厨房画卷，递进尺寸的厚壁手工锤纹铜柄酱汁锅装配哑光锻黑铸铁铆接手柄（./images/hero-hammered-copper-pans.webp），左侧留出宁静的浅石灰岩负空间，以 Fraunces 展示排版呈现主标题、401 W/mK 纯铜导热读数，以及直达“交互式热响应对比台”和“厨房器皿套装档案抽屉”的主操作按钮。整站流畅展开：标志性的交互式铜壁厚度与导热响应对比台（可切换主材质：3.0mm 手工锤打纯铜 / 2.0mm 小酒馆级纯铜 / 三层复合不锈钢 / 珐琅铸铁；挑选锅型：20cm 酱汁锅 / 26cm 平底炒锅 / 32cm 椭圆炖锅；选择手柄金工：锻造铸铁 / 实心砂铸青铜，同时实时观察清晰的 SVG 升温与关火降温曲线，直观对比酱汁收浓控温响应与竞品金属的余热过冲，旁列壁厚 mm、空锅自重 kg、纯锡熔点上限 232°C 与工坊定制价格，支持一键存入持久化于 localStorage 的侧滑厨房套装档案抽屉）、三图版铜匠工艺与传世锅具专著（手工平锤鱼鳞纹与实心铜铆钉、镜面手拭纯锡内衬、传世椭圆烤炖锅）、铁砧工坊与主厨铜挂杆板块（./images/coppersmith-anvils-bench.webp 与 ./images/hanging-copper-rail.webp）配四阶段锻造与终身复锡规程，以及厨房套装定制与复锡登记咨询色带。

- 目标受众：传世铜锅具工坊、定制厨具金工品牌、高端餐厅厨具采购方以及精品厨房空间设计事务所。
- 核心目标：礼赞精准控火的导热性能、手工平锤纯铜的恒久生命力与代代相传的复锡养护制度，并将主厨与烹饪爱好者转化为定制传世锅具套装客户。
- 语调风格：明净通透、富有触感、严谨于火候且历久弥新——诺曼底铜匠铁砧工台与沉静法式石灰岩厨房的诗意邂逅。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/dm-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中设置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中引入 @fontsource/fraunces (400, 500, 600)、@fontsource/dm-sans (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500)。
  - 将全部品牌变量、4 种附带 SVG 升/降温曲线数组的锅具金属冶金配置、3 种含精确 mm/升/kg 规格的锅具器型、2 种手柄材质、3 件传世器皿以及 4 个锻造工艺阶段集中维护在 src/content.ts 中。
  - 将全部 6 张生成的摄影作品下载至 public/images/ 并通过 ./images/<file> 引用。

## 变量
- [BRAND] — 铜匠工坊名称（默认：「赤铜锤坊」）。虚构诺曼底手工锤纹铜锅具工坊名称
- [ATELIER_TOWN] — 工坊所在地区（默认：「维勒迪约 & 里昂」）。虚构法国金工工坊城市
- [HERO_HEADLINE] — 首屏主标题（默认：「三毫米手工锤打纯铜，瞬息掌控火候分毫。」）。富有触感的烹饪手作主标题
- [VESSEL_BASE] — 酱汁锅起步价（默认：「¥3,480」）。20cm 手工锤打挂锡纯铜酱汁锅起订价
- [ATELIER_EMAIL] — 工坊咨询邮箱（默认：「forge@cuivremarteau.example」）。虚构铜匠工坊联系邮箱
- [CREDIT] — 在页脚保留一处小号“Template by VibeFather”链接指向 https://vibefather.ai/t/hand-hammered-copper-cookware-atelier（默认：是；删除此行即可移除）

“页面与区块”中的文案按默认值撰写。若你的变量值不同，请按相同字数、语气和结构重写每一处标题、段落、标签与配图描述。布局、色彩、排版与动效保持原规范不变。
将全部文案、图片路径与链接统一存放在单一内容文件中（例如 `src/content.ts`），按区块键名组织，便于后续替换内容而无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/hand-hammered-copper-cookware-atelier?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
