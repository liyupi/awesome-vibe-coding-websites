> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 户外城市家具制造商

严格按照以下说明构建此网站。仅替换其中的 [VARIABLES] 为你自己的内容，其余细节全部保留。

## 简介
为总部位于 [CITY] 的虚构可持续市政街道家具制造商 [BRAND] 打造的建筑级 B2B 旗舰官网。首屏铺展全幅沐浴阳光的公共广场建筑实景摄影，呈现清水混凝土与原木长椅以及做旧铜构件细节，配以利落的 Space Grotesk 展示排版，并直达标志性的“交互式公园规划台”。在公园规划台中，景观建筑师可选取不同产品模块（建筑原木长椅、做旧铜遮阳廊架、再生铸铁单车停放弧架、石材导视碑柱、模块化种植池），直接点击或落位于俯视建筑 SVG 广场蓝图上（支持撤销、清空与一键载入预设广场方案——「滨水文化长廊」/「高校庭院广场」/「轨交口袋公园」），右侧实时规格侧栏同步核算模块总数、再生钢材与 FSC 认证木材总重（kg）、相较原生混凝土减少的隐含碳排放（kg CO2）以及项目预估预算，并支持一键「导出规格清单（.json / 打印摘要）」与「将布局附加至建筑师询价单」。整站还包含可按类别筛选的 6 款 B2B 产品目录（附尺寸蓝图与抗风/承重等级）、材料可持续溯源、3 个市政落地实景案例，以及持久化存储于 localStorage 的建筑师询价抽屉。

- 目标受众：景观建筑师、市政城市规划师、可持续场地家具制造商以及工业建筑设计事务所。
- 核心目标：将美术馆水准的市政建筑摄影与真正实用的俯视交互式公园规划台、减碳与预算核算工具深度融合。
- 语调风格：北欧与日式建筑般的权威质感、诚实可触的材质肌理与利落严谨的工程规格——彻底摒弃平庸杂乱的工业产品目录感。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/dm-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中设置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中引入 @fontsource/space-grotesk (400, 500, 600, 700)、@fontsource/dm-sans (400, 500, 700) 与 @fontsource/jetbrains-mono (400, 500)。
  - 将全部文案、变量默认值、6 款附带精确尺寸/单价/再生减碳数据的建筑街道家具模块、3 套公园规划台预设广场布局以及 3 个市政案例集中存放在 src/content.ts 中。
  - 将全部 6 张生成的建筑摄影作品下载至 public/images/ 并通过 ./images/<file> 引用。

## 变量
- [BRAND] — 制造商名称（默认：「卡尔多市政」）。虚构建筑级场地家具制造商
- [CITY] — 铸造厂与工作室所在城市（默认：「马尔默 & 苏黎世」）。制造总部所在城市
- [HERO_HEADLINE] — 首屏编辑主标题（默认：「以再生石材、橡木与做旧铜，铸就市政恒久器物。」）。建筑感精炼主标题
- [WARRANTY_YEARS] — 结构质保年限（默认：「25 年结构质保」）。市政级耐久承诺
- [SPEC_EMAIL] — 建筑师规格咨询邮箱（默认：「specs@kaldorcivic.example」）。虚构 B2B 规格技术台邮箱
- [CREDIT] — 在页脚保留一处小号“Template by VibeFather”链接指向 https://vibefather.ai/t/outdoor-urban-furniture-manufacturer（默认：是；删除此行即可移除）

“页面与区块”中的文案按默认值撰写。若你的变量值不同，请按相同字数、语气和结构重写每一处标题、段落、标签与配图描述。布局、色彩、排版与动效保持原规范不变。
将全部文案、图片路径与链接统一存放在单一内容文件中（例如 `src/content.ts`），按区块键名组织，便于后续替换内容而无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/outdoor-urban-furniture-manufacturer?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
