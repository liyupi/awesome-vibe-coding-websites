> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 定制醋酸板材眼镜工坊

严格按照以下说明构建此网站。仅替换其中的 [VARIABLES] 为你自己的内容，其余细节全部保留。

## 简介
为位于 [ATELIER_CITY] 的虚构手工醋酸纤维板材眼镜工坊 [BRAND] 打造一部富有触感的日意手工眼镜专著网站。首屏呈现沐浴在晨光中的洞石灰泥展台，两副手工抛光的玳瑁纹与烟熏香槟色板材镜框在亚光石材上投射出琥珀色焦散光影（./images/eyewear-hero-tortoiseshell-plinth.webp），左侧留出宁静的暖色灰泥负空间，以 Cormorant Garamond 展示字体呈现主标题、8mm 熟化板材工艺参数，以及直达“交互式光学适配与太阳镜片染色工作室”和“配镜档案抽屉”的主操作按钮。整站依次展开：（1）标志性的交互式光学鼻梁、镜片宽度与光谱太阳镜片染色适配工作室（#fit-studio），允许佩戴者选择框型轮廓（皇冠潘托 / 建筑方框 / 钥匙孔圆框）、熟化醋酸板材（哈瓦那玳瑁 / 森林橄榄 / 烟熏香槟 / 黑曜墨黑），拖动镜片宽度（44–52mm）与钥匙孔鼻梁（20–24mm）滑块，并挑选矿物玻璃太阳镜片染色（透明防反光 99% VLT / 瓶装绿 15% VLT / 暖琥珀渐变 28% VLT / 烟熏板岩 12% VLT），同时实时渲染双联 SVG 光学可视化面板，展示（a）带实时鼻梁/镜片/总宽毫米尺寸及半透明有色镜片预览的正面毫米级镜框比例蓝图，以及（b）光谱透射曲线（380nm–780nm UV400 滤光特性），并列显示镜框克重与定制工坊报价，可一键保存至持久化存储在 localStorage 中的侧滑配镜档案抽屉；（2）三图版光学系列与板材档案（#collection），展示矿物玻璃染色太阳镜三联作（./images/eyewear-sunglass-tint-trio.webp）、8mm 熟化醋酸纤维板材色板（./images/eyewear-acetate-slab-colors.webp）以及纯金五筒铰链微距特写（./images/eyewear-five-barrel-hinge-macro.webp），均标明精确毫米规格（`47□22-145`）并支持一键“在适配工作室中载入镜框”；（3）四阶段手工锉修、铆接与雪松木屑滚筒抛光工艺规程（#craft），将五筒铰链微距与俯拍镜框匠人工作台（./images/eyewear-sabae-filing-bench.webp）与 01–04 阶段规程并置（不含任何公历年份）；以及（4）持久化存储于 localStorage 的私密沙龙试戴与验光定制台（#fitting，[ATELIER_EMAIL]）。

- 目标受众：独立眼镜藏家、高端光学配镜师、建筑风格时尚买手以及定制光学精品店。
- 核心目标：礼赞缓慢熟化的醋酸纤维板材、纯金五筒铰链的恒久结构以及毫米级鼻梁几何比例，同时将访客转化为私密沙龙试戴预约与定制染色镜框委托。
- 语调风格：富有触感、通透明净、雕塑般克制且分毫不差——日式光学手作工艺与地中海洞石极简美学的交融。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/dm-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中设置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中引入 @fontsource/cormorant-garamond (400, 500, 600)、@fontsource/dm-sans (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500)。
  - 将全部 5 张生成的光学摄影作品下载至 public/images/ 并通过 ./images/<file> 引用。
  - 将全部品牌变量、3 种镜框轮廓、4 种醋酸板材、4 种带 SVG 光谱透射曲线的矿物玻璃镜片染色、3 组系列图版以及 4 个制框工艺阶段集中维护在 src/content.ts 中。

## 变量
- [BRAND] — 眼镜工坊名称（默认：「榫角镜坊」）。虚构手工醋酸纤维板材眼镜工坊名称
- [ATELIER_CITY] — 光学工坊所在地（默认：「鲭江 · 米兰」）。虚构日意光学工艺城市
- [HERO_HEADLINE] — 首屏主标题（默认：「八毫米熟化棉质板材，纯金五筒铆接定型。」）。凝练的高端光学手作工艺主标题
- [FRAME_BASE] — 定制镜框起步价（默认：「¥3,880」）。手工醋酸板材镜框起订价格
- [ATELIER_EMAIL] — 私密试戴预约邮箱（默认：「salon@miterhorn.example」）。虚构光学沙龙联系邮箱
- [CREDIT] — 在页脚保留一处小号“Template by VibeFather”链接指向 https://vibefather.ai/t/bespoke-acetate-eyewear-atelier（默认：是；删除此行即可移除）

“页面与区块”中的文案按默认值撰写。若你的变量值不同，请按相同字数、语气和结构重写每一处标题、段落、标签与配图描述。布局、色彩、排版与动效保持原规范不变。
将全部文案、图片路径与链接统一存放在单一内容文件中（例如 `src/content.ts`），按区块键名组织，便于后续替换内容而无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/bespoke-acetate-eyewear-atelier?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
